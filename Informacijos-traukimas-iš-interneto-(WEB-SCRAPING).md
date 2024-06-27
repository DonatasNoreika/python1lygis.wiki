## Kaip nuskaityti norimą svetainės bloką (pirmą):
```python
from bs4 import BeautifulSoup
import requests

r = requests.get("https://www.delfi.lt/")
soup = BeautifulSoup(r.text, 'html.parser')
block = soup.find("article")
print(block.prettify())
```

## Kaip išrinkti norimą informaciją iš bloko:
```python
from bs4 import BeautifulSoup
import requests

r = requests.get("https://www.delfi.lt/")
soup = BeautifulSoup(r.text, 'html.parser')
block = soup.find("article")
category = block.find(class_='C-headline-labels__label').get_text().strip()
title = block.find(class_='C-headline-title').a.get_text().strip()
link = block.find(class_='C-headline-title').a['href']

print(category)
print(title)
print(link)
```

## Kaip gauti visų blokų informaciją:
```python
from bs4 import BeautifulSoup
import requests

r = requests.get("https://www.delfi.lt/")
soup = BeautifulSoup(r.text, 'html.parser')
blocks = soup.find_all("article")
for block in blocks:
    try:
        try:
            category = block.find(class_='C-headline-labels__label').get_text().strip()
        except:
            category = ""
        title = block.find(class_='C-headline-title').a.get_text().strip()
        link = block.find(class_='C-headline-title').a['href']

        if link.startswith("/"):
            link = "https://www.delfi.lt" + link

        print(category)
        print(title)
        print(link)
    except:
        pass

```

## Kaip įrašyti gautą informaciją į csv failą:
```python
from bs4 import BeautifulSoup
import requests
import csv

r = requests.get("https://www.delfi.lt/")

with open("delfi_naujienos.csv", 'w', encoding="UTF-8", newline="") as file:
    csv_writer = csv.writer(file)
    csv_writer.writerow(["Category", "Title", "Link"])

    soup = BeautifulSoup(r.text, 'html.parser')
    blocks = soup.find_all("article")
    for block in blocks:
        try:
            try:
                category = block.find(class_='C-headline-labels__label').get_text().strip()
            except:
                category = ""

            title = block.find(class_='C-headline-title').a.get_text().strip()
            link = block.find(class_='C-headline-title').a['href']

            if link.startswith("/"):
                link = "https://www.delfi.lt" + link

            csv_writer.writerow([category, title, link])
        except:
            pass
```

# Pavyzdys Nr. 2
## Norimo gamintojo parduodamų telefonų išrinkimas iš svetainės
```python
import csv

from bs4 import BeautifulSoup
import requests

source = requests.get('https://shop.telia.lt/telefonai/?filter=brand:samsung').text
soup = BeautifulSoup(source, 'html.parser')

blokai = soup.find_all('div', class_ = 'card card__product card--anim js-product-compare-product')

with open("Telia Samsung telefonai.csv", "w", encoding="UTF-8", newline='') as failas:
    csv_writer = csv.writer(failas)
    csv_writer.writerow(['Modelis', 'Mėnesio kaina', 'Kaina'])

    for blokas in blokai:
        try:
            pavadinimas = blokas.find('a', class_ = 'card__title js-product-name-truncate').text.strip()
            men_kaina = blokas.find('div', class_ = 'pull-left').span.text.strip()
            kaina = blokas.find('span', class_ = 'price--marker').next_element.next_element.next_element.next_element.span.text.strip()
            csv_writer.writerow([pavadinimas, men_kaina, kaina])
        except:
            pass
```

# Užduotys
1. Išbandyti šiose skaidrėse aprašytus žingsnius.
2. Nuskaityti aktualius duomenis už norimos svetainės.