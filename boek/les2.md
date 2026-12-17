---
kernelspec:
  name: python3
  display_name: Python 3
  language: python
---

# Les 2 · Een stempel in kleur

**Na deze les** — Ik kan een getal bewaren in een variabele en het op meerdere plekken gebruiken.

## Start · 3 minuten

Je wilt alle stippen op een feestkaart groter maken. Hoe zou je dat met één wijziging kunnen doen?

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

Een **variabele** is een naam voor een waarde. Met `maat = 24` bewaar je het getal 24. Een getal schrijf je zonder aanhalingstekens. Een stukje tekst zoals "rood" krijgt ze wel. `t.punt(maat)` zet een stip op de plek van de schildpad.

Laat `%%nederpython` staan. Voer het tekenvak uit en kijk wat er gebeurt.

```{code-cell} python

%%nederpython
maat = 24
t.kleur("rood")
t.punt(maat)
t.vooruit(70)
t.punt(maat)
```

**Probeer zelf** — Maak beide stippen twee keer zo groot. Verander maar één getal. Wat gebeurt er met de lengte van de lijn?

## Bouw verder · 10 minuten

Dit tekenvak begint opnieuw in het midden. Lees de code en schets met je vinger wat je verwacht.

```{code-cell} python

%%nederpython
maat = 30
t.pen_omhoog()
t.kleur("paars")
t.punt(maat)
t.vooruit(60)
t.kleur("oranje")
t.punt(maat * 2)
t.pen_omlaag()
t.vooruit(50)
```

Met de pen omhoog loop je zonder lijn. Een stip lukt nog steeds. Zet de pen eerder omlaag om de stippen te verbinden. Probeer daarna `maat + 10` in plaats van `maat * 2`. Het sterretje betekent keer. Kies uit rood, blauw, groen, oranje, paars, roze, zwart, geel en turquoise.

## Test met een maatje · 7 minuten

Kies één getal in het tweede tekenvak. Vertel je maatje wat er zal veranderen. Test je idee en wissel van rol. Zoek samen de regel die het verschil maakt.

## Terugblik · 3 minuten

Als maat 20 is, hoe groot worden de stippen met maat + 10 en met maat * 2?

## Na het halfuur · Kies één opdracht

Kies wat je leuk vindt. Bouw verder in het tekenvak bij je keuze. Elk vak heeft al een begin.

### A · Stoplicht

Zet rood, oranje en groen onder elkaar zonder verbindingslijn. Gebruik dezelfde variabele voor alle stippen.

**Tip** — Draai omlaag. Neem grotere stappen dan de maat van je stippen.

```{code-cell} python

%%nederpython
maat = 32
t.pen_omhoog()
t.rechts(90)
t.kleur("rood")
t.punt(maat)
```

### B · Schietschijf

Maak vier ringen met verschillende kleuren op dezelfde plek. Laat alle maten afhangen van één getal.

**Tip** — Teken eerst de grootste stip. Leg er steeds een kleinere bovenop.

```{code-cell} python

%%nederpython
maat = 30
t.kleur("blauw")
t.punt(maat * 4)
```

### C · Robotogen

Maak twee ogen met zwarte pupillen. Laat ze samen groeien als je de waarde van oog verandert.

**Tip** — Teken een zwarte stip op een gekleurde stip. Loop dan met de pen omhoog naar het tweede oog.

```{code-cell} python

%%nederpython
oog = 35
t.kleur("groen")
t.punt(oog)
t.kleur("zwart")
t.punt(12)
```

**Laat zien** — Bewaar je code. Wijs één regel aan die je zelf hebt bedacht en leg uit wat die doet.

