# ASTRA FRONTIER v0.2.00 – célzott kiadás előtti tesztek

## Végrehajtott ellenőrzések

| Ellenőrzés | Eredmény |
|---|---|
| Első inline JavaScript blokk `node --check` | Sikeres |
| Második inline JavaScript blokk `node --check` | Sikeres |
| Egyedi Node-alapú játékmeneti tesztharness | Sikeres |
| Régi radarobjektumok megőrzése és kiegészítése | Sikeres |
| Átvizsgált cache/segélykérés újraszaporodásának kizárása | Sikeres |
| Legyőzött főellenfél állapotának megőrzése | Sikeres |
| Időkorlátos esemény ütemezése és ID-alapú lezárása | Sikeres |
| Eseményhez kötött objektum megőrzése térugráskor | Sikeres |
| Főellenfél-tervrajz megszerzése és modul legyártása | Sikeres |
| Modul bónusza a tényleges flottaharci értékben | Sikeres |
| Kvantum hajtómű a tényleges galaktikus utazási időben | Sikeres |
| Aetheriumot tartalmazó szektorcache begyűjtése | Sikeres |
| Frakcióspecifikus ellenség és szektorszint szerinti erőnövekedés | Sikeres |
| A 13 szektor adatai és a végjáték-főellenfél | Sikeres |
| Kampányfejezetek definíciójának összehasonlítása v0.1.91-gyel | Változatlan |
| Kampányküldetések definíciójának összehasonlítása v0.1.91-gyel | Változatlan |
| Hat bolygóvédelmi egység definíciójának összehasonlítása v0.1.91-gyel | Változatlan |

A célzott Node-harness eredménye:

`PASS: legacy object migration, no discovery respawn, defeated boss persistence, timed event completion guard, boss blueprint crafting, module combat effect, Aetherium cache collection, 13 sectors, faction-specific progressive enemies, active-event space-jump retention`

## Csomagellenőrzés

- A ZIP integritásellenőrzése sikeres (`testzip()` nem talált hibás tagot).
- A ZIP-ben lévő `index.html` bájtról bájtra egyezik az önálló HTML-fájllal.
- A kiadási csomag a v0.1.91 eredeti képeit és dokumentumait megőrzi; a frissített fájlokat a csomag megfelelő helyére írja.

## Nem végrehajtott tesztek / korlátok

- A Chromium headless böngészőindítás a futtatókörnyezetben időtúllépéssel leállt, ezért a teljes vizuális és interaktív böngészőteszt nem tekinthető elvégzettnek.
- Valódi Android-készüléken végzett érintéses, felbontás- és navigációs teszt nem történt.
- Hosszú, 30–60 napos aktív játékmeneti szimuláció nem készült.
- Ezért a kiadás kód- és célzott logikai ellenőrzésekkel rendelkezik, de teljes körű, fizikai eszközös kiadás-elfogadási tesztje még nincs.
