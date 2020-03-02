# Funkcijos

```python
def sveikas_pasauli():
    print("Sveikas, pasauli!")

sveikas_pasauli()
sveikas_pasauli()
sveikas_pasauli()

# Sveikas, pasauli!
# Sveikas, pasauli!
# Sveikas, pasauli!
```

## Funkcijos su argumentais:

```python
def kvadratas(skaicius):
    kvadratu = skaicius ** 2
    print(kvadratu)

kvadratas(2)

# 4
```

## Funkcijos su gražinama reikšme (return):

```python
def kvadratas(skaicius):
    kvadratu = skaicius ** 2
    return kvadratu

kvadratas(2)

print(kvadratas(3))

# 9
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
def skaiciu_suma(skaicius1, skaicius2, skaicius3 = 1):
    suma = skaicius1 + skaicius2
    daugyba = suma * skaicius3
    return daugyba

print(skaiciu_suma(2, 5, 4))
# 28

print(skaiciu_suma(2, 5))
# 7
```

## Funkcijos su neribotais argumentais:

```python
def daug_kvadratu(*args):
    for skaicius in args:
        print(skaicius*2)

daug_kvadratu(4, 5, 7, 8, 9, 10)

# 8
# 10
# 14
# 16
# 18
# 20
```

```python
def spausdinti_reiksmes(**kwargs):
    for raktas, reiksme in kwargs.items():
        print(raktas, reiksme)


spausdinti_reiksmes(vardas="Tomas", pavarde="Rutkauskas", lytis="Vyras", amzius=29,
                    daiktai=["Telefonas", "Ausinės", "Krepšys"])

# vardas Tomas
# pavarde Rutkauskas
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

## Globalūs ir lokalūs argumentai

```python
globalus = 10

def funkcija():
    lokalus = 12
    suma = globalus + lokalus
    print(suma)

kita_suma = globalus + lokalus
print(kita_suma)

# NameError: name 'lokalus' is not defined
```

```python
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

```python
kvadratu = lambda a : a ** 2
print(kvadratu(5))

# 25

suma = lambda a, b : a + b
print(suma(2, 3))

# 5
```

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

Sukurkite ir išsibandykite funkcijas, kurios:
1. Gražinti trijų paduotų skaičių sumą.
2. Gražintų paduoto skaičių sąrašo sumą.
3. Gražintų paduotą stringą atbulai.
4. Gražintų, kiek paduotame stringe yra didžiųjų ir mažųjų raidžių, skaičių.
5. Gražintų sąrašą tik su unikaliais paduoto sąrašo elementais.
6. Gražintų, ar įvestas skaičius yra pirminis.


## 1 užduotis

Sukurti ir paleisti funkcijas, kurios:
* Sudėtų ir atspausdintų visus paduotus skaičius
* Atspausdintų didžiausią iš kelių paduotų skaičių
* Išrikiuotų paduoto stringo žodžius nuo paskutinio iki pirmojo
* Patikrintų ir atspausdintų, ar paduotas skaičius yra paduotame sąraše
* Atspausdintų, kiek paduotame stringe yra žodžių, skaičių, didžiųjų ir mažųjų raidžių
* Atspausdintų visus paduoto rėžio (nuo... iki) lyginius skaičius

## 2 užduotis

Parašyti programą, kuri:
* Leistų vartotojui įvesti sumą, išleistą restorane
* Turėtų funkciją, kuri prie sumos pridėtų mokesčius (21 proc. PVM)
* Turėtų funkciją, kuri prie sumos su PVM pridėtų arbatpinigius (15 proc.)

Programa turėtų pridėti prie įvestos sumos mokesčius, arbatpinigius (panaudojant funkcijas) ir atspausdinti bendrą sumą

## 3 užduotis

Pagal 3 paskaitos 5 užduotį parašyti programą, kuri:
* Leistų vartotojui įvesti metų rėžį (nuo...iki)
* Turėtų funkciją, kuri įvestu metus priimtų kaip argumentus
* Funkcija atspausdintų visus keliamuosius metus pagal duotus argumentus