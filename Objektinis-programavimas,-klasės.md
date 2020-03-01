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