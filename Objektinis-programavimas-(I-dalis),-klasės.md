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
    def __init__(self, vardas, amzius, spalva="juoda"):
        # Savybės:
        self.vardas = vardas
        self.amzius = amzius
        self.spalva = spalva

    # Metodas:
    def miaukseti(self, miauksejimas="Miau", kartai=1):
        print(miauksejimas * kartai)

    def __str__(self):
        return f"Katė vardu {self.vardas}"

    def __repr__(self):
        return f"Katė vardu {self.vardas}"


kates = []

while True:
    pasirinkimas = int(input("Pasirinkite:\n1 - įvesti katę\n2 - peržiūrėti visas kates\n3 - išeiti iš programos\n"))
    if pasirinkimas == 1:
        vardas = input("Įveskite katės vardą")
        amzius = int(input("Įveskite katės amžių"))
        spalva = input("Įveskite katės spalvą")
        kate = Kate(vardas, amzius, spalva)
        kates.append(kate)
    if pasirinkimas == 2:
        for kate in kates:
            print(kate)
    if pasirinkimas == 3:
        print("Viso gero")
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
* Atspausdina, kiek nuo įvestos sukakties praėjo metų, savaičių, dienų, valandų, minučių, sekundžių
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