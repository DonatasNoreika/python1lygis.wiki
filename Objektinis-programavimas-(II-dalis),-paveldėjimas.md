# Objektinis programavimas (II dalis), paveldėjimas

**3. Paveldėjimas (Inheritance)** – galimybė apjungti panašių objektų funkcionalumą, naudojant tėvines klases. Tai leidžia nekartoti panašaus ar to paties kodo. Taip pat nekeičiant paties objekto kodo, papildyti arba keisti jo funkcionalumą.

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


kate1 = Kate("Mūza", "Pilka")
suo1 = Suo("Čakas", "Baltas")

kate1.begti()

# Bėgu

kate1.miaukseti()

# Miau

kate1.loti()

# AttributeError: 'Kate' object has no attribute 'loti'

suo1.loti()

# Au
```

**4. Polimorfizmas (Polymorphism)** – galimybė operacijas (metodus) vykdyti skirtingai, priklausomai nuo konkrečios klasės (ar duomenų tipo) realizacijos, metodo kvietėjui nežinant apie tuos skirtumus. Tai pasiekiama perrašant tam tikrus metodus vaikinėse klasėse.

Metodo (funkcijos) perrašymas (Overriding):

```python
class Gyvunas():
    def __init__(self, vardas, spalva):
        self.vardas = vardas
        self.spalva = spalva

    def begti(self):
        print("Bėgu")


class Vezlys(Gyvunas):
    def begti(self):
        print("Aš lėtai einu, ne bėgu")


vezlys = Vezlys("Tadas", "Rudas")
vezlys.begti()

# Aš lėtai einu, ne bėgu
```

Kaip pasiekti tėvinės klasės metodą:

```python
class Gyvunas():
    def __init__(self, vardas, spalva):
        self.vardas = vardas
        self.spalva = spalva

    def begti(self):
        print("Bėgu")


class Vezlys(Gyvunas):
    def begti(self):
        super().begti()
        print("Aš lėtai einu, ne bėgu")


vezlys = Vezlys("Tadas", "Rudas")
vezlys.begti()
```

## Kaip vaikinei klasei pridėti papildomas savybes:

```python
class Tevas:
    def __init__(self, vardas, pavarde):
        self.vardas = vardas
        self.pavarde = pavarde


class Vaikas(Tevas):
    def __init__(self, vardas, pavarde, mokymosi_istaiga):
        super().__init__(vardas, pavarde)
        self.mokymosi_istaiga = mokymosi_istaiga


tevas = Tevas("Rokas", "Budreika")
vaikas = Vaikas("Urtė", "Budreikaitė", "Čiurlionio menų gimnazija")

print(tevas.mokymosi_istaiga)
# AttributeError: 'Tevas' object has no attribute 'mokymosi_istaiga'

print(vaikas.mokymosi_istaiga)
# Čiurlionio menų gimnazija
```