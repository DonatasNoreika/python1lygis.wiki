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