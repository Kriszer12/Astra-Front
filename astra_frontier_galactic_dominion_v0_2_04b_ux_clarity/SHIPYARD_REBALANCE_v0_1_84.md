# ASTRA FRONTIER – Hajógyár gazdasági egyensúly
## v0.1.84

### Új egy hajóra érvényes költségek és alap gyártási idők

| Hajó | Fém | Kristály | Deutérium | Alap gyártási idő |
|---|---:|---:|---:|---:|
| VESPER | 600 | 250 | 0 | 1 perc |
| Interceptor | 1 200 | 600 | 180 | 2 perc |
| Fighter | 2 200 | 1 100 | 300 | 3 perc |
| Gunship | 7 000 | 3 800 | 1 000 | 6 perc |
| Cruiser | 18 000 | 10 500 | 3 500 | 12 perc |
| Destroyer | 38 000 | 24 000 | 8 000 | 20 perc |
| Battleship | 90 000 | 60 000 | 22 000 | 35 perc |
| Freighter | 4 500 | 2 200 | 450 | 3 perc |

A Colony Ship továbbra sem jelenik meg a hajógyárban, összhangban az egyetlen játékosbolygóra vonatkozó szabállyal.

### Hajógyár szintbónusz
- Minden Hajógyár-szint +3% gyártásiidő-csökkentést ad az 1. szinthez képest.
- A maximális csökkentés 30%, a 11. szinttől.
- A bónusz a rendelés leadásakor rögzül az adott gyártási tételre.
- Példák: 1. szint 0%, 2. szint 3%, 5. szint 12%, 11. szint 30%.

### Gyártási sor
- Összesen legfeljebb 5 tétel lehet a sorban: 1 aktív és 4 várakozó.
- A következő tétel automatikusan indul, amikor az aktív tétel elkészült.
- A várakozó tételek gyártási ideje nem telik, amíg az előttük álló tétel készül.
- A korábbi mentésben már elindított gyártási rendelések a régi hátralévő idejükkel folytatódnak; az új rendelésekre vonatkoznak az új költségek és idők.

### Aetherium
- Az aktív hajógyártási tétel gyorsítható.
- Átváltás: 1 Aetherium = 1 perc.
- Aetherium gyorsítás csak a sor első, aktív tételére hat.

### Változatlan elemek
- Hajók harci értéke, pajzsa, szerkezete, sebessége és raktere.
- Kutatási feloldási követelmények.
- Meglévő hajóállomány és mentésstruktúra.
- A hajók automatikus hozzáadása a készlethez a gyártás befejezésekor.

### Tesztelés
- JavaScript-szintaxis ellenőrzés: sikeres.
- 5 célzott hajógyári logikai teszt: sikeres.
- 8 hajógyár-kártya és aktív/várakozó gyártási sor megjelenítésének tesztje: sikeres.
- Öt tételes gyártási sor és a hatodik rendelés elutasítása: sikeres.
- Sor automatikus továbblépése: sikeres.
- Aetherium hajógyártás-gyorsítás: sikeres.
- ZIP integritás: ellenőrizve.
- Valódi Android-eszközön végzett kézi teszt: még szükséges.
