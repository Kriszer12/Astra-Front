# ASTRA FRONTIER v0.2.01 – célzott ellenőrzés

## Végrehajtott ellenőrzések

| Ellenőrzés | Eredmény |
|---|---|
| Első inline JavaScript blokk `node --check` | Sikeres |
| Második inline JavaScript blokk `node --check` | Sikeres |
| Töredékgyűjtés 0→9→10 | Sikeres |
| Ősi technológia feloldása pontosan a 10. töredéknél | Sikeres |
| További archívum nem növeli 10 fölé a töredékszámot | Sikeres |
| Feloldási értesítés csak egyszer fut le | Sikeres |
| Tényleges flottaharci támadó- és pajzsbónusz | Sikeres |
| Auralith-töredék számláló és 10/10 haladási sáv a raktárban | Sikeres |
| Régi mentés új mezőinek 0 / zárolt alapértéke | Sikeres |
| Korábbi tervrajzjutalom megmarad | Sikeres |
| Korábbi +18 Aetherium-jutalomág megmarad | Sikeres |
| Szektoradatok v0.2.00-hoz képest | Változatlan |
| Kampányküldetések v0.2.00-hoz képest | Változatlan |
| Bolygóvédelmi egységek v0.2.00-hoz képest | Változatlan |
| Statikus HTML-azonosítók | Egyediek |
| ZIP integritásellenőrzés | Sikeres |
| ZIP-beli és önálló HTML bájtszintű egyezése | Sikeres |

## Viselkedési tesztharness

A valódi, kiadásba csomagolt JavaScript-függvényeket futtató Node-harness eredménye:

`PASS: fragment progression 9/10->10/10 unlock; post-unlock cap; one-time unlock notification; fleet combat bonus 123.00 -> 128.95; legacy save migration; inventory UI; existing blueprint path.`

A teszt egy mintahajóval mérte a harci értéket: az Auralith-rezonancia nélkül 123, a technológia feloldása után 128,95 lett, így a +5%-os támadás- és pajzshozzájárulás ténylegesen érvényesül.

## Mentéskompatibilitás

- A v0.2.00 és régebbi mentések hiányzó mezői 0 töredék / zárolt Auralith-rezonancia állapotot kapnak.
- A töredékszám egész számként 0–10 közé normalizálódik.
- Ha a mentésben a technológia már feloldott, a kijelző 10/10-re igazodik.

## Kiadási csomag

- A ZIP ellenőrzése nem talált sérült fájlt.
- A ZIP-ben lévő `index.html` bájtról bájtra egyezik az önálló HTML-lel.
- A 38 korábbi csomagfájl megmaradt, és két új dokumentációs fájl került melléjük.

## Nem végrehajtott tesztek / korlátok

- Fizikai Android-eszközön végzett érintéses és felbontás-teszt nem történt.
- Teljes böngészős végigjátszást ez a célzott kód- és logikai ellenőrzés nem helyettesít.
- Hosszú, 30–60 napos aktív gazdasági szimuláció nem készült ebben a frissítésben.
