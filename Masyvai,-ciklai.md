# Masyvai, ciklai

Masyvas (angl. Array) – tai kintamojo tipas, leidžiantis išsaugoti daug
reikšmių

## Sąrašai (List):

```python
sarasas = []
skaiciai = [4, 5, 45, 95]
zodziai = ["Labas ", "vakaras, ", "Lietuva"]
visko_po_truputi = [5, 5.6, "Lietuva", [5, 6, 15], True]

print(zodziai)

# ['Labas ', 'vakaras, ', 'Lietuva']
```

## Kaip pasiekti atskirus sąrašo įrašus:

```python
zodziai = ["Labas ", "vakaras, ", "Lietuva"]

print(zodziai[0])
print(zodziai[2])

# Labas
# Lietuva


zodis = "Laba diena"
print(zodis[5])

# d

visko_po_truputi = [5, 5.6, "Lietuva", [5, 6, 15], True]
print(visko_po_truputi[3][1])

# 6
```

## Kaip į sąrašą pridėti duomenų:

```python
sarasas = [5, 2, 6]
sarasas.append(13)

print(sarasas)

# [5, 2, 6, 13]
```

## Kaip pakeisti ar ištrinti sąrašo įrašą:

```python
sarasas = [5, 2, 6]
sarasas[1] = 64
print(sarasas)

# [5, 64, 6]

sarasas2 = [5, 64, 6]
sarasas2.pop(1)
print(sarasas2)

# [5, 6]
```

## Kaip sužinoti sąrašo dydį:

```python
sarasas = [6, 98, 159, "zodziai", 5.55, True]
print len(sarasas)

# 6


ilgiausias_zodis = "nebeprisikiškiakopūsteliaujantiesiems"
print(len(ilgiausias_zodis))

# 37
```

```python
pats_ilgiausias_zodis = 
"Nebeprisivaizdotinklaraštininkaujantiesiems"
print (len(pats_ilgiausias_zodis))

# 43
```

## Žodynai (Dictionary):

```python
amzius = {"Rokas": 20, "Andrius": 34, "Laura":
25}
print(amzius)

# {'Rokas': 20, 'Andrius': 34, 'Laura': 25}
```

## Kaip pasiekti konkretų žodyno įrašą:

```python
amzius = {"Rokas": 20, "Andrius": 34, "Laura":
25}

print(amzius["Laura"])
# 25

print(amzius["Rokas"])
# 20
```

## Kaip pridėti į žodyno įrašą:

```python
automobilis = {"Gamintojas": "Tesla", "Modelis": "Model S P100D", "Metai": 2016}

automobilis["Galia"] = 588

print(automobilis)

# {'Gamintojas': 'Tesla', 'Modelis': 'Model S P100D', 'Metai': 2016, 'Galia': 588}
```

## Kaip pakeisti žodyno įrašą:

```python
automobilis = {"Gamintojas": "Tesla", "Modelis": "Model S P100D", "Metai": 2016}

automobilis["Metai"] = 2019

print(automobilis)

# {'Gamintojas': 'Tesla', 'Modelis': 'Model S P100D', 'Metai': 2019}
```

## Kaip ištrinti žodyno įrašą:

```python
automobilis = {"Gamintojas": "Tesla", "Modelis": "Model S P100D", "Metai": 2019}

del automobilis["Metai"]

print(automobilis)

# {'Gamintojas': 'Tesla', 'Modelis': 'Model S P100D'}
```