# Testni scenarij 3: Podrobnosti recepta in prilagoditev števila oseb

**ID:** TESTCASE-003  
**Funkcionalnost:** Podrobni prikaz recepta + preračun hranilnih vrednosti  
**Sistem:** Spletna aplikacija GourmetGlobe  
**Verzija:** 1.0  
**Avtor:** Andrej Delimanchev

## Namen
Preveriti, ali se podatki recepta pravilno prikažejo in ali sistem pravilno preračuna hranilne vrednosti ob spremembi števila oseb.

## Predpogoji
- Recept je uspešno izbran s seznama.
- Recept vsebuje hranilne vrednosti in število oseb.

## Vhodni podatki
- Začetno število oseb (npr. 5).
- Novo vneseno število oseb (npr. 3).

## Postopek
1. Uporabnik odpre recept (npr. Ajvar).
2. Pregleda sliko, opis, sestavine, hranilne vrednosti.
3. Klikne gumb **Adjust Number of Persons**.
4. V modalno okno vnese *3* in potrdi.
5. Prikazane hranilne vrednosti se zmanjšajo sorazmerno (npr. 100g → 60g).

## Pričakovani rezultat
- Modalno okno deluje brez vizualnih napak.
- Hranilne vrednosti se preračunajo matematično pravilno.
- Klik **Cancel** zapre modal brez sprememb.

## Kriteriji uspeha
- Prikazane vrednosti so konsistentne in ustrezajo izračunu.
- Stran se ne osveži ali izgubi podatkov.
