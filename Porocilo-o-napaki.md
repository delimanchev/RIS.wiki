# Poročilo o napaki (BUG REPORT)

**ID:** BUG-001  
**Naslov:** Recepti se ne prikažejo po kliku na državo, če se stran osveži  
**Sistem:** GourmetGlobe  
**Verzija:** 1.0  
**Datum prijave:** 13. 11. 2025  
**Prijavil:** Delimanchev Andrej

---

## Opis napake
Po ponovnem osveževanju strani (F5) izgine seznam receptov, čeprav je država na 3D globusu še vedno označena kot izbrana. Aplikacija ne ponovi API klica in prikaže prazen prostor brez sporočila o napaki.

---

## Koraki za ponovitev
1. Zaženi aplikacijo GourmetGlobe.  
2. Klikni na državo (npr. *Italija*) na 3D globusu.  
3. Počakaj, da se prikaže seznam receptov.  
4. Osveži stran (tipka **F5** ali gumb **Reload** v brskalniku).  

---

## Dejanski rezultat
- Seznam receptov izgine.  
- Označena država na globusu ostane, vendar podatki niso ponovno naloženi.  
- Na strani ni prikazano nobeno obvestilo ali gumb za ponovno nalaganje.  

---

## Pričakovani rezultat
- Ob ponovnem nalaganju strani se mora aplikacija samodejno spomniti izbrane države.  
- Sistem mora ponovno izvesti poizvedbo in prikazati recepte ali ustrezno sporočilo.  

---

## Resnost
🟠 **Srednja**  
Napaka ne povzroči zrušitve sistema, vendar neposredno vpliva na uporabniško izkušnjo in preglednost podatkov.

---

## Predlagana rešitev
- Dodati logiko za shranjevanje izbrane države v **localStorage** ali **sessionStorage**.  
- Ob nalaganju strani preveriti shranjeno vrednost in ponoviti API klic za recepte.  
- Prikazati informativno sporočilo: *“Podatki se ponovno nalagajo, prosimo počakajte...”*  

---

## Dodatne informacije
- Brskalnik: Google Chrome 130.0  
- Operacijski sistem: Windows 11  
- API odziv: `GET /recipes?country=Italy → 200 OK`  
- Konzola: Brez JavaScript napak

