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