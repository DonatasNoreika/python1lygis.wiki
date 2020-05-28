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

# Užduotys

# 1 užduotis
Sukurti programą, kuri:
* Turėtų klasę Automobilis
* Automobilis turėtų savybes: metai, modelis, kuro_tipas
* Automobilis turėtų metodus: vaziuoti, stoveti, pildyti_degalu, kurie atitinkamai atspausdintų „Važiuoja“, „Priparkuota“, „Degalai įpilti“
* Sukūrus objektą, automatiškai atspausdintų automobilio metus, modelį ir kuro tipą
* Turėtų klasę Elektromobilis (jo tėvinis objektas – Automobilis)
* Elektromobilis pakeistų Automobilio metodą pildyti_degalu taip, kad jis atspausdintų „Baterija įkrauta“
* Elektromobilis turėtų metodą vaziuoti_automonomiškai, kuris spausdintų „Važiuoja autonomiškai“

* Sukurti norimą Automobilio objektą
* Sukurti norimą Elektromobilio objektą
* Su sukurtu Automobilio objektu paleisti funkcijas vaziuoti, stoveti, pildyti_degalu
* Su sukurtu Elektromobilio objektu paleisti funkcijas vaziuoti, stoveti, pildyti_degalu, vaziuoti_automonomiškai

# 2 užduotis
Sukurti programą, kuri:
* Turėtų klasę Darbuotojas
* Darbuotojas turėtų savybes: vardas, valandos_ikainis, dirba_nuo
* Turėtų privatų metodą kuris paskaičiuotų, kiek darbuotojas nudirbo dienų nuo įvestos dienos (dirba_nuo) iki šiandien (turint omeny, kad darbuotojas dirba 7 dienas per savaitę)
* Turėtų metodą paskaiciuoti_atlyginima, kuris panaudodamas aukščiau aprašytu metodu, paskaičiuotų bendrą atlyginimą (turint omeny, kad darbuotojas dirba 8 valandas per dieną)
* Turėtų klasę NormalusDarbuotojas, kuri pakeistų Darbuotojo klasę taip, kad ji skaičiuotų atlyginimą, dirbant darbuotojui 5 dienas per savaitę

* Sukurti norimą Darbuotojo objektą
* Sukurti norimą NormalusDarbuotojas objektą
* Su abiem objektais paleisti funkciją paskaiciuoti_atlyginima

# 3 užduotis
## 1 etapas:
Sukurti programą, kuri leistų vartotojui:
* Įvesti savo pajamas ir išlaidas (per konsolę)
* Peržiūrėti savo balansą
* Peržiūrėti visų pajamų ir išlaidų ataskaitą

Programos reikalavimai:
* Turi būti sukurtos klasės: _Biudzetas_, _PajamuIrasas_, _IslaiduIrasas_, failas _main_
* Klasėje _Biudzetas_ turi būti sąrašai _pajamos_ ir _islaidos_ (gali būti static, ne __init__ metode), kuriuose atitinkamai būtų saugomi pajamų (_PajamuIrasas_) ir išlaidų (_IslaiduIrasas_) objektai.
* Klasėje _Biudzetas_ turi būti metodai _ivesti_pajamas_ ir _ivesti_islaidas_, kuriuos iškvietus atitinkamai būti sukuriami objektai su vartotojo įvestais duomenimis ir įdėti į atitinkamą sąrašą (pajamų ar išlaidų).
* Klasėje _Biudzetas_ turi būti metodas _gauti_balansa_, kuris atitinkamai gražintų dabartinį sąskaitos balansą. Taip pat metodas _gauti_ataskaita_, kurį iškvietus, būtų atspausdinti visų pajamų ir išlaidų įrašai: _data_, jų tipas (pajamos ar išlaidos, _suma_, _kategorija_.
* Klasės _PajamuIrasas_ ir _IslaiduIrasas_ turi savybes _suma_ ir _kategorija_, taip pat _data_, kuri automatiškai išsaugo įrašo sukūrimo datą ir laiką.
* Faile _main_ pradžioje galima kurti objektus ir kviesti metodus (įvesti pajamas bei išlaidas, rodyti balansą ar ataskaitą). Galiausiai _main_ faile turėtų atsirasti visa logika, susijusi su vartotojo meniu ir jo duomenų suvedimu.
* Pajamos ir išlaidos kol kas niekur fiziškai nesaugoma, todėl uždarius programą, turės būti sukuriami iš naujo.

## 2 etapas:
* Sukurti tėvinę klasę _Irasas_, kurioje būtų savybės _suma_ ir _kategorija_, iš kurios klasės _PajamuIrasas_ ir _IslaiduIrasas_ paveldėtų visas savybes.
* Perdaryti klasę _Biudzetas_ taip, kad vietoje dviejų sąrašų _pajamos_ ir _islaidos_ būtų naudojamas vienas – _zurnalas_, kuriame būtų saugomi tiek pajamų, tiek išlaidų objektai.
* Atitinkamai perdaryti klasės _Biudzetas_ metodus _gauti_balansa_ ir _gauti_ataskaita_ kad pasiėmus įrašą iš žurnalo, atpažintų, ar tai yra pajamos ar išlaidos (pvz., panaudojus isinstance() metodą) ir atitinkamai atliktų veiksmus.  
* Į klasę _PajamuIrasas_ papildomai pridėti savybes _siuntejas_ ir _papildoma_informacija_, kurias vartotojas galėtų įrašyti.
* Į klasę _PajamuIrasas_ papildomai pridėti savybes _atsiskaitymo_budas_ ir _isigyta_preke_paslauga_, kurias vartotojas galėtų įrašyti.

## 3 etapas:
* Padaryti, kad vartotojui būtų leista ištrinti norimą pajamų ar išlaidų įrašą.
* Padaryti, kad vartotojui būtų leista paredaguoti norimą pajamų ar išlaidų įrašą.
* Tam rekomenduojama kiekvienam pajamų ar išlaidų įrašui sukurti unikalų ID (kurį nurodžius būtų redaguojamas ar trinamas įrašas). Jį galima būtų kurti panaudojant statinį, su kiekvieno objekto sukūrimu vienetu padidinamu klasės kintamuoju.

***
[Atsakymai](https://github.com/DonatasNoreika/python1lygis/tree/master/Programos/Objektinis%20programavimas%20II)