# Testovanie-zliav

# Kontrola akciových cien

## Popis
Jednoduchý JavaScriptový Bookmarklet na overovanie správnosti akciových cien a deklarovaných percentuálnych zliav na webových stránkach.

Nástroj vypočíta skutočnú výšku zľavy, porovná ju s deklarovanou hodnotou a upozorní na prípadné nezrovnalosti.

## Návod na spustenie
1. V prehliadači vytvor novú záložku.
2. Pomenuj ju napr. `Kontrola zľavy`.
3. Do poľa URL vlož JavaScript kód nástroja.
4. Otvor stránku s produktom.
5. Označ text obsahujúci akciovú cenu.
6. Klikni na záložku `Kontrola zľavy`.
7. Zadaj percentuálnu zľavu a následne pôvodnú cenu.

Ak pôvodnú cenu ponecháš prázdnu, nástroj ju automaticky dopočíta.

## Výsledok kontroly
- **OK:** Zľava zodpovedá deklarovanej hodnote.
- **CHYBA:** Deklarovaná zľava nesedí.
- **CHYBA:** Akciová cena nie je nižšia ako pôvodná cena.

## Technológie
- JavaScript
- Bookmarklet
- Bez potreby inštalácie a externých knižníc
