# Testni scenarij 2: Iskanje receptov in filtriranje po državi

**ID:** TESTCASE-002  
**Funkcionalnost:** Stran "All Recipes" (iskanje + filter države)  
**Sistem:** Spletna aplikacija GourmetGlobe  
**Verzija:** 1.0  
**Avtor:** Andrej Delimanchev

## Namen
Preveriti pravilnost iskanja receptov po imenu in filtriranja glede na državo izvora.

## Predpogoji
- Stran "All Recipes" je dostopna.
- Obstaja več receptov iz različnih držav.

## Vhodni podatki
- Ime recepta za iskanje (npr. *Ajvar*).
- Izbrana država v filtru (npr. *Macedonia*).

## Postopek
1. Uporabnik odpre stran *All Recipes*.
2. V iskalno polje vpiše *Ajvar*.
3. Rezultati se filtrirajo in pokaže se samo recept Ajvar.
4. Nato uporabnik izbere državo *Macedonia* v spustnem seznamu.
5. Stran pokaže recepte samo iz te države.
6. Uporabnik klikne gumb *View Recipe*.

## Pričakovani rezultat
- Kombinacija iskanja + filtriranja pravilno zmanjša seznam.
- Prikazani so samo recepti, ki ustrezajo obema pogojema.

## Kriteriji uspeha
- Ni napačnih ali podvojenih rezultatov.
- Prehod na stran recepta deluje brez napak.
