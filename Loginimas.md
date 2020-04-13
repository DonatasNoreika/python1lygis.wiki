## Kaip tikrinti kodą PRINT funkcijų pagalba:
```python
def dalyba(a, b):
    return a / b

a = 10
b = 5

padalinom = dalyba(a, b)
print(f"Dalyba: {a} / {b} = {padalinom}")

# Dalyba: 10 / 5 = 2.0
```

## Kaip tikrinti kodą loginimo pagalba:
```python
import logging

def dalyba(a, b):
    return a / b

a = 10
b = 5

padalinom = dalyba(a, b)
logging.warning(f"Dalyba: {a} / {b} = {padalinom}")

# WARNING:root:Dalyba: 10 / 5 = 2.0
```

**Bet**: taip negerai, nes informacija apie atliktus veiksmus neturi būti warning lygio

## Kokie yra loginimo pranešimų lygiai:
**DEBUG** Detailed information, typically of interest only when diagnosing problems.

**INFO** Confirmation that things are working as expected.

**WARNING** An indication that something unexpected happened, or indicative of some problem in the near future (e.g. ‘disk space low’). The software is still working as expected.

**ERROR** Due to a more serious problem, the software has not been able to perform some function.

**CRITICAL** A serious error, indicating that the program itself may be unable to continue running.

## Kaip nustatyti loginimo pranešimų lygį:
```python
import logging

logging.basicConfig(level=logging.DEBUG)

def dalyba(a, b):
    return a / b

a = 10
b = 5

padalinom = dalyba(a, b)

logging.debug(f"Dalyba: {a} / {b} = {padalinom}")

# DEBUG:root:Dalyba: 10 / 5 = 2.0
```

## Kaip nustatyti loginimą į failą:
```python
import logging

logging.basicConfig(filename='aritmetika.log', level=logging.DEBUG)

def dalyba(a, b):
    return a / b

a = 10
b = 5
padalinom = dalyba(a, b)

logging.debug(f"Dalyba: {a} / {b} = {padalinom}")
```

**faile aritmetika.log:**
```
# DEBUG:root:Dalyba: 10 / 5 = 2.0
```

## Kaip nustatyti loginimo pranešimų formatą:
[https://docs.python.org/3/library/](https://docs.python.org/3/library/)

```python
import logging

logging.basicConfig(filename='aritmetika.log', level=logging.DEBUG, format='%(asctime)s:%(levelname)s:%(message)s')

def dalyba(a, b):
    return a / b

a = 10
b = 5

padalinom = dalyba(a, b)
logging.debug(f"Dalyba: {a} / {b} = {padalinom}")
```

**faile aritmetika.log:**
```
2020-04-13 15:29:00,473:DEBUG:Dalyba: 10 / 5 = 2.0
```

## Loginimas su objektais:
```python
import logging

logging.basicConfig(filename='asmenys.log', level=logging.INFO, format='%(asctime)s:%(levelname)s:%(message)s')

class Asmuo:

    def __init__(self, vardas, pavarde):
        self.vardas = vardas
        self.pavarde = pavarde
        logging.info(f"Sukurtas darbuotojas: {self.vardas} {self.pavarde}")

tadas = Asmuo("Tomas", "Kucinskas")
rokas = Asmuo("Rokas", "Radzevicius")
```

**faile asmenys.log:**
```
2020-04-13 15:31:00,451:INFO:Sukurtas darbuotojas: Tomas Kucinskas
2020-04-13 15:31:00,451:INFO:Sukurtas darbuotojas: Rokas Radzevicius
```

## Savo logerio sukūrimas:

**Faile asmenys.py:**
```python
import logging

logging.basicConfig(filename='asmenys.log', level=logging.INFO, format='%(asctime)s:%(levelname)s:%(message)s')

class Asmuo:

    def __init__(self, vardas, pavarde):
        self.vardas = vardas
        self.pavarde = pavarde
        logging.info(f"Sukurtas darbuotojas: {self.vardas} {self.pavarde}")

tadas = Asmuo("Tomas", "Kucinskas")
rokas = Asmuo("Rokas", "Radzevicius")
```

**Faile aritmetika.py:**
```python
import logging
import log_asmenys

logging.basicConfig(filename='aritmetika.log', level=logging.DEBUG, format='%(asctime)s:%(levelname)s:%(name)s:%(message)s')

def dalyba(a, b):
    return a / b

a = 10
b = 5

padalinom = dalyba(a, b)
logging.debug(f"Dalyba: {a} / {b} = {padalinom}")
```
**Rezultatas:**
Failo aritmetika.log nėra
**Faile asmenys.log:**
```
2020-04-13 15:40:31,564:INFO:Sukurtas darbuotojas: Tomas Kucinskas
2020-04-13 15:40:31,564:INFO:Sukurtas darbuotojas: Rokas Radzevicius
```