# Testni scenarij 1: Prikaz receptov glede na izbrano državo (3D globus)

**ID:** TESTCASE-001  
**Funkcionalnost:** Interaktivni 3D globus  
**Sistem:** Spletna aplikacija Gourmet Globe  
**Verzija:** 1.0  
**Avtor:** Andrej Delimanchev  

## Namen
Preveriti, ali klik na državo na 3D globusu pravilno prikaže recepte, ki so povezani s to državo.

## Predpogoji
- Aplikacija je zagnana.
- 3D globus se uspešno naloži in je interaktiven.
- Uporabnik ima dostop do interneta.

## Vhodni podatki
- Država na katero uporabnik klikne (npr. *Macedonia*).
- Recepti povezani s to državo v bazi (npr. *Ajvar*).

## Postopek
1. Uporabnik na začetni strani vidi interaktivni 3D globus.
2. Zasuče globus in klikne na označeno državo.
3. Stran prikaže naslov: “Recipes from [Selected Country]”.
4. Izpiše se seznam receptov, če obstajajo.

## Pričakovani rezultat
- Prikazani so samo recepti iz izbrane države.
- Če ni receptov → izpiše se: _"Za izbrano državo ni receptov."_

## Kriteriji uspeha
- API uspešno vrne podatke (status 200 OK).
- UI se posodobi brez napak ali ponovnega nalaganja strani.
