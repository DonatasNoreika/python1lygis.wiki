# Objektinis programavimas (II dalis), paveldėjimas

**3. Paveldėjimas (Inheritance)** – galimybė apjungti panašių objektų
funkcionalumą, naudojant tėvines klases. Tai leidžia nekartoti panašaus
ar to paties kodo. Taip pat nekeičiant paties objekto kodo, papildyti arba
keisti jo funkcionalumą.

```python
class Gyvunas():
    def __init__(self, vardas, spalva):
        self.vardas = vardas
        self.spalva = spalva

    def begti(self):
        print("Bėgu")


class Kate(Gyvunas):
    def miaukseti(self):
        print("Miau")


class Suo(Gyvunas):
    def loti(self):
        print("Au")


vezlys = Gyvunas("Tadas", "Rudas")
vezlys.begti()

# Bėgu

vezlys.miaukseti()

# AttributeError: 'Gyvunas' object has no attribute 'miaukseti'
```