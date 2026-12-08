# auto_upgrade

Een `setup.py`-sjabloon (2019) dat bij elke build het versienummer van een Python-package ophoogt. Bij het draaien van `setup.py` vraagt het of het een `major`-, `minor`- of `patch`-upgrade is, leest het de huidige versie uit `version.cfg` (of maakt dat bestand aan met `0.0.0`) en schrijft het de nieuwe versie terug.

## Gebruik

1. Kopieer `setup.py` naar je project en vervang `<package_name>` door de naam van je package.
2. Bouw zoals gewoonlijk, bijvoorbeeld:

```bash
python setup.py sdist
```

## Beperking

De versie wordt geparsed door de punten te verwijderen en de eerste drie cijfers te lezen, dus het werkt alleen zolang major, minor en patch elk één cijfer zijn (een versie als `1.10.0` gaat mis).
