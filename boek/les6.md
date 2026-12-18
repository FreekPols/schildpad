---
kernelspec:
  name: python3
  display_name: Python 3
  language: python
---

# Les 6 · Je eigen tekenmachine

**Na deze les** — Ik kan een eigen opdracht maken en die met verschillende waarden gebruiken.

## Start · 3 minuten

Stel dat je twintig vierkanten moet tekenen. Welke naam zou je aan de opdracht geven? Welk getal wil je telkens zelf kunnen kiezen?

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

Een **functie** is een opdracht die je zelf bedenkt. Na `functie` schrijf je de naam. Tussen haakjes staat wat je meegeeft. Hier is dat de lengte van een zijde. De ingesprongen regels zijn het recept. Pas bij `vierkant(60)` gaat de schildpad tekenen.

Laat `%%nederpython` staan. Voer het tekenvak uit en kijk wat er gebeurt.

```{code-cell} python

%%nederpython
functie vierkant(zijde):
    voor i in bereik(4):
        t.vooruit(zijde)
        t.links(90)

vierkant(60)
vierkant(100)
```

**Probeer zelf** — Voeg een derde vierkant toe met zijde 80. Geef het een andere kleur door vlak vóór die opdracht de kleur te veranderen. Wat blijft hetzelfde bij alle drie de vierkanten?

## Bouw verder · 10 minuten

Dit tekenvak begint opnieuw in het midden. Lees de code en schets met je vinger wat je verwacht.

```{code-cell} python

%%nederpython
functie blad(maat):
    t.cirkel(maat)
    t.links(45)

t.kleur("turquoise")
voor i in bereik(8):
    blad(50)
```

Ontwerp een bloem met twaalf blaadjes. Pas ook de draai aan zodat je precies één keer rondgaat. Zet daarna een stip in het hart. Bedenk waar die regel moet inspringen als je maar één stip wilt.

## Test met een maatje · 7 minuten

Kies één getal in het tweede tekenvak. Vertel je maatje wat er zal veranderen. Test je idee en wissel van rol. Zoek samen de regel die het verschil maakt.

## Terugblik · 3 minuten

Welke regel maakt je functie en welke regel gebruikt haar? Laat met twee verschillende getallen zien wat je functie doet.

## Na het halfuur · Kies één opdracht

Kies wat je leuk vindt. Bouw verder in het tekenvak bij je keuze. Elk vak heeft al een begin.

::::{tab-set}
:::{tab-item} Ontwerp een logo

Bouw een logo uit minstens drie stempels van verschillende grootte. Geef je functie een naam die bij je logo past.

**Tip** — Vervang de cirkel bijvoorbeeld door de lus voor een driehoek. Wissel tussen de aanroepen van kleur.

```{code-cell} python

%%nederpython
functie stempel(maat):
    t.cirkel(maat)

stempel(30)
stempel(55)
```
:::
:::{tab-item} Bouw een straat

Teken minstens drie huizen met één functie. Geef elk huis een eigen maat en een puntdak.

**Tip** — Je begint linksonder. Na het vierkant sta je daar weer. Ga naar de linkerbovenhoek en gebruik twee schuine lijnen of een driehoek. Keer terug voor je naar het volgende huis loopt.

```{code-cell} python

%%nederpython
functie huis(maat):
    voor i in bereik(4):
        t.vooruit(maat)
        t.links(90)
    t.vooruit(maat + 10)

huis(40)
huis(55)
```
:::
:::{tab-item} Maak een sein

Bedenk een code met korte en lange signalen. Laat een klasgenoot een bericht van vijf signalen natekenen of ontcijferen.

**Tip** — Laat je functie met als en anders een kleur kiezen op basis van lengte. Laat na elk signaal een klein gat.

```{code-cell} python

%%nederpython
functie sein(lengte):
    t.vooruit(lengte)
    t.pen_omhoog()
    t.vooruit(10)
    t.pen_omlaag()

sein(10)
sein(30)
```
:::
::::
**Laat zien** — Bewaar je code. Wijs één regel aan die je zelf hebt bedacht en leg uit wat die doet.



--- 

---



## Je eerste programma
Het startprogramma staat al voor je klaar. Je moet het alleen nog even opslaan onder een naam die je zelf snel herkent. Je mag ook meteen de naam van de schildpad veranderen als je dat wilt. Overal waar ikke staat mag je de naam van je schildpad neerzetten.

```{code-cell} python
import turtle

ikke = turtle.Turtle()
ikke.shape("turtle")

wn = turtle.Screen()
wn.bgcolor("white")

ikke.forward(50)
ikke.right(90)
ikke.forward(50)
ikke.right(90)
```

1.	Druk op F5 en kijk wat je schildpad doet. Begrijp je alle regels code die er staan? Probeer elke regel uit te leggen.
Je schildpad is begonnen met het lopen/maken van een vierkant. 
2.	Maak het vierkant voor hem af.
3.	Laat je schildpad nu een mooie driehoek lopen.
Bij het maken van een vierkant voer je steeds hetzelfde stukje uit. Je kunt dit ook sneller programmeren. Je doet dat met een for-loop. Je geeft in een for-loop aan hoe vaak die dat stukje moet herhalen. Python voert het stukje code onder de for-loop met vier spaties er tussen uit.

```{code-cell} python
for i in range(4):
    ikke.forward(50)
    ikke.right(90)
```

4.	Probeer het vierkant met de for-loop te maken.
5.	Maak met behulp van een for-loop een cirkel.
Je kunt je schildpad ook een kleur geven en tijdens het programma van kleur laten veranderen. `ikke.color("blue")` maakt je schildpad bijvoorbeeld blauw.
6.	Zorg er voor dat het looppad van de schildpad mooie kleurtjes krijgt.
Ook de dikte van het gelopen pad kun je veranderen. `ikke.pensize(3)` is een dikte van 3 pixels.
7.	Maak je pad steeds dikker.

##	Een schildpadden race
We gaan twee schildpadden tegen elkaar laten racen. 
1.	Maak daarvoor eerst een tweede schildpad aan.
In het script maken we gebruik van twee modules: turtle en randint. Een module voegt extra mogelijkheden aan je programma toe, zoals in dit geval de functie randint. Ook staat eronder ‘while True:’. Dit is een oneindige loop. Zo lang waar ‘waar’ is, voert hij het stukje uit.

```{code-cell} python
import turtle
from random import randint

ikke = turtle.Turtle()
ikke.shape("turtle")
ikke.color("blue")
ikke.pensize(3)
ikke.setpos(0,10)

turtle.speed(0)

wn = turtle.Screen()
wn.bgcolor("white")

while True:
    ikke.forward(randint(0,3))
```

2.	Laat de twee schildpadden tegen elkaar racen door ook voor je tweede schildpad een forward functie te maken.
De randomgenerator is niet echt random. Elke keer als je het programma start, zal dezelfde volgorde gegeven worden. Om dit te veranderen kun je gebruik maken van seed() Deze kijkt naar de tijd en gebruikt dat getal om een nieuwe serie getallen (random dus) te produceren. Hiervoor heb je naast randint ook de library seed nodig.
3.	Breid je script uit met een echte random generator.

## Nog veel meer schildpad
Je kunt nog veel meer tekenen en programmeren. Probeer het programma hiernaast eens. Je kunt alle getallen een voor een veranderen en kijken wat het doet. 

```{code-cell} python
import turtle
wn = turtle.Screen()
wn.bgcolor("lightgreen")
tess = turtle.Turtle()
tess.shape("turtle")
tess.color("blue")

tess.penup()                
size = 5
for i in range(35):
   tess.stamp()             
   size = size + 3    
   tess.forward(size)
   tess.right(24)   

wn.mainloop()
```
