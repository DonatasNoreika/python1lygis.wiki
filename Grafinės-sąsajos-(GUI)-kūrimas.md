# Kaip sukurti grafinę vartotojo sąsają (su Tkinter)

## Minimali programa:
```python
from tkinter import *

langas = Tk()

uzrasas = Label(langas, text="Tiesiog tekstas")
uzrasas.pack()
langas.mainloop()
```
## Grafinės sąsajos objektai:
* Label – užrašas (kortelė)
* Button – mygtukas
* Entry – laukelis
* Menu – meniu
* Frame – rėmelis
* Checkbutton – varnelė
* Listbox – sąrašas
* Scrollbar – sąrašo slinkimo juosta

## Grafinių objektų formavimas rėmeliuose (su pack funkcija):
```python
from tkinter import *

langas = Tk()

virsutinis = Frame(langas)
apatinis = Frame(langas)

mygtukas1 = Button(virsutinis, text="1 mygtukas")
mygtukas2 = Button(virsutinis, text="2 mygtukas")
mygtukas3 = Button(virsutinis, text="3 mygtukas")
mygtukas4 = Button(apatinis, text="4 mygtukas")

virsutinis.pack()
apatinis.pack(side=BOTTOM)
mygtukas1.pack(side=LEFT)
mygtukas2.pack(side=LEFT)
mygtukas3.pack(side=LEFT)
mygtukas4.pack(side=BOTTOM, fill=Y)

langas.mainloop()
```

## Grafinių objektų formavimas lentelėje (su grid funkcija):
```python
from tkinter import *

langas = Tk()

uzrasas1 = Label(langas, text="Vardas")
laukas1 = Entry(langas)
uzrasas2 = Label(langas, text="Pavardė")
laukas2 = Entry(langas)
varnele = Checkbutton(langas, text="Pažymėk varnelę")

uzrasas1.grid(row=0, column=0, sticky=E)
laukas1.grid(row=0, column=1)
uzrasas2.grid(row=1, column=0, sticky=E)
laukas2.grid(row=1, column=1)
varnele.grid(row=2, columnspan=2)

langas.mainloop()
```

## Kaip įdėti funkciją paleidžiantį mygtuką:
```python
from tkinter import *
langas = Tk()

def spausdinti():
    print("Spausdina!")

mygtukas = Button(langas, text="Spausdinti",
command=spausdinti)
mygtukas.pack()
langas.mainloop()

# Spausdina!
```

## Kaip esant skirtingiems vartotojo veiksmams, paleisti skirtingas funkcijas:
```python
from tkinter import *
langas = Tk()

def spausdinti(event):
    print("Paspaustas kairys pelės mygtukas!")

def spausdinti2(event):
    print("Paspaustas dešinys pelės mygtukas!")

def spausdinti3(event):
    print("Paspaustas ENTER!")

mygtukas = Button(langas, text="Spausdinti")
mygtukas.bind("<Button-1>", spausdinti)
mygtukas.bind("<Button-3>", spausdinti2)
langas.bind("<Return>", spausdinti3)
mygtukas.pack()

langas.mainloop()

# Paspaustas kairys pelės mygtukas!
# Paspaustas dešinys pelės mygtukas!
# Paspaustas ENTER!
```