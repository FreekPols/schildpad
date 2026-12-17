---
kernelspec:
  name: python3
  display_name: Python 3
  language: python
---

# Les 1 · De route naar de schat

**Na deze les** — Ik kan de schildpad sturen en voorspellen waar hij eindigt.

## Start · 3 minuten

Ga staan en kijk naar rechts. Loop twee stappen vooruit, draai een kwartslag naar links en loop één stap. Waar kijk je nu naartoe?

Voer de startcel één keer uit. De code mag ingeklapt blijven.

```{code-cell} python
:tags: [hide-input]

# Start de Nederlandse tekenstudio. Voer deze cel één keer uit.
import ast, io, math, tokenize
from IPython.display import SVG, display

_woorden = dict(voor="for", bereik="range", zolang="while",
                als="if", anders="else", functie="def", toon="print")
_kleuren = dict(blauw="#1765bc", rood="#d43140", groen="#00865a",
                oranje="#ee7300", paars="#8037bc", roze="#de4084",
                zwart="#182738", geel="#e1ae00", turquoise="#008c98")

# 1 = rustig, 0.5 = half zo snel, 2 = dubbel zo snel.
STANDAARD_TEMPO = 1

class Schildpad:
    def __init__(self):
        self.x = self.y = self.hoek = 0
        self.inkt = _kleuren["blauw"]
        self.pen = True
        self.vormen = []
        self.bewegingen = []
        self.tijd = 0.35
        self.snelheid(STANDAARD_TEMPO)

    def snelheid(self, factor):
        if not 0.1 <= factor <= 20:
            raise ValueError("Kies een snelheid van 0.1 tot en met 20.")
        self.tempo = factor

    def kleur(self, naam):
        if naam not in _kleuren:
            raise ValueError("Kies uit " + ", ".join(_kleuren))
        self.inkt = _kleuren[naam]

    def _beweeg(self, soort, begin, eind, duur):
        self.bewegingen.append(
            f'<animateTransform attributeName="transform" type="{soort}" '
            f'from="{begin}" to="{eind}" begin="{self.tijd:.6f}s" '
            f'dur="{duur:.6f}s" fill="freeze"/>')
        self.tijd += duur

    def links(self, graden):
        self._beweeg("rotate", -self.hoek, -self.hoek-graden,
                      max(0.18, abs(graden)/150)/self.tempo)
        self.hoek += graden
        self.tijd += 0.15/self.tempo

    def rechts(self, graden):
        self.links(-graden)

    def pen_omhoog(self):
        self.pen = False

    def pen_omlaag(self):
        self.pen = True

    def vooruit(self, afstand):
        a = math.radians(self.hoek)
        x = self.x + afstand * math.cos(a)
        y = self.y - afstand * math.sin(a)
        duur = max(0.12, abs(afstand)/55)/self.tempo
        if self.pen and afstand:
            self.vormen.append(
                f'<line x1="{self.x:.4f}" y1="{self.y:.4f}" x2="{self.x:.4f}" y2="{self.y:.4f}" '
                f'stroke="{self.inkt}" visibility="hidden">'
                f'<set attributeName="visibility" to="visible" begin="{self.tijd:.6f}s" fill="freeze"/>'
                f'<animate attributeName="x2" from="{self.x:.4f}" to="{x:.4f}" begin="{self.tijd:.6f}s" dur="{duur:.6f}s" fill="freeze"/>'
                f'<animate attributeName="y2" from="{self.y:.4f}" to="{y:.4f}" begin="{self.tijd:.6f}s" dur="{duur:.6f}s" fill="freeze"/>'
                '</line>')
        self._beweeg("translate", f"{self.x:.4f} {self.y:.4f}", f"{x:.4f} {y:.4f}", duur)
        self.x, self.y = x, y

    def punt(self, maat=10):
        self.vormen.append(
            f'<circle cx="{self.x:.4f}" cy="{self.y:.4f}" r="{abs(maat)/2:.4f}" fill="{self.inkt}" visibility="hidden">'
            f'<set attributeName="visibility" to="visible" begin="{self.tijd:.6f}s" fill="freeze"/></circle>')
        self.tijd += 0.22/self.tempo

    def cirkel(self, straal):
        if not straal:
            return
        a = math.radians(self.hoek)
        x, y = self.x - straal*math.sin(a), self.y - straal*math.cos(a)
        duur = max(0.4, math.tau*abs(straal)/55)/self.tempo
        draai = -360 if straal > 0 else 360
        if self.pen:
            lengte = math.tau*abs(straal)
            self.vormen.append(
                f'<circle r="{abs(straal)}" transform="translate({x} {y}) rotate({-self.hoek + (90 if straal > 0 else -90)}) scale(1 {draai//360})" '
                f'stroke="{self.inkt}" fill="none" stroke-dasharray="{lengte}" stroke-dashoffset="{lengte}" visibility="hidden">'
                f'<set attributeName="visibility" to="visible" begin="{self.tijd:.6f}s" fill="freeze"/>'
                f'<animate attributeName="stroke-dashoffset" from="{lengte}" to="0" begin="{self.tijd:.6f}s" dur="{duur:.6f}s" fill="freeze"/></circle>')
        self._beweeg("orbit", f"0 {x} {y}", f"{draai} {x} {y}", duur)

    def tekening(self):
        import uuid
        def animaties(soort):
            return ''.join(b for b in self.bewegingen if f'type="{soort}"' in b)
        baan = animaties("orbit").replace('type="orbit"', 'type="rotate"')
        return (f'<svg xmlns="http://www.w3.org/2000/svg" id="route-{uuid.uuid4().hex}" width="460" height="360" viewBox="-230 -180 460 360">'
                '<rect x="-229" y="-179" width="458" height="358" rx="14" fill="#f6fafc" stroke="#bfd4de"/>'
                '<g stroke-width="3" stroke-linecap="round">' + ''.join(self.vormen) +
                '</g><g>' + baan + '<g>' + animaties("translate") + '<g>' + animaties("rotate") +
                '<path d="M11 0L-7 -7L-4 0L-7 7Z" fill="#163548" stroke="white"/></g></g></g></svg>')


def _vertaal(code):
    woorden = tokenize.generate_tokens(io.StringIO(code).readline)
    return tokenize.untokenize(
        w._replace(string=_woorden.get(w.string, w.string))
        if w.type == tokenize.NAME else w for w in woorden)

def _teken(regel, code):
    t = Schildpad()
    teller = 0
    def controle():
        nonlocal teller
        teller += 1
        if teller > 2000:
            raise RuntimeError("Meer dan 2000 rondes. Verandert je teller? Controleer je stopregel.")
    boom = ast.parse(_vertaal(code))
    for stap in ast.walk(boom):
        if isinstance(stap, (ast.For, ast.While)):
            stap.body.insert(0, ast.copy_location(ast.parse("_controle()").body[0], stap))
    omgeving = dict(t=t, _controle=controle)
    exec(compile(boom, "<tekenvak>", "exec"), omgeving)
    display(SVG(t.tekening()))

get_ipython().register_magic_function(_teken, "cell", "nederpython")
print("Klaar! Ga naar het eerste tekenvak.")
```

## Kijk en voorspel · 7 minuten

De pijl is je schildpad. Hij begint in het midden en kijkt naar rechts. De computer leest van boven naar beneden. `t.vooruit(80)` tekent 80 stapjes. Met `t.links(90)` draai je een kwartslag op de plek. **Links is altijd links van de schildpad.**

Laat `%%nederpython` staan. Voer het tekenvak uit en kijk wat er gebeurt.

```{code-cell} python

%%nederpython
t.vooruit(80)
t.links(90)
t.vooruit(40)
```

**Probeer zelf** — Vervang `links` door `rechts`. Wijs eerst aan waar de korte lijn komt. Voer de cel opnieuw uit.

## Bouw verder · 10 minuten

Dit tekenvak begint opnieuw in het midden. Lees de code en schets met je vinger wat je verwacht.

```{code-cell} python

%%nederpython
t.vooruit(70)
t.links(90)
t.vooruit(70)
t.links(90)
t.vooruit(70)
```

Sluit het plein. Voeg onderaan een draai en een stap toe. De pijl moet weer in het midden staan. Laat hem daarna ook in de startrichting kijken.

## Test met een maatje · 7 minuten

Kies één getal in het tweede tekenvak. Vertel je maatje wat er zal veranderen. Test je idee en wissel van rol. Zoek samen de regel die het verschil maakt.

## Terugblik · 3 minuten

Je schildpad kijkt omhoog. Welke draai laat hem naar rechts kijken?

## Na het halfuur · Kies één opdracht

Kies wat je leuk vindt. Bouw verder in het tekenvak bij je keuze. Elk vak heeft al een begin.

::::{tab-set}
:::{tab-item} Schatkaart

Teken een route met vier rechte stukken en beide soorten bochten. Laat een ander de route met een vinger nalopen.

**Tip** — Begin met een korte stap. Je hebt dan ruimte voor een omweg.

```{code-cell} python

%%nederpython
t.vooruit(50)
t.links(90)
```
:::
:::{tab-item} Pixeltrap

Teken drie even hoge treden. Eindig met de pijl naar rechts.

**Tip** — Ga omhoog, draai naar rechts, loop en draai terug naar boven.

```{code-cell} python

%%nederpython
t.links(90)
t.vooruit(30)
t.rechts(90)
t.vooruit(30)
```
:::
:::{tab-item} Letterlab

Teken een grote L of U met alleen rechte lijnen. Laat een ander de letter raden.

**Tip** — Begin bovenaan door eerst naar beneden te draaien.

```{code-cell} python

%%nederpython
t.rechts(90)
t.vooruit(100)
```

::: 
::::
**Laat zien** — Bewaar je code. Wijs één regel aan die je zelf hebt bedacht en leg uit wat die doet.

