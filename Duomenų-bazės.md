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
* SQLite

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

