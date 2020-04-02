## Kas yra duomenų bazė

* Duomenų bazė – organizuotas duomenų rinkinys (lentelėse)
* Duomenų bazė yra failas, o ne programa
* Reliacinė duomenų bazėje lentelės susijusios tarpusavyje ryšiais
* Su duomenų baze komunikuojama užklausomis (taip kuriamos lentelės, stulpeliai, jų tipai, keičiami, trinami duomenys)

## Duomenų bazių pavyzdžiai

* Oracle
* MySQL
* Microsoft SQL Server
* PostgreSQL
* Microsoft Access
* **SQLite**


**Darbui su SQLite duomenų baze (be python) naudosime programą** [DB Browser for SQLite](https://sqlitebrowser.org/)

# Svarbiausios DB (SQL) užklausos

## Kaip sukurti lentelę
```sql
CREATE TABLE darbuotojai (vardas text, pavarde text, atlyginimas integer)
```

## Kaip įdėti įrašą (eilutę) į lentelę:
```sql
INSERT INTO darbuotojai (vardas, pavarde, atlyginimas) VALUES (naujasvardas, naujapavarde, naujasatlyginimas)
```

## Kaip peržiūrėti įrašus lentelėje:
```sql
SELECT * FROM darbuotojai
```
arba
```sql
SELECT * FROM darbuotojai WHERE pavarde = ieskomapavarde
```

## Kaip pakeisti įrašą lentelėje:
```sql
UPDATE darbuotojai SET atlyginimas = naujasatlyginimas WHERE pavarde = ieskomapavarde
```

## Kaip ištrinti lentelės įrašą:
```sql
DELETE from darbuotojai WHERE vardas = ieskomasvardas AND pavarde = ieskomapavarde
```

# Kaip dirbti su SQLite per Python kodą

```python
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

c.execute("""CREATE TABLE darbuotojai (
            vardas text,
            pavarde text,
            atlyginimas integer
            )""")

conn.commit()
conn.close()
```

Jei pakartosime kodą dar kartą:
```cmd
sqlite3.OperationalError: table darbuotojai already exists
```

## Kaip nekurti lentelės, jei ji yra:

```python
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

c.execute("""CREATE TABLE IF NOT EXISTS darbuotojai (
            vardas text,
            pavarde text,
            atlyginimas integer
            )""")

conn.commit()
conn.close()
```

## Kaip išvengti commit ir close kvietimo
```python
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

with conn:
    c.execute("""CREATE TABLE IF NOT EXISTS
    asmenys (
    vardas text,
    pavarde text,
    amzius integer
    )""")
```

## Kaip dirbti su laikina duomenų baze:

```python
import sqlite3

conn = sqlite3.connect(":memory:")
c = conn.cursor()

with conn:
    c.execute("""CREATE TABLE IF NOT EXISTS
    asmenys (
    vardas text,
    pavarde text,
    amzius integer
    )""")
```

## Kaip įdėti įrašą (eilutę) į lentelę:
```sql
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

with conn:
    c.execute("INSERT INTO darbuotojai VALUES ('Domantas', 'Rutkauskas', 1500)")

    c.execute("INSERT INTO darbuotojai VALUES ('Rimas', 'Radzevičius', 1000)")
```

## Kaip ieškoti įrašų lentelėje:
```sql
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

with conn:
    c.execute("SELECT * From darbuotojai WHERE pavarde='Rutkauskas'")
    print(c.fetchall())
```

## Kaip pakeisti įrašą lentelėje:
```sql
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

with conn:
    c.execute("UPDATE darbuotojai SET atlyginimas=3000 WHERE pavarde='Radzevičius'")

    with conn:
        c.execute("SELECT * From darbuotojai")
        print(c.fetchall())
```

## Kaip ištrinti įrašą (eilutę) lentelėje:
```python
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

with conn:
    c.execute("DELETE from darbuotojai WHERE pavarde='Rutkauskas'")

with conn:
    c.execute("SELECT * From darbuotojai")
    print(c.fetchall())
```

# Užduotys

## 1 užduotis
* Sukurti programą, kuri:
* Sukurtų duomenų bazę (atmintyje)
* Sukurtų lentelę paskaitos su stulpeliais pavadinimas, destytojas ir trukme
* Sukurtų tris paskaitas: ('Vadyba', 'Domantas', 40), ('Python', 'Donatas', 80) ir ('Java', 'Tomas', 80)
* Atspausdintų tik tas paskaitas, kurių trukmė didesnė už 50
* Atnaujintų paskaitos „Python“ pavadinimą į „Python programavimas“
* Ištrintų paskaitą, kurios dėstytojas – „Tomas“
* Atspausdintų visas paskaitas (visą lentelę)