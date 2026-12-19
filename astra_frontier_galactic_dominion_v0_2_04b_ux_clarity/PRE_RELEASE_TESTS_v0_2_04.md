# ASTRA FRONTIER – célzott regressziós tesztek v0.2.04

## A felhasználó által kért változtatások

- A parancskonzol változatlanul megmaradt.
- A flottaküldetések változatlanul megmaradtak.
- A kolóniarendszer aktív részei kikerültek a játékból; Nova Prime maradt az egyetlen saját bolygó.
- A kampányban korábban „Auralith adattöredék” néven szereplő történeti gyűjthető elem új neve „Adatfoszlány”. Az Auralith-töredék nevű külön gyűjthető készlet nem változott.

## Ellenőrzések

PASS: mindkét inline JavaScript-blokk sikeresen átment a `node --check` ellenőrzésen.
PASS: az HTML-ben nincs duplikált `id` attribútum.
PASS: a `FLEET_TASKS` három feladattípusa és definíciója bájtra pontosan változatlan a v0.2.03-hoz képest.
PASS: a flottaküldetések lezárási/jutalmazási `finishMission()` függvénye változatlan.
PASS: a parancskonzol és a Jelentések felületének parancs- és renderelési kódja változatlan.
PASS: a flottaképernyőn csak a már eltávolított kolonizáló hajó szűrése került ki; a küldetési feladatok és azok működése nem módosult.
PASS: nincs aktív kolónia-nézet, kolóniaalapítási művelet, kolóniafejlesztés, bolygóközi szállítási felület, kolónia-időzítő vagy kolonizáló hajó a játékban.
PASS: a kolóniára utaló mentési mezők csak az egyszeri régi mentésmigrációban szerepelnek.
PASS: az új kampányszövegek és jutalmak „Adatfoszlány” nevet használnak; az Auralith-töredék készlet külön maradt.

## Régi mentés migrációs próba

A kiadott `migrateSaveState()` függvényt egy korábbi többkolóniás mentést reprezentáló tesztadattal futtattam.

PASS: a kolóniák fém-, kristály- és deutériumkészlete Nova Prime készletébe került.
PASS: a vissza nem érkezett szállítmány rakománya átkerült Nova Prime-ra.
PASS: a szállítóflották hajói visszakerültek a saját flottába.
PASS: a korábban megépített kolonizáló hajók részleges nyersanyag-visszatérítést kaptak.
PASS: a várakozó kolonizáló hajógyártási tétel törlődött, részleges költség-visszatérítéssel.
PASS: a Nova Prime raktárkapacitása az örökölt készlethez igazodott.
PASS: a régi kampányjutalom „Auralith adattöredék I” értéke „Adatfoszlány I” néven megmaradt.
PASS: az aktív mentésben nincsenek többé kolónia-, szállítmány- vagy kolonizálóhajó-mezők.
PASS: a migráció ismételt futtatása nem ír jóvá másodszor erőforrást vagy hajót.

## Csomagellenőrzés

A ZIP integritásának és a csomagban lévő `index.html` és önálló HTML-fájl bájtszintű egyezésének ellenőrzése a csomagolás után történt.

Valós Android-eszközön végzett teszt nem történt. Teljes interaktív böngészős végigjátszást ez a tesztkör nem igazol.
