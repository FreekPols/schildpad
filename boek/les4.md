---
kernelspec:
  name: python3
  display_name: Python 3
  language: python
---

# Les 4 · Een spiraal met een rem

**Na deze les** — Ik kan een lus laten stoppen zodra een grens is bereikt.

## Start · 3 minuten

Je mag steeds een langere lijn tekenen, maar geen enkele lijn mag 50 stappen of langer zijn. Mag 50 zelf nog meedoen?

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

Een `zolang`-lus stelt vóór iedere ronde een vraag. `afstand < 50` betekent dat afstand kleiner is dan 50. Klopt dat nog? Dan voert de computer het ingesprongen blok uit. De laatste regel telt 10 bij de oude waarde op en bewaart de uitkomst.

Laat `%%nederpython` staan. Voer het tekenvak uit en kijk wat er gebeurt.

```{code-cell} python

%%nederpython
afstand = 10
zolang afstand < 50:
    toon(afstand)
    t.vooruit(afstand)
    afstand = afstand + 10
```

**Probeer zelf** — Voorspel de laatste waarde die je ziet. Verander daarna de grens in 51. Welke extra lijn komt erbij? Laat de optelregel binnen de lus staan, anders blijft de vraag steeds hetzelfde antwoord krijgen.

## Bouw verder · 10 minuten

Dit tekenvak begint opnieuw in het midden. Lees de code en schets met je vinger wat je verwacht.

```{code-cell} python

%%nederpython
afstand = 5
zolang afstand < 140:
    t.vooruit(afstand)
    t.rechts(90)
    afstand = afstand + 5
```

Maak de bocht 92 graden. Vergelijk je spiraal met die van je buur. Verander daarna alleen de groei van 5 naar 10. Krijg je meer of minder lijnen?

## Test met een maatje · 7 minuten

Kies één getal in het tweede tekenvak. Vertel je maatje wat er zal veranderen. Test je idee en wissel van rol. Zoek samen de regel die het verschil maakt.

## Terugblik · 3 minuten

Welke regel zorgt dat de spiraal uiteindelijk stopt? Leg uit hoe dat werkt.

## Na het halfuur · Kies één opdracht

Kies wat je leuk vindt. Bouw verder in het tekenvak bij je keuze. Elk vak heeft al een begin.

### A · Draaikolk

Maak twee spiralen na elkaar in hetzelfde tekenvak door het vak twee keer uit te voeren met verschillende hoeken. Kies de mooiste en vertel waarom.

**Tip** — Probeer 89 en 121 graden. Houd de grens gelijk.

```{code-cell} python

%%nederpython
afstand = 4
zolang afstand < 120:
    t.vooruit(afstand)
    t.links(90)
    afstand = afstand + 4
```

### B · Aftellen

Maak een rij krimpende stippen van 36 tot en met 6. Laat de maat telkens met 6 dalen.

**Tip** — Gebruik > voor groter dan. Controleer met toon(maat) of 6 nog meedoet.

```{code-cell} python

%%nederpython
maat = 36
t.pen_omhoog()
zolang maat > 0:
    t.punt(maat)
    t.vooruit(34)
    maat = maat - 12
```

### C · Zeepbellen

Teken steeds grotere cirkels die elkaar bij de pijl raken. De laatste straal moet precies 75 zijn.

**Tip** — Met straal 75 is een cirkel 150 hoog. Welke grens laat 75 nog door?

```{code-cell} python

%%nederpython
straal = 15
zolang straal < 60:
    t.cirkel(straal)
    straal = straal + 15
```

**Laat zien** — Bewaar je code. Wijs één regel aan die je zelf hebt bedacht en leg uit wat die doet.

