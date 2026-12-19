# ASTRA FRONTIER v0.2.02 – tesztjelentés

## Változás
A Nova Prime bolygó átnevezhető a Bolygói parancsnokság képernyőjén. Az első tényleges átnevezés ingyenes, minden további 10 Aetherium. A név a mentésben tárolódik; a fő nézetben, bolygóvédelemben, kalózriasztásban, kampányszövegekben, épület- és egyéb leírásokban a megjelenített bolygónév automatikusan frissül.

## Elvégzett ellenőrzések
- JavaScript szintaktikai ellenőrzés: mindkét inline script blokk sikeres.
- Első átnevezés: ingyenes, számláló 0-ról 1-re nő.
- Második átnevezés: pontosan 10 Aetherium levonás.
- Változatlan név megadása: nincs költség, nincs számlálónövekedés.
- 10 Aetheriumnál kevesebb egyenleg: átnevezés blokkolva, állapot változatlan.
- Érvénytelen HTML/egyetlen karakteres név: elutasítva.
- Ékezetes magyar név: elfogadva.
- v0.2.01-es mentés migrációja: Nova Prime név és ingyenes első átnevezés.
- Már átnevezett mentés migrációja: név és fizetési számláló megmarad.
- Bolygónév-szinkron: minden frissen kirajzolt nézet szövegcsomópontjain és alt/title/aria-label feliratain átvezetve.
- ZIP-integritás és a csomagolt index.html egyezése: sikeres.

## Korlát
A tesztek kód- és logikai szintűek. Valódi Android-készüléken, valamint teljes böngészős vizuális teszt még nem történt.
