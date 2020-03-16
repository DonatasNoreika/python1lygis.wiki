# Darbas su failais ir katalogais (os modulis)

```python
import os
```

Kaip pažiūrėti, ką gali os modulis:

```python
print(dir(os))
```

Kaip sužinoti katalogą, kuriame esame:

```python
print(os.getcwd())

# C:\Users\Donoras\PycharmProjects\failai
```

Kaip pakeisti aktyvų katalogą, kuriame esame:

```python
os.chdir('C:\\Users\\Donoras\\Desktop')
print(os.getcwd())

# C:\Users\Donoras\Desktop
```

Kaip pažiūrėti, kokie failai ir katalogai yra kataloge:

```python
print(os.listdir())

# ['Demo katalogas', 'paveikslelis.jpg', 'tekstas.txt']
```

Kaip sukurti naują katalogą:

```python
os.mkdir("Naujas katalogas")
```
arba:
```python
os.makedirs("Naujas katalogas/Katalogas kataloge")

print(os.listdir())

# ['Demo katalogas', 'Naujas katalogas', 'paveikslelis.jpg', 'tekstas.txt']
```