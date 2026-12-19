# ASTRA FRONTIER – CHANGELOG

## v0.2.00 – GALACTIC EXPLORATION UPDATE
- A galaxis 13 szektorra bővült; négy új, asztrofizikával feloldható célpont: Silent Archive, Rift Crown, Oblivion Veil és Auralith Sanctum. Nova Prime továbbra is az egyetlen játékosbolygó.
- Minden szektor saját nyersanyag-specialitást, veszélyességi szintet, frakciót és háttértörténetet kapott; a galaxis térképe, csatlakozásai és célpont-adatlapjai kibővültek.
- A procedurális ellenfelek helyi frakcióhoz igazodó neveket és hajóösszetételt kapnak; a rajok harci ereje a szektor szintjével fokozódik.
- Öt egyedi szektor-főellenfél került be, a korábbi Abyssal kampány-főellenfél megőrzésével. A legyőzött főellenfelek nem élednek újra szektor-újranyitáskor.
- Időkorlátos galaktikus események: segélykérés/kalózcsapda, ritka nyersanyagraktár és Auralith archívumjel. A jelzés időzített, a célobjektum és a jutalom ID-alapú, térugráskor megőrzött.
- Négy tervrajj és négy ritka modul: +8% támadás, +8% pajzshozzájárulás, 8%-kal rövidebb szektorutazás, +12% roncs-/raktárjutalom. A tervrajjakat meg kell szerezni, a modulokat nyersanyagért le kell gyártani; egyszerre legfeljebb kettő lehet aktív.
- A támadás- és pajzsbónusz a tényleges flottaharci számításba és a birodalmi erőpontba is bekerült. A kvantum hajtómű a tényleges galaktikus utazási időt csökkenti.
- A régi mentések automatikusan migrálják az új adatmezőket; meglévő objektumok megmaradnak, teljesített cache/konvoj-felfedezés nem szaporodik újra, aktív esemény megmarad térugrás után.
- A kampányfejezetek, küldetések és a hat bolygóvédelmi egységtípus definíciója változatlan maradt.
- Célzott regressziós Node-tesztek, JavaScript szintaktikai ellenőrzések és csomagintegritás-ellenőrzés sikeres. Böngészős headless és fizikai Android-teszt nem zárult le.

## v0.1.91 – Sérülő és javítható bolygóvédelem
- Minden védelmi egységtípushoz külön, százalékos állapot tartozik; a típus összes egységének átlagos épsége jelenik meg.
- A sérülés arányosan csökkenti a védelmi tűzerőt, pajzsot és szerkezeti értéket, valamint a kalózok elleni védelmi képességeket és a birodalmi erőpontot.
- A Varkas kalóztámadások győzelem esetén is okozhatnak kisebb, vereségnél jelentősebb védelmi sérülést.
- Kalózvereség esetén a meglévő védelmi állomány legfeljebb 10%-ából (súlyos vereségnél legfeljebb 20%-ából) semmisülhetnek meg egységek; a tényleges veszteség a vereség súlyától függő eséllyel történik.
- A megmaradt védelmi egységek javíthatók. A javítás típusonként külön sorban fut, nyersanyagköltséggel és időigénnyel, 100%-os állapotig.
- Az újonnan legyártott egységek 100%-os állapotban kerülnek az adott típus állományába; a meglévő sérült állomány átlagos állapota az új egységek érkezésével súlyozva frissül.
- A régi mentések hiányzó védelmi állapotadatai automatikusan 100%-ra migrálódnak; a folyamatban lévő javítási sor menthető és visszatölthető.
- A célzott regressziós tesztek 6/6 eredménnyel sikeresek; mindkét inline JavaScript blokk szintaktikai ellenőrzése sikeres.

## v0.1.90 – Flottabevetések és birodalmi erőpont stabilizálása
- Az aktív felderítő, bányászati és járőrbevetések alap-kockázata 2,5% / 4,5% / 9%; a harci erő a korábbi szabály szerint tovább csökkenti a kockázatot, a 2%-os minimum megmaradt.
- Sikeres flottabevetésnél nincs automatikus hajósérülés; kudarc esetén nincs végleges hajóvesztés, a jutalom elmarad, és a hajók csak enyhe (2–3%) sérüléssel térnek vissza.
- A fix, hajószámtól és harci erőtől független jutalmak: felderítés 10/4/1, bányászat 20/8/3, járőr 16/6/2 (fém/kristály/deutérium).
- A Flotta felülete előre közli, hogy kudarc esetén a jutalom elvész, de hajó nem semmisül meg véglegesen; a járőr leírása is a fix jutalomhoz igazodik.
- A birodalmi erőpont most a küldetés-, szállítás-, szektorutazási, objektumfelderítő és támadóflottákat is beszámítja, a mentett hajóintegritással súlyozva.
- A fekete lyukban már elveszített felderítőhajó nem számít be az úton lévő hajók közé.
- Célzott regressziós tesztek: JavaScript-szintaxis 2/2; feladatkockázat és jutalom 3/3; sikeres/sikertelen bevetés; minden úton lévő flottatípus és integritás; verzió- és UI-szövegek.

## v0.1.89 – Második audit utáni korrekciók
- A három ismételhető flottabevetés jutalma fix és hajóállománytól független; az egységes indítási várakozás 20 perc.
- A normál Bányászati expedíció 4%-os kockázata ténylegesen érvényesül a küldetés lezárásakor.
- A kampány mentésvalidációja ellenőrzi az objektíva-azonosítókat, a célértékeket, a folytonos küldetéssorrendet és a párbeszéd állapotát.
- A migráció és a mentésvalidáció a Nova Prime raktárkapacitását, az Aetherium-korlátot, valamint az épület-/kutatási szinteket és flottamennyiségeket is korlátozza.
- A helyi loadState() és a backup-visszaállítás megmaradt; a mentésmigráció a szigorú validáció előtt fut.
- Végzetes fekete lyukvizsgálatnál a vészjeladó adatmintája begyűjthető marad; a lezáró jelentés helyesen DANGER.
- A flottabevetések kijelzett kockázati minimuma egyezik a tényleges indítási kockázattal.
- 27 mentés/gazdasági teszt és 13 flottás regressziós teszt sikeres; mindkét inline JavaScript blokk szintaktikailag rendben.

## v0.1.88 – Teljes audit utáni stabilizáció
- A flottabevetések jutalmai jelentősen visszafogva; a bányászat marad az elsődleges nyersanyagforrás.
- Közös aktív bevetéses korlát és egységes indítási várakozás.
- A támadás most ténylegesen lefoglalja a támadóhajókat; a harc a rögzített expedíciós flottából számol, csak a túlélők térnek vissza.
- A szektorutazás és objektumfelderítés valódi hajót igényel és lefoglalja; a fekete lyuk kizárólag ezt a hajót veszélyezteti.
- A térugrás nem törli a rögzített és kampánycélpont ellenséges flottákat.
- A hajótest hozzáadódik az összesített flottaharci értékhez; a hajóveszteség a bevetett flottából számítódik.
- Az új hajók 100%-os állapotban készülnek el; a sérült hajók integritása megmarad.
- A Varkas fenyegetés és a bolygóvédelem harci hatásai kiegyensúlyozva.
- Az Asztrofizika szektorokat nyit meg; a régi kolónia- és szállítási rendszer lezárva, a régi mentések migrálódnak.
- Részletes mentésvalidáció, biztonságos import és HTML-szövegek escape-elése.
- A fejlesztői /chris1 parancs kikerült a kiadásból.

## Korábbi verziók
A korábbi fejlesztések és változások a megelőző csomagok dokumentációjában találhatók.


## v0.2.01 – Auralith-adattöredékek és ősi technológia
- Auralith-archívumok gyűjthető, külön készletként kezelt adattöredéket adnak.
- A Raktár / Inventory külön kijelzőn mutatja a töredékek számát és a 10 darabos előrehaladást.
- A 10. töredék automatikusan feloldja az Auralith-rezonanciát: +5% flottatámadóerő és +5% pajzshozzájárulás.
- A korábbi tervrajz- és Aetherium-archívumjutalmak megmaradnak.
- Régi mentések automatikusan migrálódnak; a korábbi mentések új töredékmező nélkül is betölthetők.


## v0.2.02 – Bolygó átnevezése
- A Bolygói parancsnokság képernyőjén átnevezhető a Nova Prime bolygó.
- Az első átnevezés ingyenes; minden további átnevezés 10 Aetheriumba kerül.
- Az új név mentődik, és a bolygóparancsnokságon, a bolygóvédelmi és kalózriasztási felületeken, valamint a kapcsolódó jelentésekben jelenik meg.
- A régi mentések automatikusan Nova Prime névvel és az ingyenes első átnevezés lehetőségével töltődnek be.
- Névkorlát: 2–24 karakter; betűk, számok, szóköz, pont, kötőjel és aposztróf.

# ASTRA FRONTIER – CHANGELOG v0.2.03

## COMMANDER IDENTITY UPDATE

- Added independent commander-name rename control on the Nova Prime overview.
- First commander rename is free; each later rename costs exactly 10 Aetherium.
- Commander name is validated (2–20 characters; Unicode letters supported) and safely rendered.
- Commander rename counter is independent from the planet rename counter.
- Existing saves migrate with their current commander name and a free first commander rename.
- Commander name updates in the top command bar and the planet overview commander chip.
- Rename action is recorded in reports and persisted immediately.
- No changes to campaign, economy, fleet, defenses, sectors, Auralith fragments or planet rename pricing.


# ASTRA FRONTIER – CHANGELOG v0.2.04

## SINGLE HOMEWORLD UPDATE

- A többbolygós/kolóniarendszer aktív játékmeneti részei eltávolítva; Nova Prime az egyetlen saját bolygó.
- Eltávolítva a kolóniafelület, kolóniaalapítás, kolonizáló hajó, kolóniafejlesztés, bolygóközi szállítási UI/időzítés, valamint az elavult kolónia-kód és -grafika.
- Egyszeri régi mentésmigráció megmaradt: kolóniakészletek és aktív szállítmányok Nova Prime-ra kerülnek, a Freighter hajók visszakerülnek a flottába, a kolonizáló hajók és függő gyártásuk részleges költség-visszatérítést kapnak.
- A migráció az örökölt nyersanyaghoz igazítja a Nova Prime raktárkapacitását, majd eltávolítja a régi kolónia-adatmezőket; ismételt futáskor nem ad kettős jóváírást.
- A történeti gyűjthető neve „Adatfoszlány”; a régi kampánymenetések korábbi nevei automatikusan migrálódnak.
- A külön Auralith-töredék készlet és Auralith-rezonancia változatlan maradt.
- A parancskonzol, a flottaküldetések feladatai/jutalmai/kockázatai/lezárási logikája, a gazdaság, a kutatás, a galaxis és a bolygóvédelem nem változott.
- Célzott regressziós, mentésmigrációs, JavaScript-szintaxis, HTML-ID és csomagellenőrzések sikeresek.

# ASTRA FRONTIER – CHANGELOG v0.2.04a

## DEVELOPER CONSOLE HOTFIX
- A `/chris1` parancs visszaállítva a Jelentések / Parancskonzol felületén.
- A parancs +10 000 fémet, +10 000 kristályt, +10 000 deutériumot és +10 000 Aetheriumot ír jóvá.
- A jóváírás tiszteletben tartja a fém-, kristály- és deutériumraktárak, valamint az Aetherium mentési korlátját; megtelt raktárnál a konzol a ténylegesen jóváírt mennyiséget jelzi.
- Az energia nem készlet, hanem nettó óránkénti termelési mérleg, ezért nem módosítható készletként.
- A parancs azonnal menti az állapotot, frissíti a felső erőforrássávot, és naplózza a jóváírást.
- A módosítás a v0.2.04 eredeti, egyfájlos HTML-felépítését, a normál gazdaságot és a mentési struktúrát nem alakítja át.


# ASTRA FRONTIER – CHANGELOG v0.2.04b

## UX CLARITY UPDATE
- A kezdő Parancsnoki protokoll flottaküldetés-mérföldköve egyértelműen megnevezi a Flottaküldetések menüt és a visszatéréskor történő teljesülést.
- Az időkorlátos galaktikus eseményeknél látható, hogy opcionálisak, és nem szükségesek a fő kampány folytatásához.
- Az Auralith-archívum eseményleírása a tényleges jutalmakat nevezi meg: Auralith-töredék, hiányzó modul-tervrajz, illetve teljes tervrajzkészlet esetén +18 Aetherium.
- A galaktikus objektumok újonnan generált Auralith-relikvia neve nem keveredik össze a kampány történeti „Adatfoszlány” jutalmával.
- Az Aetherium leírása feltünteti a parancsnok és a bolygó átnevezésének költségét: külön-külön az első átnevezés ingyenes, a továbbiak 10 Aetheriumba kerülnek.
- A „Raktár / Inventory” felirat egységesen „Raktár” lett.
- A módosítások kizárólag látható szövegeket és címkéket érintenek; a gazdaság, jutalmak, küldetéslogika, harc, mentési szerkezet és a `/chris1` parancs működése változatlan.
