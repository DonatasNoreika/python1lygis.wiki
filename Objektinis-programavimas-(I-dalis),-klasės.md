# Objektinis programavimas

Objektinis programavimas – programavimo būdas, naudojant objektus ir jų sąveikas

Objektas – į vieną vienetą (klasę) sutalpintos susijusios savybės ir funkcionalumas (kintamieji, funkcijos ir t.t.)

## Kaip sukuriama objekto klasė:

```python
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos
```

Objekto klasė duomenų nesaugo. Ji yra lyg instrukcija, pagal kurią
sukuriamas objektas (kuris saugo objekto duomenis).

__init__ metodas (konstruktorius) yra automatiškai įvykdomas kuriant
objektą. Jame gali būti inicijuojamos savybės (objekto kintamieji),
paleidžiami metodai (funkcijos) ir t. t.

Objekto kintamieji vadinami savybėmis (Property), o funkcijos –
metodais (Methods)

## Kaip sukuriami objektai:

Objekto klasė:
```python
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos
```

Sukurti (inicijuoti) objektai:
```python
kate1 = Kate("pilka", 4)
kate2 = Kate("juoda", 3)
```

Iškviesti objektai:
```python
print(kate1.spalva)
print(kate2.kojos)

# juoda
# 3
```

Pakeistos savybės:
```python
kate2.kojos = 4
print(kate1.kojos)
print(kate2.kojos)

# 4
# 4
```

Kaip sukuriamas metodas (objekto funkcija):

```python
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos


    def miaukseti(self):
        print("Miau")
```

```python
kate1 = Kate("pilka", 4)
kate1.miaukseti()

# Miau
```

## 4 objektinio programavimo principai:
1. Inkapsuliacija (Encapsulation) – vidiniai objekto (klasės) duomenys
yra slepiami ir pasiekiami tik metodais (savybėmis, funkcijomis). Tai
leidžia neprisirišti prie vidinės objekto struktūros, jį nesunkiai pakeisti
kitu arba pakeisti jo struktūrą, nekeičiant pirminio kodo

2. Abstrakcija (Abstraction) – galimybė naudotis objektais,
nesigilinant į tai, kaip jie veikia. Supaprastina objektų naudojimą,
sumažina pakeitimų poveikį likusiams kodui

Kiti du - kitoje paskaitoje

```python
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos

    def _judinti_kojas(self):
        pass

    def _ziureti_kur_begi(self):
        pass

    def begti(self):
        self._judinti_kojas()
        self._ziureti_kur_begi()
        print("Bėgu")
```

```python
muza = Kate("pilka", 4)
muza.begti()

# Bėgu
```

## Kaip sukurti objektą su skirtingu kiekiu savybių:

```python
class Kate:
    def __init__(self, spalva = "juoda", kojos = 4):
        self.spalva = spalva
        self.kojos = kojos
```

```python
kate3 = Kate("pilka", 4)
print(kate3.spalva, kate3.kojos)

# pilka 4
```

```python
kate4 = Kate()
print(kate4.spalva, kate4.kojos)

# Juoda 4
```

## Kaip sukurti metodą su skirtingu kiekiu argumentų:

```python
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos

    def miaukseti(self, zinute = "Miau", kiekis = 1):
        print(zinute * kiekis)
```

```python
kate5 = Kate("Juoda", 4)

print(kate5.miaukseti())
# Miau

print(kate5.miaukseti("Murrrr", 5))
# MurrrrMurrrrMurrrrMurrrrMurrrr
```

## Kaip pakeisti objekto spausdinimą (__str__ metodas):

```python
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos
```

```python
kate5 = Kate("Juoda", 4)
print(kate5)

# <__main__.Kate object at 0x000001CADACB6940>
```

```python
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos

    def __str__(self):
        return f"Spalva: {self.spalva}, kojos: {self.kojos}"
```

```python
kate5 = Kate("Juoda", 4)
print(kate5)

# Spalva: Juoda, kojos: 4
```

## Simbolių eilutė (String) kaip objektas

```python
pasisveikinimas = "Sveikas, pasauli"

# Objekto tipas, pavadinimas
print(type(pasisveikinimas))

# <class 'str'>


# Vieta darbinėje atmintyje
print(id(pasisveikinimas))

# 2053418975424


# Reikšmė
print(pasisveikinimas)

# Sveikas, pasauli


print(pasisveikinimas.split())

# ['Sveikas,', 'pasauli']


print(pasisveikinimas.upper())

# SVEIKAS, PASAULI
```

[https://www.youtube.com/watch?v=YfleC1nWM6A](https://www.youtube.com/watch?v=YfleC1nWM6A)

## Kaip objektus sudėti į masyvą ir iš jo išimti:

```python
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos


kates = []

kate1 = Kate("Juoda", 4)
kate2 = Kate("Balta", 4)
kate3 = Kate("Pilka", 4)

kates.append(kate1)
kates.append(kate2)
kates.append(kate3)

for kate in kates:
    print(kate.spalva, kate.kojos)

# Juoda 4
# Balta 4
# Pilka 4
```
## Kad nereikėtų taip kartotis:

```python
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos


class Kates:
    def __init__(self):
        self.kates = []


    def sukurti_kate(self, spalva, kojos):
        kate = Kate(spalva, kojos)
        self.kates.append(kate)


    def atspausdinti_kates(self):
        for kate in self.kates:
            print(kate.spalva, kate.kojos)

kates = Kates()

kates.sukurti_kate("Juoda", 4)
kates.sukurti_kate("Balta", 4)
kates.sukurti_kate("Pilka", 4)
kates.atspausdinti_kates()

# Juoda 4
# Balta 4
# Pilka 4
```
## Dar vienas variantas:

```python
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos

    def __repr__(self):
        return f"Katė: spalva - {self.spalva}, kojų kiekis {self.kojos}"


kates = []


def irasyti_kate(nauja_spalva, nauja_kojos):
    nauja_kate = Kate(nauja_spalva, nauja_kojos)
    kates.append(nauja_kate)


def pavaizduoti_visas_kates():
    for viena_kate in kates:
        print(viena_kate)


while True:
    variantas = int(input("Pasirinkite veiksmą: 1 - įveskite katę, 2 - peržiūrėti kates"))
    if variantas == 1:
        spalva = input("Įveskite katės spalvą")
        kojos = input("Įveskite katės kojų kiekį")
        irasyti_kate(spalva, kojos)
    if variantas == 2:
        pavaizduoti_visas_kates()
    if variantas == 0:
        break

```

# Užduotys

## 1 užduotis:

Parašyti klasę Sakinys, kuri turi savybę tekstas ir metodus, kurie:
* Gražina tekstą atbulai
* Gražina tekstą mažosiomis raidėmis
* Gražina tekstą didžiosiomis raidėmis
* Gražina žodį pagal nurodytą eilės numerį
* Gražina, kiek tekste yra nurodytų simbolių arba žodžių
* Gražina tekstą su pakeistu nurodytu žodžiu arba simboliu
* Atspausdina, kiek sakinyje yra žodžių, skaičių, didžiųjų ir mažųjų raidžių

Susikurti kelis klasės objektus ir išbandyti visus metodus

## 2 užduotis:

Sukurti klasę Sukaktis, kuri turėtų savybę data (galima atskirai įvesti metus, mėnesius ir kt.) ir metodus, kurie:
* Gražina, kiek nuo įvestos sukakties praėjo metų, savaičių, dienų, valandų, minučių, sekundžių
* Gražina, ar nurodytos sukakties metai buvo keliamieji
* Atima iš nurodytos datos nurodytą kiekį dienų ir gražina naują datą
* Prideda prie nurodytos datos nurodytą kiekį dienų ir gražina naują datą

## 3 užduotis:

* Perdaryti 1 užduotį taip, kad jei kuriant objektą, nepaduodamas joks tekstas, veiksmai turi būti atliekami su „Zen of Python“ tekstu
* Perdaryti 2 užduotį taip, kad jei kuriant objektą, nepaduodamas jokia data, veiksmai turi būti atliekami su programuotojo gimtadieniu

## 4 užduotis:

* Perdaryti 1 užduotį taip, kad spausdinant sakinio objektą, spausdintų ne objekto adresą, o įvestą tekstą
* Perdaryti 2 užduotį taip, kad spausdinant datos objektą, spausdintų ne objekto adresą, o įvestą datą

## 5 užduotis:

Padaryti minibiudžeto programą, kuri:
* Leistų vartotojui įvesti pajamas
* Leistų vartotojui įvesti išlaidas
* Leistų vartotojui parodyti pajamų/išlaidų balansą
* Leistų vartotojui parodyti biudžeto ataskaitą (visus pajamų ir išlaidų įrašus su sumomis)
* Leistų vartotojui išeiti iš programos

***
## Rekomendacija, kaip galima būtų padaryti:
* Programa turi turėti klasę _Irasas_, kuri turėtų argumentus _tipas_ (_Pajamos_ arba _Išlaidos_) ir _suma_. Galima prirašyti __str__ metodą, kuris gražintų, kaip bus atvaizduojamas spausdinamas objektas.
* Programa turi turėti klasę _Biudzetas_, kurioje būtų:
1. Metodas __init__, kuriame sukurtas tuščias sąrašas _zurnalas_, į kurį bus dedami sukurti pajamų ir išlaidų objektai
2. Metodas prideti_pajamu_irasa(self, suma), kuris priimtų paduotą sumą, sukurtų pajamų objektą ir įdėtų jį į biudžeto žurnalą
3. Metodas prideti_islaidu_irasa(self, suma), kuris priimtų paduotą sumą, sukurtų išlaidų objektą ir įdėtų jį į biudžeto žurnalą
4. Metodas gauti_balansą(self), kuris gražintų žurnale laikomų pajamų ir išlaidų balansą.
5. Metodas parodyti_ataskaita(self), kuris atspausdintų visus pajamų ir išlaidų įrašus (nurodydamas kiekvieno įrašo tipą ir sumą).

***
[Atsakymai](https://github.com/DonatasNoreika/python1lygis/tree/master/Programos/Objektinis%20programavimas%20I)

[Atsakymas: minibiudžetas](https://github.com/DonatasNoreika/minibiudzetas)