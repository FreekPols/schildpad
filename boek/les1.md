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

    def kleur(self, naam):
        if naam not in _kleuren:
            raise ValueError("Kies uit " + ", ".join(_kleuren))
        self.inkt = _kleuren[naam]

    def links(self, graden):
        self.hoek += graden

    def rechts(self, graden):
        self.hoek -= graden

    def pen_omhoog(self):
        self.pen = False

    def pen_omlaag(self):
        self.pen = True

    def vooruit(self, afstand):
        a = math.radians(self.hoek)
        x = self.x + afstand * math.cos(a)
        y = self.y - afstand * math.sin(a)
        if self.pen:
            self.vormen.append(f'<path d="M{self.x:.3f},{self.y:.3f} L{x:.3f},{y:.3f}" stroke="{self.inkt}"/>')
        self.x, self.y = x, y

    def punt(self, maat=10):
        self.vormen.append(f'<circle cx="{self.x:.3f}" cy="{self.y:.3f}" r="{abs(maat)/2:.3f}" fill="{self.inkt}"/>')

    def cirkel(self, straal):
        a = math.radians(self.hoek)
        x, y = self.x - straal*math.sin(a), self.y - straal*math.cos(a)
        if self.pen:
            self.vormen.append(f'<circle cx="{x:.3f}" cy="{y:.3f}" r="{abs(straal):.3f}" stroke="{self.inkt}" fill="none"/>')

    def tekening(self):
        return ('<svg xmlns="http://www.w3.org/2000/svg" width="460" height="360" viewBox="-230 -180 460 360">'
                '<rect x="-229" y="-179" width="458" height="358" rx="14" fill="#f6fafc" stroke="#bfd4de"/>'
                '<g stroke-width="3" stroke-linecap="round">' + ''.join(self.vormen) +
                f'</g><path transform="translate({self.x:.3f} {self.y:.3f}) rotate({-self.hoek})" d="M11 0L-7 -7L-4 0L-7 7Z" fill="#163548" stroke="white"/></svg>')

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

### A · Schatkaart

Teken een route met vier rechte stukken en beide soorten bochten. Laat een ander de route met een vinger nalopen.

**Tip** — Begin met een korte stap. Je hebt dan ruimte voor een omweg.

```{code-cell} python

%%nederpython
t.vooruit(50)
t.links(90)
```

### B · Pixeltrap

Teken drie even hoge treden. Eindig met de pijl naar rechts.

**Tip** — Ga omhoog, draai naar rechts, loop en draai terug naar boven.

```{code-cell} python

%%nederpython
t.links(90)
t.vooruit(30)
t.rechts(90)
t.vooruit(30)
```

### C · Letterlab

Teken een grote L of U met alleen rechte lijnen. Laat een ander de letter raden.

**Tip** — Begin bovenaan door eerst naar beneden te draaien.

```{code-cell} python

%%nederpython
t.rechts(90)
t.vooruit(100)
```

**Laat zien** — Bewaar je code. Wijs één regel aan die je zelf hebt bedacht en leg uit wat die doet.

