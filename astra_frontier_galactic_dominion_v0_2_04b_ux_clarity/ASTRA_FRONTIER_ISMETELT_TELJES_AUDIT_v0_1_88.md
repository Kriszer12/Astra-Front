# ASTRA FRONTIER – ismételt teljes audit

**Vizsgált kiadás:** v0.1.88  
**Audit típusa:** read-only regressziós és statikus kódaudit  
**Módosítás történt:** nem

## Vezetői összefoglaló

A v0.1.88 kiadásban a korábbi audit legfontosabb, reprodukálható hibáira a célzott regressziós tesztek sikeresek. A flották lefoglalása és visszaadása, az expedíciók életciklusa, a történeti ellenséges flották megőrzése, a harci veszteségszámítás, a védelem tényleges hatása, a hajtóműkutatás és a régi kolóniás mentések Nova Prime-ra migrálása ellenőrzött teszteken átment.

**A második auditban nem találtam új, bizonyított kritikus hibát.** Találtam azonban néhány megmaradt, főleg közepes prioritású kockázatot: a három ismételhető flottabevetés együttes gazdasági hozama még mindig túl magas lehet a kezdő bányákhoz képest; a régi normál bányászati küldetés beállított 4%-os kockázata nincs alkalmazva; a mentésvalidátor néhány mélyen beágyazott kampányértéket és túl nagy, de véges számot is elfogad; továbbá a fekete lyuknál elveszett felderítő jelentése sikeres visszatérésként címkéződik.

A teljes böngészős, vizuális futtatást és a valós Android-eszköztesztet ez az audit sem tudta igazolni. Emiatt a jelentés a statikus és célzott tesztekkel ténylegesen ellenőrzött részekre korlátozza az állításait.

## 1. Ellenőrzési eredmények

### Regressziós tesztek

A v0.1.88 kódjára ismételten lefuttatott tesztcsomagok:

- 13 célzott teszt – mind sikeres.
- 11 kiegészítő teszt – mind sikeres.
- Összesen: **24/24 sikeres regressziós teszt**.
- További 7 integrált állapotátmenet-szimuláció sikeres: teljes oda-vissza utazás, fekete lyuk sikeres vizsgálata és visszatérés, végzetes fekete lyuk-esemény hajóvesztesége, támadás célba érkezése, harcfelbontása és a túlélő hajó visszaérkezése.

A sikeres tesztek többek között ellenőrizték:

1. A flottapontszám figyelembe veszi a támadást, pajzsot és hajótestet.
2. A lefoglalt hajók nem maradnak a szabad flottában, a visszatérő hajók visszakerülnek, az elveszett hajók nem.
3. Az új hajók integritása helyesen számolódik a már meglévő sérült állomány mellett.
4. A megismételhető küldetések jutalma nem nő a kiküldött hajók vagy raktér számával.
5. A küldetésindítási várakozás és azonos típusú párhuzamos küldetés tiltása működik.
6. A győztes, kis flottás harc kerekítése nem semmisíti meg tévesen az egész hajót; a túlerő elleni minimális veszteségteszt is átment.
7. A térugrás nem törli a kampányhoz kötött, fix ellenséges flottákat, a procedurális ellenségeket viszont cseréli.
8. A bolygóvédelmi egységek különböző, korlátozott hatásokat adnak, és a kalózharc számítása felhasználja ezeket.
9. A Hajtóműtechnológia csökkenti a tényleges utazási időt, a minimumidő-korlát megmarad.
10. A régi kolónia-, szállítmány- és expedícióadatok migrációja a Nova Prime-központú rendszerbe sikeres.
11. Hibás küldetés-manifeszt, utazási adat, támadóflotta, védelmi gyártási sor és szektorobjektum-lista elutasításra kerül.
12. Az importált ismételhető küldetésjutalom és kockázat a játékban definiált értékre áll vissza.
13. Az új játék alapmentése átmegy az aktuális mentésvalidáláson.

### Csomag- és forrásellenőrzés

- A ZIP 30 fájlt tartalmaz.
- A ZIP archívum integritásellenőrzése sikeres.
- A ZIP-ben lévő `index.html` bájtról bájtra megegyezik az önálló HTML-fájllal.
- Két inline JavaScript-blokk van; mindkettő átment a Node.js szintaktikai ellenőrzésén.
- A statikus HTML-részben 52 azonosító található, duplikáció nélkül.
- Nincs külső JavaScript-függőség és nincs iframe.
- A viewport meta engedi a nagyítást maximum 5×-ig, `user-scalable=yes` beállítással.
- A játék helyi mentést és biztonsági másolatot használ; hálózati szerverfüggőség a statikusan vizsgált HTML-ben nem látható.

## 2. A korábbi audit hibáinak státusza

| Korábbi probléma | Újraellenőrzés eredménye |
|---|---|
| Flottaküldetés jutalma a hajók számával/erejével skálázódott | Javítva; a jutalom típusonként rögzített, tesztelve |
| Ugyanaz a hajó több műveletben szerepelhetett | Javítva; a kiválasztott hajók lefoglalása és visszaadása tesztelve |
| Térugrás eltüntethette a kampánycélt | Javítva; a fix történeti flották megmaradnak |
| Harci veszteség kerekítése túl sok hajót törölhetett | Korábbi szélső eset tesztelve és átment |
| Hajótest nem számított a harci erőbe | Javítva; a hajótest a pontszám része |
| Védelmi egységek hatása nem épült be a kalózharcba | Javítva; a módosítók a tényleges felbontásban is szerepelnek |
| Hajtóműkutatás nem hatott minden utazási időre | Az ellenőrzött utazási képletek tesztje átment |
| Kolóniarendszer ellentmondott az egybolygós tervnek | Játékos számára nem aktív; régi adatok migrálódnak és kiürülnek |
| Mentésben tetszőleges küldetésjutalom/kockázat hozható be | Ismételhető küldetéseknél a jutalom és kockázat normalizálása tesztelve |

## 3. Megmaradt megállapítások és kockázatok

### 3.1 Közepes prioritás – ismételhető flottabevetések gazdasági hozama

A jutalmak már nem skálázódnak a flottamérettel, tehát a korábbi jutalom-exploit megszűnt. A fix jutalom és a rövid bevetési idő miatt azonban a három küldetéstípus folyamatos kézi újraindítása még mindig túl jó alternatívája lehet a bányászatnak.

A kezdő épületszintek és 0. szintű kutatások mellett a bányák termelése körülbelül:

- Fém: 91 / óra
- Kristály: 37 / óra
- Deutérium: 11 / óra

A jelenlegi küldetésidő, jutalom és képlet alapján becsült, kockázattal súlyozott **bruttó** bevetési hozam – ha a küldetés újraindítható és a hajóállomány a műveletekhez rendelkezésre áll:

| Bevetés és példa-flotta | Becsült idő | Kockázat | Várható bruttó / óra (fém / kristály / deut.) |
|---|---:|---:|---:|
| Felderítés – 1 VESPER | 10 perc | kb. 2,8% | 105 / 46,7 / 11,7 |
| Bányászat – 1 Freighter | kb. 22,9 perc | 7,5% | 92,3 / 38,9 / 14,6 |
| Járőr – 2 Interceptor + 1 VESPER | kb. 9,1 perc | kb. 11,95% | 185,2 / 92,6 / 28,9 |

A három típus együttes elméleti bruttó hozama körülbelül **382 fém, 178 kristály és 55 deutérium óránként**, szemben a kezdő bányák 91 / 37 / 11-es termelésével. Ez csak modellezett bruttó összehasonlítás: nem vonja le a hajóveszteség, javítás, sérültség és a játékos tényleges kezelési idejének költségét. Ennek ellenére a küldetések jelenlegi összesített hozama valószínűleg túl magas a korai játékhoz.

**Javaslat:** ne a jutalmat skálázd hajószámmal. Ehelyett a bevetési idők, globális indítási várakozás, kockázat és fix jutalom együttese alapján célozzunk olyan korai játékbeli hozamot, amely a bányákat kiegészíti, de nem helyettesíti.

### 3.2 Közepes prioritás – a normál bányászati küldetés 4%-os kockázata nem fut le

A `MISSIONS` definícióban a normál `mining` küldetés `risk:.04` értéket kapott. A `finishMission()` viszont a kockázatot csak a `raid` azonosítójú normál küldetésnél ellenőrzi. A `mining` mindig sikerrel zárul és mindig megkapja a teljes jutalmat. Ez eltérés a konfiguráció és a tényleges működés között.

**Javaslat:** vagy legyen tényleges 4%-os kudarc/kockázati ág, vagy a konfiguráció és a megjelenített kockázat legyen 0%. A kockázat ne legyen csak díszadat.

### 3.3 Közepes prioritás – a mentésvalidálás nem ellenőrzi a kampányhaladás belső értékeit

A `isValidEmpireSave()` a `campaign.progress` mezőről csak azt ellenőrzi, hogy objektum-e. A benne lévő küldetés- és célkitűzésértékeket nem ellenőrzi típus, tartomány vagy ismert küldetés/célkitűzés alapján. Így például szöveges érték is átmehet a mentésvalidáláson.

A kampányfeldolgozó kód számmá alakítja az ilyen értékeket, ezért hibás stringből `NaN` keletkezhet. A mostani célzott audit a validátor gyenge ellenőrzését reprodukálta, de az éles UI-ból induló teljes kampányelakadás végigjátszását nem tekintem bizonyítottnak.

**Javaslat:** a betöltéskor kizárólag létező kampányazonosítót és létező objektívát fogadjunk el; a haladást egész számként, 0 és az objektív célértéke között normalizáljuk.

### 3.4 Közepes prioritás – túl nagy, de véges számértékeket is elfogad a mentésvalidátor

A `num()` ellenőrzés kizárja a NaN-t és az Infinity-t, de nincs ésszerű felső korlát a nyersanyagokra, épületszintekre, kutatási szintekre, hajószámokra és összesítésekre. Ez egy helyi, játékos által kezelhető mentésben nem jelent külső szerveres támadási felületet, de hibás vagy kézzel módosított JSON-ból szélsőséges értékek kerülhetnek a képletekbe.

**Javaslat:** mezőnként életszerű maximumokat, egészszám-kényszert és ismert kulcsokat kell ellenőrizni; betöltéskor az értékeket normalizálni kell.

### 3.5 Alacsony prioritás – a fekete lyuknál elveszett hajó jelentése „SUCCESS” címkét kap

Az objektum-expedíció lezárásakor a jelentés minden esetben `SUCCESS` típussal kerül a naplóba, akkor is, ha a `mission.shipLost` értéke igaz, és a szöveg kimondja, hogy a felderítőhajó odaveszett. Ez nem változtatja meg az erőforrásokat vagy a hajóveszteséget, de félrevezető a jelentéslistában.

**Javaslat:** a végső naplóbejegyzés típusa legyen `DANGER` vagy `FAILURE`, ha a felderítőhajó elveszett.

### 3.6 Alacsony/közepes prioritás – fekete lyuk küldetés ritka újrapróbálkozási helyzete

A Ceres Belt kezdeti objektumai között két fekete lyuk található; mindegyik vizsgálata 10%-os végzetes kockázatot tartalmaz. Ha mindkét vizsgálat végzetes, nem keletkezik begyűjthető adat. A szektorban a térugrás egyórás várakozás után új objektumkészletet generál, ezért ez nem bizonyítottan végleges kampányzár, de a fő küldetés előrehaladását késleltetheti.

**Javaslat:** biztosítsunk kampánycélhoz tartozó alternatív adatforrást, vagy úgy alakítsuk a fekete lyuk eseményt, hogy a játékos egy végzetes próbálkozás után is szerezzen küldetéshez szükséges adatot, például roncsból vagy mentett telemetriából.

## 4. Kód- és architektúra-ellenőrzés

- A JavaScript szintaktikailag rendben van.
- A globális függvénydeklarációk és a statikus DOM-azonosítók között nem találtam duplikációt a jelen auditban ellenőrzött formában.
- A `frame()` nevű függvény deklarálva van, de a fő frissítési ciklus a másodpercenkénti timeren keresztül fut; ez karbantartási maradványnak tűnik, nem bizonyított működési hibának.
- A régi kolónia- és szállítási helper-függvények egy része a kódban maradt, de a játékos számára a kolóniarendszer nem aktív, az alapítás blokkolt, a régi mentésadatok migrálódnak. Ez inkább technikai adósság.
- A kalóz AI rejtett lap / háttér esetén szünetel, miközben a termelési és expedíciós idő a meglévő időléptetési szabály szerint halad. Ez a korábbi tervezett működéssel összhangban van.
- A harcrendszer továbbra is absztrakt erőpont- és veszteségi modell. A hajótest hozzáadódik a flottapontszámhoz, de nem teljes, hajónkénti HP-alapú csata-szimuláció. Ez tervezési egyszerűsítés, nem jelen auditban reprodukált hiba.

## 5. Tesztelési korlátok

A headless Chromium futtatási kísérlet a környezetben időtúllépéssel és belső böngészőfolyamat-hibával megszakadt; nem készült megbízható DOM-dump. Ezért a következőket nem tekintem igazoltnak:

- teljes dinamikus böngészős UI-indulás és az összes nézet kattintásos végigtesztelése;
- tényleges Android-telefonon végzett érintéses, háttérbe küldési és visszatérési teszt;
- hosszú, többnapos offline-idő és nagy mentésállomány terheléses tesztje;
- a teljes kampány teljes végigjátszása minden ritka véletlen esemény-kimenetellel;
- többhetes gazdasági szimuláció a teljes fejlődési görbén.

Ezek nélkül nem lenne korrekt azt állítani, hogy a játék minden lehetséges körülmény között hibátlan.

## 6. Javítási javaslat a következő kiadáshoz

1. A három ismételhető flottabevetés korai gazdasági hozamának újrakalibrálása, hajóméret-független jutalom megtartásával.
2. A normál bányászati küldetés 4%-os kockázatának implementálása vagy eltávolítása a konfigurációból.
3. Kampányhaladás mély validálása és normalizálása mentésbetöltéskor.
4. Ésszerű numerikus felső korlátok és egészszám-ellenőrzés a mentés mezőire.
5. A végzetes fekete lyuk expedíció jelentésének helyes besorolása.
6. Kampánybiztonsági alternatíva a fekete lyuk adatmintájának megszerzésére, ritka teljes veszteség esetén.
7. Valós eszközös Android- és böngészős teszt, mielőtt a kiadást véglegesen stabilnak minősítjük.

## Végkövetkeztetés

A v0.1.88 az előző kiadásnál lényegesen jobban védett a korábban feltárt flottakezelési, mentésmigrációs, kampánycélpont- és harci számítási hibákkal szemben. A megismételt célzott tesztcsomagok átmentek. **A most ellenőrzött kódban nem találtam bizonyított, azonnali játékromboló regressziót.**

A kiadás azonban még nem tekinthető véglegesen lezárt, minden szempontból bizonyítottan stabil verziónak: a fenti gazdasági és mentésvalidálási maradványokat érdemes javítani, a böngészős és Android-eszközös tesztet pedig külön el kell végezni.
