1 užduotis:
```python
import random

maziausias_skaicius = 1
didziausias_skaicius = int(input("Iki kokio skaičiaus norėsite spėti? "))
spejimu_skaicius = 0
spejamas_skaicius = random.randint(maziausias_skaicius, didziausias_skaicius)
diapazonas_nuo = maziausias_skaicius
diapazonas_iki = didziausias_skaicius
print(f"Spėkite skaičių nuo {maziausias_skaicius} iki {didziausias_skaicius}")
while True:
    spejimu_skaicius += 1
    spejimas = int(input("Įveskite skaičių "))
    if spejimas < spejamas_skaicius:
        print("Didesnis")
        diapazonas_nuo = spejimas
    elif spejimas > spejamas_skaicius:
        print("Mažesnis")
        diapazonas_iki = spejimas
    else:
        print(f"Atspėjote! Spėjamas skaičius buvo: {spejamas_skaicius} Spėjimų skaičius: {spejimu_skaicius}")
        break
    print(f"Spėjimo diapazonas: nuo {diapazonas_nuo} iki {diapazonas_iki}")

```