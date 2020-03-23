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


## Kad kodas būtų paleidžiamas tik tiesiogiai paleidžiant failą:
