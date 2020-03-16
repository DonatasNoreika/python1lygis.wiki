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