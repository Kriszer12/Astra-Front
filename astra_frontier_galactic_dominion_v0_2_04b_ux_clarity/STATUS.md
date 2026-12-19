# ASTRA FRONTIER – aktuális állapot

**Verzió:** v0.2.04b  
**Játéktípus:** egyjátékos, önálló HTML stratégiai játék  
**Központi bolygó:** Nova Prime / játékos által átnevezhető homeworld (az egyetlen játékos által birtokolt bolygó)

## v0.2.04 – SINGLE HOMEWORLD UPDATE
- A többbolygós kolóniarendszer aktív részei eltávolítva.
- Kolóniaalapítás, kolóniafejlesztés, kolonizáló hajó, bolygóközi szállítás és a hozzájuk tartozó aktív UI-/időzítőlogika nincs a játékban.
- A régi mentések egyszeri migrációja megőrzi a korábbi kolóniakészleteket és a szállítmányok rakományát Nova Prime-on; a Freighter hajók visszakerülnek a flottába, a kolonizáló hajók/függő építés részleges visszatérítést kap.
- A régi kolóniaadatok migráció után törlődnek; az ismételt migráció nem ad kettős jóváírást.
- A kampány történeti gyűjthető elemeinek neve „Adatfoszlány”; korábbi mentésben tárolt nevek migrálódnak.
- A külön Auralith-töredék erőforrás, a 10 darabos feloldás és az Auralith-rezonancia változatlan.
- A parancskonzol és a flottaküldetések változatlanok.

## Fő rendszerek
- Nova Prime bolygógazdaság, épületfejlesztés és nyersanyagtermelés
- Kutatás és technológiai bónuszok
- Hajógyár, hajók, flotta és flottaküldetések
- Galaxis, szektorutazás és objektumfelderítés
- Kampány és rögzített ellenséges célpontok
- Bolygóvédelem és Varkas kalóz-AI, százalékos integritással és javítással
- Auralith-töredékek, ősi technológia és modulok
- Adatfoszlány-alapú kampánytörténeti jutalmak
- Bolygó- és parancsnoknév személyre szabása
- Parancskonzol / Jelentések
- Helyi mentés, biztonsági másolat és JSON export/import

## Ismert korlátok / további validáció
- Valós Android-eszközön végzett teljes UX-teszt nem történt.
- Teljes interaktív böngészős kampány-végigjátszás nem történt ebben a tesztkörben.
- A projekt kliensoldali, helyi mentéses egyjátékos játék; valódi MMO backend nincs benne.
- A v0.2.04 célzott mentésmigrációs harnessben sikeresen tesztelve; a régi készletek átvitele és az idempotencia ellenőrizve.
- Mindkét inline JavaScript-blokk szintaktikai ellenőrzése sikeres; nincs duplikált HTML-azonosító.
- A flottaküldetések feladatdefiníciója és lezárási logikája, valamint a parancskonzol kódja összehasonlítással változatlannak bizonyult.

## v0.2.04a – fejlesztői parancskonzol hotfix
- A `/chris1` parancs visszaállítva: +10 000 fém, kristály, deutérium és Aetherium, a raktárkapacitás figyelembevételével.
- Az energia változatlanul nettó/óra termelési mérleg, nem raktározható nyersanyag.
- A jóváírás azonnal mentődik, az erőforrássáv és a parancsnoki napló frissül.
- A v0.2.04 eredeti, önálló HTML-felépítése változatlan.


## v0.2.04b – érthetőségi frissítés
- A kezdő flottaküldetés-mérföldkő pontosabb címet és lépésleírást kapott.
- A galaktikus események egyértelmű opcionális jelzést kaptak.
- Az Auralith-archívum eseményleírása a tényleges jutalomrendszerhez igazodik.
- Az Auralith-archívum objektumnév elkülönül a kampánybeli Adatfoszlánytól.
- Az Aetherium leírása kiegészült az átnevezések árával.
- A menü és a raktárnézet neve egységesen „Raktár”.
- A játékmeneti logika és mentési adatszerkezet nem változott.
