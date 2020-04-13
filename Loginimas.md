## Kaip tikrinti kodą PRINT funkcijų pagalba:
```python
def dalyba(a, b):
    return a / b

a = 10
b = 5

padalinom = dalyba(a, b)
print(f"Dalyba: {a} / {b} = {padalinom}")

# Dalyba: 10 / 5 = 2.0
```

## Kaip tikrinti kodą loginimo pagalba:
```python
import logging

def dalyba(a, b):
    return a / b

a = 10
b = 5

padalinom = dalyba(a, b)
logging.warning(f"Dalyba: {a} / {b} = {padalinom}")

# WARNING:root:Dalyba: 10 / 5 = 2.0
```

**Bet**: taip negerai, nes informacija apie atliktus veiksmus neturi būti warning lygio

## Kokie yra loginimo pranešimų lygiai:
**DEBUG** Detailed information, typically of interest only when diagnosing problems.

**INFO** Confirmation that things are working as expected.

**WARNING** An indication that something unexpected happened, or indicative of some problem in the near future (e.g. ‘disk space low’). The software is still working as expected.

**ERROR** Due to a more serious problem, the software has not been able to perform some function.

**CRITICAL** A serious error, indicating that the program itself may be unable to continue running.