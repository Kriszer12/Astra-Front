# ASTRA FRONTIER – második audit utáni javítások

**Kiadás:** v0.1.89  
**Alap:** v0.1.88  
**Hatókör:** a második teljes auditban fennmaradt problémák korrigálása.  
**Adatbiztonság:** a javítás közvetlenül az eredeti, ép v0.1.88 csomagból készült; a helyi `loadState()` betöltőfüggvény és a régi mentésmigráció megmaradt.

## Javítások

### 1. Ismételhető flottabevetések jutalmai

A három általános flottabevetés fix, hajószámtól, raktérkapacitástól és harci erőtől független jutalmat ad:

| Bevetés | Fém | Kristály | Deutérium |
|---|---:|---:|---:|
| Felderítő | 5 | 2 | 1 |
| Bányászati | 10 | 4 | 2 |
| Harci járőr | 8 | 3 | 2 |

A közös indítási várakozás 20 perc (1200 másodperc). Legfeljebb három bevetés lehet aktív, és azonos típusból egyszerre csak egy lehet úton. A jutalom nem skálázódik nagyobb hajórajjal.

A bányászati flottabevetés tényleges ideje a freighter sebességéhez és az Engines kutatáshoz igazodik. Kezdő, 0. szintű hajtómű mellett a Freighter átlagsebességével körülbelül 22,9 perc; az elméleti óránkénti hozam így nagyságrendileg 26 fém, 10,5 kristály és 5,2 deutérium, a kezdő bányák kb. 91 / 37 / 11 óránkénti termelésével szemben. A flottabevetések kiegészítő bevételt adnak, a bányászat marad az elsődleges termelési út.

Az importált, már folyamatban lévő ismételhető bevetések jutalma és kockázata a játékban meghatározott értékekre áll vissza, ezért mentésfájl szerkesztésével nem növelhető a jutalom és nem tüntethető el a kockázat.

### 2. A normál bányászati expedíció 4%-os kockázata

A `MISSIONS` listában meghatározott kockázat immár minden normál küldetés lezárásakor érvényesül, nem csak a rajtaütésnél. A Bányászati expedíció 4%-os kudarcvalószínűsége működik:

- kudarc esetén a rakomány nem kerül jóváírásra;
- a bevetett hajók közül egy elveszhet;
- a túlélő hajók nagyobb sérülést szenvednek;
- siker esetén kisebb kopás mellett térnek vissza.

A Felderítő repülés 0%-os kockázata változatlanul biztonságos.

### 3. Kampányhaladás mentésvalidációja

A validátor már ellenőrzi a kampány objektíváinak belső szerkezetét is:

- csak a tényleges kampányküldetés-azonosítók fogadhatók el;
- csak az adott küldetésben létező objektívák szerepelhetnek;
- az előrehaladás nemnegatív egész szám és nem haladhatja meg az objektív célértékét;
- a teljesített küldetések csak folytonos, kihagyás nélküli sorrendben fogadhatók el;
- a feloldási index és az aktív küldetés illeszkedik a teljesített küldetésekhez;
- a párbeszéd fejezete és sorszáma az adott küldetés tényleges szövegéhez igazodik.

A migráció a régi progressziót normalizálja: ismeretlen objektívák, küldetések és adattöredékek nem maradnak meg.

### 4. Mentések gazdasági és mennyiségi korlátai

A mentésvalidáció és a migráció most a Nova Prime raktárkapacitását követi:

- fém: `10 000 + 10 000 × Fémraktár szint`;
- kristály: `8 000 + 8 000 × Kristályraktár szint`;
- deutérium: `6 000 + 6 000 × Deutériumtartály szint`;
- energia: legfeljebb 1 000 000;
- Aetherium: legfeljebb 100 000.

Az épület- és kutatási szintek, valamint a hajóállományok külön felső korlátot kaptak. A migráció a régi kolóniák készleteit és szállítmányait Nova Prime-ra vezeti át, majd az érvényes tárolókapacitásra korlátozza az eredményt.

Az Aetherium passzív termelése is 100 000 egységnél megáll, ezért a normál időléptetés nem hozhat létre a validátor által elutasított állapotot.

### 5. Betöltés és import biztonsága

A helyi mentés betöltése és a fájlból történő import is a következő sorrendet alkalmazza:

1. JSON beolvasása;
2. régi verziók migrációja és normalizálása;
3. szigorú sémaellenőrzés;
4. az ellenőrzött állapot elfogadása.

A korábbi `loadState()` függvény megmaradt. Ha az elsődleges helyi mentés hibás, a játék megpróbálja a biztonsági másolatot betölteni. A hibás import nem cseréli le az aktuális játékállapotot.

### 6. Fekete lyuk – veszteség és történeti adat

A végzetes fekete lyukvizsgálat továbbra is elveszítheti a felderítőhajót, de a vészjeladó adatcsomagja begyűjthető marad. Így a Ceres Belt történeti adatmintájának célkitűzése nem válik teljesíthetetlenné két végzetes vizsgálat után sem.

A bevetés lezáró jelentése veszteség esetén `DANGER`, nem `SUCCESS`; a jelentés külön jelzi, hogy a hajó odaveszett, de az adatcsomag menthető.

### 7. Kockázati előnézet és tényleges kockázat összehangolása

A flottakomponens által kijelzett minimum kockázat 2%, ugyanaz, mint az indítási függvény által használt alsó korlát. A felület így nem ígér a ténylegesnél kisebb kockázatot.

## Ellenőrzések

| Ellenőrzés | Eredmény |
|---|---:|
| Mentés-, migrációs és gazdasági tesztek | 27/27 sikeres |
| Korábbi flottás regressziós tesztek | 13/13 sikeres |
| Inline JavaScript szintaxis | mindkét blokk sikeres |
| `loadState()` definíció | pontosan 1 megmaradt |
| ZIP-integritás | külön ellenőrizve a csomagolás után |
| Csomagolt és önálló HTML egyezése | külön ellenőrizve a csomagolás után |

A két logikai tesztkör részben átfed, ezért az eredmény 27 + 13 sikeres tesztfutás, nem 40 független tesztállítás.

## Ismert tesztelési korlát

A headless Chromium indítása a futtatókörnyezetben 25 másodperc alatt nem fejeződött be, DOM-kimenetet nem adott. Valós Android-eszközön végzett teljes UX-teszt nem történt. Többhetes automatikus gazdasági szimuláció és a teljes kampány minden ágának végigjátszása továbbra is külön validációt igényel.

A játék helyi, kliensoldali mentéses egyjátékos HTML-játék marad; a mentésvalidáció a véletlen és szerkesztett helyi állapotok ellen véd, de nem jelent szerveroldali csalásvédelmet.
