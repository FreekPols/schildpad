# Teken met Python · Docentenhandleiding

Voor groep 7 en 8 en klas 1 en 2. Elke les duurt 30 minuten. Reserveer daarna desgewenst 10–20 minuten voor één keuzeopdracht. De drie keuzes zijn gelijkwaardig. Beoordeel of de leerling kan uitleggen wat de code doet.

## Klaarzetten

Pak de zip uit. Open voor direct gebruik een bestand uit `notebooks` in JupyterLab met een Python 3-kernel met IPython. De tekeningen zijn al zichtbaar. Voer de ingeklapte startcel opnieuw uit voordat je iets verandert. Er zijn geen externe tekenpakketten nodig.

Voor Jupyter Book 2 staan de zes MyST-bestanden in de map boek naast `index.md` en `myst.yml`. Voer in die map met een geïnstalleerde Jupyter Book 2 CLI `jupyter book start` uit. Gebruik voor een HTML-uitvoer met vooraf berekende voorbeelden `jupyter book build --html --execute` met een beschikbare python3-kernel. Neem bij integratie in een bestaand boek de zes pagina’s op in je eigen inhoudsopgave en controleer de Jupyter-instellingen.

De configuratie gebruikt JupyterLite voor uitvoering in de browser. Test voor de les op het schoolnetwerk of de kernel laadt, de startcel uitvoerbaar is en je in les 3 een vijfhoek kunt maken. Gebruik bij problemen de meegeleverde notebooks. De browser heeft bij het laden toegang nodig tot de benodigde bestanden. De weergave van ingeklapte cellen varieert per editor.

## Hoe de tekenvakken werken

De eerste cel heeft de tag `hide-input`. Die cel registreert de IPython-celopdracht `%%nederpython`. Laat de opdracht op de eerste regel van ieder tekenvak staan. Ieder vak krijgt een eigen schildpad t en eigen variabelen. De pijl toont de eindrichting. De tekening verschijnt in één keer. De cirkel raakt de huidige plek en ligt links van de looprichting. De maat van een stip is de diameter.

De ingebouwde versie vertaalt alleen de woorden hieronder. Tekst tussen aanhalingstekens en commentaar blijven staan. De cellen voeren echte Python uit. De grens van 2000 lusrondes per vak helpt bij vergissingen en is geen beveiligde omgeving. Voer alleen vertrouwde code uit.

| NederPython | Python |
| --- | --- |
| voor i in bereik(4) | for i in range(4) |
| zolang | while |
| als / anders | if / else |
| functie | def |
| toon | print |

## Samen oefenen

Laat beginnende leerlingen de route eerst lopen. Geef bij het typen één leerling het toetsenbord en laat de ander voorspellen. Wissel na elke proef. Laat snelle leerlingen vooraf uitrekenen hoe vaak een lus draait of dezelfde tekening met minder regels maken. Vraag na afloop om de tekening, de code en één zin over een wijziging.

## Terugblik per les

1. Vanuit omhoog draait de schildpad met `t.rechts(90)` naar rechts. Om het plein te sluiten volgen links 90 en vooruit 70, daarna nog eens links 90 voor de startrichting.
2. De maten zijn 30 en 40. De stap tussen de stippen blijft even lang.
3. Het aantal rondes verdubbelt van drie naar zes. De draai wordt 60 in plaats van 120 graden.
4. De optelregel vergroot afstand. Bij 140 is de voorwaarde onwaar. In het eerste vak verschijnt bij grens 50 als laatste 40 en bij grens 51 ook 50.
5. De stip staat binnen de lus en buiten de keuze. Hij verschijnt in beide gevallen. Bij i == 3 is de vierde stip paars.
6. De regel met functie begint de definitie. Met vierkant(60) roep je de functie aan. Voor twaalf blaadjes wordt de draai 30 graden. De stip komt buiten de lus.

## Voorbeeldoplossingen

Plak één voorbeeld in een tekenvak na het uitvoeren van de startcel. Andere uitwerkingen zijn ook goed.

### 1A · Schatkaart

```python
%%nederpython
t.vooruit(50)
t.links(90)
t.vooruit(60)
t.rechts(90)
t.vooruit(80)
t.rechts(90)
t.vooruit(100)
t.punt(12)
```

### 1B · Pixeltrap

```python
%%nederpython
t.links(90)
t.vooruit(30)
t.rechts(90)
t.vooruit(30)
t.links(90)
t.vooruit(30)
t.rechts(90)
t.vooruit(30)
t.links(90)
t.vooruit(30)
t.rechts(90)
t.vooruit(30)
```

### 1C · Letterlab

```python
%%nederpython
t.rechts(90)
t.vooruit(100)
t.links(90)
t.vooruit(70)
t.links(90)
t.vooruit(100)
```

### 2A · Stoplicht

```python
%%nederpython
maat = 32
t.pen_omhoog()
t.rechts(90)
t.kleur("rood")
t.punt(maat)
t.vooruit(50)
t.kleur("oranje")
t.punt(maat)
t.vooruit(50)
t.kleur("groen")
t.punt(maat)
```

### 2B · Schietschijf

```python
%%nederpython
maat = 30
t.kleur("blauw")
t.punt(maat * 4)
t.kleur("rood")
t.punt(maat * 3)
t.kleur("geel")
t.punt(maat * 2)
t.kleur("zwart")
t.punt(maat)
```

### 2C · Robotogen

```python
%%nederpython
oog = 35
t.pen_omhoog()
t.kleur("groen")
t.punt(oog)
t.kleur("zwart")
t.punt(oog / 3)
t.vooruit(65)
t.kleur("groen")
t.punt(oog)
t.kleur("zwart")
t.punt(oog / 3)
```

### 3A · Bloem

```python
%%nederpython
t.kleur("roze")
voor i in bereik(8):
    t.cirkel(35)
    t.links(45)
t.kleur("geel")
t.punt(18)
```

### 3B · Ster

```python
%%nederpython
voor i in bereik(5):
    t.vooruit(120)
    t.punt(10)
    t.links(144)
```

### 3C · Groeispurt

```python
%%nederpython
t.pen_omhoog()
voor i in bereik(6):
    t.punt(5 + i * 4)
    t.vooruit(32)
```

### 4A · Draaikolk

```python
%%nederpython
afstand = 4
zolang afstand < 120:
    t.vooruit(afstand)
    t.links(121)
    afstand = afstand + 4
```

### 4B · Aftellen

```python
%%nederpython
maat = 36
t.pen_omhoog()
zolang maat > 0:
    t.punt(maat)
    t.vooruit(34)
    maat = maat - 6
```

### 4C · Zeepbellen

```python
%%nederpython
straal = 15
zolang straal < 76:
    t.cirkel(straal)
    straal = straal + 15
```

### 5A · Zoek de schat

```python
%%nederpython
geheim = 5
t.pen_omhoog()
voor i in bereik(8):
    als i == geheim:
        t.kleur("geel")
    anders:
        t.kleur("blauw")
    t.punt(18)
    t.vooruit(26)
```

### 5B · Bouw een brug

```python
%%nederpython
voor i in bereik(10):
    als i == 4:
        t.pen_omhoog()
    anders:
        t.pen_omlaag()
    t.vooruit(20)
```

### 5C · Kralenketting

```python
%%nederpython
t.pen_omhoog()
voor i in bereik(8):
    als i % 2 == 0:
        t.kleur("roze")
    anders:
        t.kleur("paars")
    t.punt(22)
    t.vooruit(26)
```

### 6A · Ontwerp een logo

```python
%%nederpython
functie berg(maat):
    voor i in bereik(3):
        t.vooruit(maat)
        t.links(120)

berg(130)
t.kleur("groen")
berg(90)
t.kleur("oranje")
berg(50)
```

### 6B · Bouw een straat

```python
%%nederpython
functie huis(maat):
    voor i in bereik(4):
        t.vooruit(maat)
        t.links(90)
    t.links(90)
    t.vooruit(maat)
    t.rechts(90)
    voor i in bereik(3):
        t.vooruit(maat)
        t.links(120)
    t.pen_omhoog()
    t.rechts(90)
    t.vooruit(maat)
    t.links(90)
    t.vooruit(maat + 10)
    t.pen_omlaag()

huis(40)
huis(55)
huis(65)
```

### 6C · Maak een sein

```python
%%nederpython
functie sein(lengte):
    als lengte < 20:
        t.kleur("rood")
    anders:
        t.kleur("blauw")
    t.vooruit(lengte)
    t.pen_omhoog()
    t.vooruit(10)
    t.pen_omlaag()

sein(10)
sein(30)
sein(30)
sein(10)
sein(30)
```

