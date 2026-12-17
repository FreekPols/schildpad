---
kernelspec:
  name: python3
  display_name: Python 3
  language: python
---

# Les 3 · Vier regels voor een vierkant

**Na deze les** — Ik kan een blok code een vast aantal keren herhalen.

## Start · 3 minuten

Hoe vaak moet de schildpad een stap en een kwartslag maken voor een vierkant?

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

Een **lus** herhaalt regels. `voor i in bereik(4):` geeft vier rondes. De teller `i` krijgt achtereenvolgens 0, 1, 2 en 3. Let op de dubbele punt. Zet vier spaties voor elke regel die bij de lus hoort. Dat heet inspringen.

Laat `%%nederpython` staan. Voer het tekenvak uit en kijk wat er gebeurt.

```{code-cell} python

%%nederpython
voor i in bereik(4):
    toon(i)
    t.vooruit(80)
    t.links(90)
t.punt(12)
```

**Probeer zelf** — Kijk naar de getallen boven je tekening. Waarom zie je maar één stip? Laat de regel met de stip ook vier spaties inspringen en probeer opnieuw.

## Bouw verder · 10 minuten

Dit tekenvak begint opnieuw in het midden. Lees de code en schets met je vinger wat je verwacht.

```{code-cell} python

%%nederpython
hoeken = 3
voor i in bereik(hoeken):
    t.vooruit(55)
    t.links(360 / hoeken)
```

Een hele draai is 360 graden. De schuine streep betekent delen. Voor een driehoek draai je dus 120 graden per hoek. Maak nu een vijfhoek en daarna een zeshoek door alleen de eerste regel te veranderen.

## Test met een maatje · 7 minuten

Kies één getal in het tweede tekenvak. Vertel je maatje wat er zal veranderen. Test je idee en wissel van rol. Zoek samen de regel die het verschil maakt.

## Terugblik · 3 minuten

Welke twee dingen veranderen er als je hoeken van 3 naar 6 zet?

## Na het halfuur · Kies één opdracht

Kies wat je leuk vindt. Bouw verder in het tekenvak bij je keuze. Elk vak heeft al een begin.

### A · Bloem

Teken acht ronde bloemblaadjes om één punt. Zet in het midden een gele stip.

**Tip** — Met t.cirkel(35) teken je een rondje en kom je terug op je startplek. Draai na elk rondje 360 / 8 graden.

```{code-cell} python

%%nederpython
t.kleur("roze")
voor i in bereik(8):
    t.cirkel(35)
```

### B · Ster

Teken een gesloten vijfpuntige ster met vijf gelijke lijnen. Geef elke punt een stip.

**Tip** — Draai na elke lijn 144 graden. Zet de stip binnen de lus.

```{code-cell} python

%%nederpython
voor i in bereik(5):
    t.vooruit(120)
```

### C · Groeispurt

Maak zes losse stippen op een rij die steeds groter worden. Gebruik i in de maat.

**Tip** — De eerste i is 0. Begin dus met 5 + i * 4.

```{code-cell} python

%%nederpython
t.pen_omhoog()
voor i in bereik(6):
    t.punt(5)
    t.vooruit(32)
```

**Laat zien** — Bewaar je code. Wijs één regel aan die je zelf hebt bedacht en leg uit wat die doet.

