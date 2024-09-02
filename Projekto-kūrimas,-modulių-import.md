# Kaip sukurti projektą su daug katalogų ir failų

**Projekte turime du .py failus**

Failas _mano_modulis.py_:
```python
kintamasis = "Čia yra testinis kintamasis"

print("mano_modulis sėkmingai importuotas!")

def parasyti_atbulai(sakinys):
    print(sakinys[::-1])
```

Failas _mano_pagrindinis.py_:
```python
import mano_modulis

sakinys = "Sveikas, pasauli!"
atbulai = mano_modulis.parasyti_atbulai(sakinys)

# mano_modulis sėkmingai importuotas!
# !iluasap ,sakievS
```

## Importuoti modulį kaip:
```python
import mano_modulis as mm

sakinys = "Sveikas, pasauli!"
atbulai = mm.parasyti_atbulai(sakinys)

# mano_modulis sėkmingai importuotas!
# !iluasap ,sakievS
```

## Importuoti tik funkciją:
```python
from mano_modulis import parasyti_atbulai

sakinys = "Sveikas, pasauli!"
atbulai = parasyti_atbulai(sakinys)

# mano_modulis sėkmingai importuotas!
# !iluasap ,sakievS
```

## Importuoti daugiau:
```python
from mano_modulis import parasyti_atbulai, kintamasis

sakinys = "Sveikas, pasauli!"
atbulai = parasyti_atbulai(sakinys)
print(kintamasis)

# mano_modulis sėkmingai importuotas!
# !iluasap ,sakievS
# Čia yra testinis kintamasis
```

## Importuoti vieną jų kaip trumpinį:
```python
from mano_modulis import parasyti_atbulai as pa, kintamasis

sakinys = "Sveikas, pasauli!"
atbulai = pa(sakinys)
print(kintamasis)

# mano_modulis sėkmingai importuotas!
# !iluasap ,sakievS
# Čia yra testinis kintamasis
```

## Importuoti viską:
```python
from mano_modulis import *

sakinys = "Sveikas, pasauli!"
atbulai = parasyti_atbulai(sakinys)
print(kintamasis)

# mano_modulis sėkmingai importuotas!
# !iluasap ,sakievS
# Čia yra testinis kintamasis
```
## Kad kodas būtų paleidžiamas tik tiesiogiai paleidžiant failą:
```python
kintamasis = "Čia yra testinis kintamasis"

print("mano_modulis sėkmingai importuotas!")

def parasyti_atbulai(sakinys):
    print(sakinys[::-1])

if __name__ == '__main__':
    print("Kodas vykdomas tik leidžiant tiesiogiai")
```

Failas _mano_pagrindinis.py_:
```python
import mano_modulis

sakinys = "Sveikas, pasauli!"
atbulai = mano_modulis.parasyti_atbulai(sakinys)

# mano_modulis sėkmingai importuotas!
# !iluasap ,sakievS
```

# Importuoti modulį iš kito katalogo:

**Projekte turime du .py failus, taip pat katalogą moduliai su dar vienu .py failu**

Failas _moduliai/mano_modulis_3.py_:
```python
kintamasis3 = "Čia yra testinis kintamasis 3"

print("mano_modulis_3 sėkmingai importuotas!")

def parasyti_atbulai3(sakinys):
    print(sakinys[::-1])
```

Failas _mano_pagrindinis.py_ (neteisingas import):
```python
import mano_modulis_3

# ModuleNotFoundError: No module named 'mano_modulis_3'
```

Teisingas import:
```python
import moduliai.mano_modulis_3 as mm3
print(mm3.kintamasis3)

# mano_modulis_3 sėkmingai importuotas!
# Čia yra testinis kintamasis 3
```

## Kaip importuoti modulius iš to paties katalogo (absolute import):

Failas _moduliai/mano_pagrindinis_3.py_:
```python
from moduliai.mano_modulis_3 import kintamasis3

print(kintamasis3)

# mano_modulis_3 sėkmingai importuotas!
# Čia yra testinis kintamasis 3
```

## Kitas importavimo iš to paties katalogo būdas (relative import):

Failas _moduliai/mano_pagrindinis_3.py_:
```python
from .mano_modulis_3 import kintamasis3

print(kintamasis3)

# mano_modulis_3 sėkmingai importuotas!
# Čia yra testinis kintamasis 3
```
. – tame pačiame pakete (kataloge)

.. – aukščiau esančiame pakete (kataloge)

! Parodyti, kaip paleisti failą iš cmd

# Importavimas iš standartinės Python bibliotekos
```python
import random

pasirinkimai = ["Istorija", "Fizika", "Medicina", "Informatika"]
pasirinktas_kursas = random.choice(pasirinkimai)
print(pasirinktas_kursas)

# Istorija
```

```python
import math

saknis = math.sqrt(9)
print(saknis)

# 3
```

```python
from datetime import date
import calendar

print(date.today())
print(calendar.isleap(2017))
print(calendar.isleap(2020))

# 2019-03-29
# False
# True
```

```python
import os

print(os.getcwd())

# C:\Users\Donoras\CodeAcademy\projektas
```

# Projekto per kelis failus pavyzdys:

## faile models/automobilis.py:
```python
from dataclasses import dataclass

@dataclass
class Automobilis:
    marke: str
    modelis: str
    metai: int

```

## faile models/elektromobilis.py:
```python
from dataclasses import dataclass
from models.automobilis import Automobilis

@dataclass
class Elektromobilis(Automobilis):
    marke: str
    modelis: str
    metai: int
    talpa: int

```

## faile garazas.py:

```python
from models.elektromobilis import Automobilis, Elektromobilis


class Garazas:
    def __init__(self):
        self.automobiliai = []

    def prideti_auto(self):
        marke = input("Markė: ")
        modelis = input("Modelis: ")
        metai = int(input("Metai: "))
        auto = Automobilis(marke, modelis, metai)
        self.automobiliai.append(auto)

    def prideti_elektromobili(self):
        marke = input("Markė: ")
        modelis = input("Modelis: ")
        metai = int(input("Metai: "))
        talpa = int(input("Baterijos talpa: "))
        auto = Elektromobilis(marke, modelis, metai, talpa)
        self.automobiliai.append(auto)

    def atvaizduoti_auto(self):
        for auto in self.automobiliai:
            print(auto)
```

## faile app.py:
```python
from garazas import Garazas

garazas = Garazas()

if __name__ == "__main__":
    while True:
        veiksmas = int(input("1 - įvesti automobilį\n2 - įvesti elektromobilį\n3 - peržiūrėti\n0 - išeiti\n"))
        match veiksmas:
            case 1:
                garazas.prideti_auto()
            case 2:
                garazas.prideti_elektromobili()
            case 3:
                garazas.atvaizduoti_auto()
            case 0:
                break

```

## Visi standartinės Python bibliotekos moduliai:

[https://docs.python.org/3/library/](https://docs.python.org/3/library/)

# Užduotys

## 1 užduotis
Python faile padaryti šiuos veiksmus (atskirai, ne iškart):
1. Importuoti modulį datetime. Atsispausdinti šiandienos datą ir laiką kartu, tik datą (date.today()) bei tik laiką (.now().time()).
2. Iš paketo datetime importuoti modulį date. Atsispausdinti šiandienos datą.
3. Iš paketo datetime importuoti modulį date kaip data (as data). Atsispausdinti šiandienos datą.

## 2 užduotis
Sukurti naują projektą (PyCharm programoje)
Jame sukurti failą modulis.py, kuriame:
* Kintamajam kintamasis priskirti reikšmę „Čia yra kintamasis“
* Sukurti funkciją funkcija(), kuri atspausdina „Čia yra funkcija“.
* Sukurti klasę Objektas, kurį iniciavus atspausdina „Čia yra klasė“.

Sukurti failą main.py, kuriame:
* Importuoti modulį modulis
* Atspausdinti importuotą kintamąjį kintamasis
* Paleisti importuotą funkciją funkcija()
* Inicijuoti importuotos klasės Objektas() objektą

## 3 užduotis
* Sukurti naują projektą mokymas
* Projekto kataloge sukurti katalogą modules
* Kataloge modules sukurti failą kursas.py
* Faile kursas.py sukurti objekto klasę Kursas, kuri turėtų savybes pavadinimas, destytojas, trukme, taip pat metodą destyti(), kuris spausdintų „Vyksta mokymas!“
* Kataloge modules sukurti antrą failą python_kursas.py
* Faile python_kursas.py sukurti objekto klasę PythonKursas, kuri paveldėtų viską iš klasės Kursas, bei perrašytų metodą destyti() taip, kad jis spausdintų „Vyksta programavimas!“

* Pagrindiniame projekto kataloge sukurti failą main.py
* Faile main.py importuoti PythonKursas modulį (failą)
* Faile main.py inicijuoti Kursas objektą su norimomis savybėmis
* Faile main.py inicijuoti PythonKursas objektą su norimomis savybėmis
* Paleisti abiejų objektų metodą destyti()

## 4 užduotis
Perdaryti biudžeto programą su klasėmis (iš 6 paskaitos) taip, kad visos klasės būtų skirtinguose failuose.

***
[Atsakymai](https://github.com/DonatasNoreika/python1lygis/tree/master/Programos/Projekt%C5%B3%20k%C5%ABrimas%2C%20moduli%C5%B3%20importavimas)

[Biudžetas su daug failų (4 užduotis)](https://github.com/DonatasNoreika/biudzetas_su_daug_failu)
