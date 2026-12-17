---
kernelspec:
  name: python3
  display_name: Python 3
  language: python
---

# Les 5 · De schildpad kiest

**Na deze les** — Ik kan met een voorwaarde kiezen tussen twee acties.

## Start · 3 minuten

Een robot mag door de poort vanaf 100 punten. Welke kleur krijgt hij bij precies 100 als hij bij minder dan 100 rood krijgt?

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

Na `als` staat een vraag. Is het antwoord ja, dan gebeurt het eerste blok. Bij nee gebeurt het blok onder `anders`. Zet `anders` recht onder `als`. De laatste regel hieronder gebeurt altijd.

Laat `%%nederpython` staan. Voer het tekenvak uit en kijk wat er gebeurt.

```{code-cell} python

%%nederpython
score = 90
als score < 100:
    t.kleur("rood")
anders:
    t.kleur("groen")
t.punt(80)
```

**Probeer zelf** — Test 99, 100 en 101. Krijg je de kleuren die je verwachtte? Verander de grens zodat de poort vanaf 80 punten opengaat.

## Bouw verder · 10 minuten

Dit tekenvak begint opnieuw in het midden. Lees de code en schets met je vinger wat je verwacht.

```{code-cell} python

%%nederpython
t.pen_omhoog()
voor i in bereik(8):
    als i < 3:
        t.kleur("paars")
    anders:
        t.kleur("oranje")
    t.punt(20)
    t.vooruit(26)
```

De keuze zit nu in de lus. De kleurregels springen twee keer in, de stip en de stap één keer. Maak precies vijf paarse stippen. Probeer daarna `als i == 3:`. Met twee keer = vraag je of twee waarden gelijk zijn. Welke stip wordt paars?

## Test met een maatje · 7 minuten

Kies één getal in het tweede tekenvak. Vertel je maatje wat er zal veranderen. Test je idee en wissel van rol. Zoek samen de regel die het verschil maakt.

## Terugblik · 3 minuten

Waarom staat t.punt(20) op dezelfde hoogte als als en anders?

## Na het halfuur · Kies één opdracht

Kies wat je leuk vindt. Bouw verder in het tekenvak bij je keuze. Elk vak heeft al een begin.

### A · Zoek de schat

Verstop één gouden stip tussen zeven blauwe. Laat iemand raden welke waarde van i je hebt gekozen.

**Tip** — Gebruik geel voor goud. Vergelijk i met een geheim getal via ==.

```{code-cell} python

%%nederpython
geheim = 5
t.pen_omhoog()
voor i in bereik(8):
    t.kleur("blauw")
    t.punt(18)
    t.vooruit(26)
```

### B · Bouw een brug

Teken tien stukken weg, maar laat in het midden één stuk open voor een boot. Na het gat moet de lijn weer doorgaan.

**Tip** — Kies met als en anders tussen pen omhoog en pen omlaag. Blijf in beide gevallen lopen.

```{code-cell} python

%%nederpython
voor i in bereik(10):
    t.vooruit(20)
```

### C · Kralenketting

Maak een ketting van acht kralen die om en om van kleur wisselen.

**Tip** — i % 2 geeft de rest na delen door 2. Bij 0, 2, 4 en 6 is die rest nul. Probeer als i % 2 == 0:

```{code-cell} python

%%nederpython
t.pen_omhoog()
voor i in bereik(8):
    t.kleur("roze")
    t.punt(22)
    t.vooruit(26)
```

**Laat zien** — Bewaar je code. Wijs één regel aan die je zelf hebt bedacht en leg uit wat die doet.

