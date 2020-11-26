# Funkcijos

```python
def pasisveikinti():
    print("Sveikas, pasauli!")

pasisveikinti()
pasisveikinti()
pasisveikinti()

# Sveikas, pasauli!
# Sveikas, pasauli!
# Sveikas, pasauli!
```

## Funkcijos su argumentais:

```python
def pasisveikinti(vardas):
    print(f"Sveikas, {vardas}")

pasisveikinti("Tomas")
pasisveikinti("Jonas")
pasisveikinti("")

# Sveikas, Tomas
# Sveikas, Jonas
# Sveikas, 
```

```python
def kvadratas(skaicius):
    kvadratu = skaicius ** 2
    print(kvadratu)

kvadratas(2)
# 4
```

## Funkcijos su gražinama reikšme (return):

Funkcijos be return trūkumas:
```python
def kvadratu(skaicius):
    rezultatas = skaicius ** 2
    print(rezultatas)

kvadratu(3)
# 9

daugyba = kvadratu(3) * 2
print(daugyba)
# TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'

print(kvadratu(3))
None
```

Su return:
```python
def kvadratu(skaicius):
    rezultatas = skaicius ** 2
    return rezultatas

daugyba = kvadratu(3) * 2
print(daugyba)
# 18
```

## Funkcijos su keliais argumentais:

```python
def skaiciu_suma(skaicius1, skaicius2, skaicius3):
    suma = skaicius1 + skaicius2
    daugyba = suma * skaicius3
    return daugyba

print(skaiciu_suma(2, 5, 20))
# 140
```

## Funkcijos su nebūtinais argumentais:

```python
def skaiciu_suma(skaicius1, skaicius2, skaicius3=1):
    rezultatas = (skaicius1 + skaicius2) * skaicius3
    return rezultatas


print(skaiciu_suma(2, 5, 4))
# 28

print(skaiciu_suma(2, 5))
# 7
```

```python
def skaiciu_suma(skaicius1=10, skaicius2=10, skaicius3=1):
    rezultatas = (skaicius1 + skaicius2) * skaicius3
    return rezultatas

print(skaiciu_suma())
print(skaiciu_suma(2))
print(skaiciu_suma(2, 5))
print(skaiciu_suma(2, 5, 4))

# 20
# 12
# 7
# 28
```

## Kaip priskirti konkretų argumentą (-us):

```python
def skaiciu_suma(skaicius1=10, skaicius2=10, skaicius3=1):
    rezultatas = (skaicius1 + skaicius2) * skaicius3
    return rezultatas

print(skaiciu_suma(skaicius3=3))
print(skaiciu_suma(skaicius1=20, skaicius3=3))

# 60
# 90
```

## Funkcijos su neribotais argumentais:

```python
def daug_kvadratu(*args):
    for skaicius in args:
        print(skaicius ** 2)


daug_kvadratu(4, 5, 7, 8, 9, 10)

# 16
# 25
# 49
# 64
# 81
# 100
```

```python
def spausdinti_reiksmes(**kwargs):
    for raktas, reiksme in kwargs.items():
        print(raktas, reiksme)


spausdinti_reiksmes(vardas="Tomas", pavarde="Rutkauskas", lytis="Vyras", amzius=29, daiktai=["Telefonas", "Ausinės", "Krepšys"])

# vardas Tomas
# pavarde Rutkauskas
# lytis Vyras
# amzius 29
# daiktai ['Telefonas', 'Ausinės', 'Krepšys']
```

## Funkcijos su įprastais ir neribotais argumentais:

```python
def spausdinti_reiksmes(vardas, pavarde, **kwargs):
    print(f"Vardas: {vardas}, Pavardė: {pavarde}")
    for raktas, reiksme in kwargs.items():
        print(raktas, reiksme)

spausdinti_reiksmes("Tomas", "Rutkauskas", lytis="Vyras", amzius=29, daiktai=["Telefonas", "Ausinės", "Krepšys"])

# Vardas: Tomas, Pavardė: Rutkauskas
# lytis Vyras
# amzius 29
# daiktai ['Telefonas', 'Ausinės', 'Krepšys']
```

```python
def spausdinti_reiksmes(skaicius1, skaicius2, *args):
    print("Skaičių suma: ", skaicius1 + skaicius2)
    for vienas in args:
        print(vienas)


spausdinti_reiksmes(5, 2, "Labas", 5.26)

# Skaičių suma:  7
# Labas
# 5.26
```

## Globalūs ir lokalūs kintamieji

```python
globalus = 10

def funkcija():
    lokalus = 12
    suma = globalus + lokalus
    print(suma)

kita_suma = globalus + lokalus
print(kita_suma)
# NameError: name 'lokalus' is not defined

funkcija()
# 22
```

## Funkcijos komentavimas (Dostring)

```python
def funkcija(parametras1, parametras2):
    '''
    
    :param parametras1:
    :param parametras2:
    :return:
    '''
    return
```

```python
def funkcija(parametras1, parametras2):
    '''
    Ši funkcija visiškai nieko nedaro
    :param parametras1: Nereikalingas parametras
    :param parametras2: Dar vienas nereikalingas
    parametras
    :return: Nieko negražina
    '''
    return
```

## Anoniminės (Lambda) funkcijos
Tai supaprastinta funkcija, paprastai naudojama tik kartą, visas kodas telpa vienoje eilutėje.

Paprastą funkciją:
```python
def kvadratu(a):
    return a ** 2
```
Galima pakeisti į:
```python
lambda a: a ** 2
```
Ją taip pat galima prisiskirti kintamajam ir iškviesti:
```python
kvadratu = lambda a: a ** 2

print(kvadratu(2))
```

Bet naudingiau panaudoti, pavyzdžiui, tokiu atveju:
```python
sarasas = [2, 5, 4, 65, 78, 99, 38]

sarasas2 = map(lambda a: a ** 2, sarasas)

for skaicius in sarasas2:
    print(skaicius)
```

Dar poros 
```python
daugyba_is_saves = [lambda i=skaicius: i*i for skaicius in range(1, 6)]
for vienas in daugyba_is_saves:
    print(vienas())

# 1
# 4
# 9
# 16
# 25
```

```python
keliamieji = [lambda i=metai: i for metai in range(1900, 2100) if (metai % 400 == 0) or (metai % 100 != 0 and metai % 4 == 0)]
for vienas in keliamieji:
    print(vienas())
    
# 1904
# 1908
# 1912
# 1916
# 1920
# 1924
# 1928
# 1932
# 1936
# 1940
# 1944
# 1948
# 1952
# 1956
# 1960
# 1964
# 1968
# 1972
# 1976
# 1980
# 1984
# 1988
# 1992
# 1996
# 2000
# 2004
# 2008
# 2012
# 2016
# 2020
# 2024
# 2028
# 2032
# 2036
# 2040
# 2044
# 2048
# 2052
# 2056
# 2060
# 2064
# 2068
# 2072
# 2076
# 2080
# 2084
# 2088
# 2092
# 2096
```

# Užduotys

## 1 užduotis
Sukurkite ir išsibandykite funkcijas, kurios:
1. Gražinti trijų paduotų skaičių sumą.
2. Gražintų paduoto sąrašo iš skaičių, sumą.
3. Atspausdintų didžiausią iš kelių paduotų skaičių (panaudojant *args).
4. Gražintų paduotą stringą atbulai.
5. Atspausdintų, kiek paduotame stringe yra žodžių, didžiųjų ir mažųjų raidžių, skaičių.
6. Gražintų sąrašą tik su unikaliais paduoto sąrašo elementais.
7. Gražintų, ar paduotas skaičius yra pirminis.
8. Išrikiuotų paduoto stringo žodžius nuo paskutinio iki pirmojo
9. Gražina, ar paduoti metai yra keliamieji, ar ne.
10. Atspausdina, kiek nuo paduotos sukakties praėjo metų, mėnesių, dienų, valandų, minučių, sekundžių.

## 2 užduotis
1. Sukurti funkciją, kuri patikrintų, ar paduotas Lietuvos piliečio asmens kodas yra validus.
2. Padaryti, kad programa sugeneruotų teisingą asmens kodą (panaudojus anksčiau sukurtą funkciją) pagal įvestą lytį, gimimo datą ir eilės numerį).

[Info apie asmens kodo sudarymą](https://lt.wikipedia.org/wiki/Asmens_kodas)
[Veikiantis validatorius/generatorius pavyzdys](http://www.runa.lt/useful/asmens_kodas)

## 3 užduotis
[codingbat.com](https://codingbat.com/python) :)

***
[Atsakymai](https://github.com/DonatasNoreika/python1lygis/tree/master/Programos/Funkcijos)