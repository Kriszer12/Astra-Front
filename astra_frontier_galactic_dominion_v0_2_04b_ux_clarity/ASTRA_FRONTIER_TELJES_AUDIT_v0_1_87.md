# ASTRA FRONTIER: GALACTIC DOMINION – teljes audit

**Vizsgált verzió:** v0.1.87  
**Vizsgálat dátuma:** 2026. december 19.  
**Vizsgált csomag:** `astra_frontier_galactic_dominion_v0_1_87.zip` és a hozzá tartozó önálló HTML  
**Audit típusa:** statikus kódaudit, játékmeneti és gazdasági képletek elemzése, mentési folyamatok és állapotátmenetek ellenőrzése.  
**Változtatás:** a játék kódja nem módosult.

---

## 1. Vezetői összefoglaló

A v0.1.87 egy működőképes, önálló HTML-alapú, egyjátékos stratégiai játék alapja. A fő rendszerek már jelen vannak: bolygógazdaság, épületfejlesztés, kutatás, hajógyár, flotta, szektorok, felderítés, kampány, bolygóvédelem, kalóz-AI, mentés és mobilnavigáció.

**A legnagyobb probléma nem szintaktikai JavaScript-hiba, hanem néhány, egymástól független rendszer közötti logikai és egyensúlyi rés.** Ezek közül a legfontosabbak:

1. A flottabevetések jutalma extrém mértékben meghaladja a normál nyersanyagtermelést.
2. A támadóflotta nincs lefoglalva, ezért egy már úton lévő támadás hajói közben másik küldetésre is elküldhetők.
3. A térugrás eltávolítja a szektor rögzített ellenséges flottáit, így kampánycélpontokat és akár a végső bosst is eltüntetheti.
4. A felderítés nem igényel és nem foglal le tényleges felderítőhajót.
5. A kódban továbbra is aktív kolónia- és bolygóközi logika van, annak ellenére, hogy a játék tervezési iránya egyetlen saját bolygó, Nova Prime.
6. A harcrendszer leegyszerűsített, és több hajóadat – különösen a hajótest – nem befolyásolja a flottaharcot.
7. A mentésimport ellenőrzése túl felületes, ezért hibás vagy módosított JSON-ból hibás játékállapot jöhet létre.

**Összítélet:** a játék alapja nem újraírandó, de a következő nagyobb tartalmi bővítés előtt indokolt egy célzott stabilizációs és egyensúlyozási kör. A legsürgősebb javítások a gazdasági exploit, a flottafoglalás, a kampány softlockok és a kolóniamaradványok.

## 2. Auditpontszámok – minőségi értékelés

| Terület | Állapot | Megjegyzés |
|---|---|---|
| JavaScript-szintaxis | **Jó** | Mindkét inline script átment a `node --check` ellenőrzésen. |
| HTML statikus szerkezete | **Jó** | A statikus HTML-ben 53 ID található, duplikációt nem találtam. |
| ZIP-csomag | **Jó** | A ZIP integritásellenőrzése sikeres; a benne lévő `index.html` bájtról bájtra megegyezik az önálló HTML-lel. |
| Gazdasági egyensúly | **Kritikus javítandó** | A flottabevetések túlzott mennyiségű nyersanyagot termelnek. |
| Hajó- és flottakezelés | **Magas kockázat** | Több művelet nem foglalja le egységesen a hajókat. |
| Harcrendszer | **Közepes–magas kockázat** | A hajótest nincs bekötve, a veszteségmodell korlátozott. |
| Kampány és szektorok | **Magas kockázat** | A térugrás kitörölhet kötelező kampánycélpontokat. |
| Mentés és import | **Közepes kockázat** | A sémaellenőrzés nem ellenőrzi a belső elemeket és típusokat. |
| Egybolygós koncepció | **Magas eltérés** | A régi kolóniarendszer még aktívan termelhet és bónuszokat adhat. |
| Mobilfelület és hozzáférhetőség | **Közepes** | A nagyított nézet le van tiltva; tényleges Android-ellenőrzés még nincs. |
| Hosszú távú MMO-alkalmasság | **Jelenleg nincs meg** | A játék kliensoldali, helyi mentésre épül; ez egyjátékos HTML-játékhoz megfelelő, MMO-hoz nem. |

A pontszámok szakmai prioritásjelölések, nem automatikus tesztlefedettségi százalékok.

---

## 3. Kritikus és magas prioritású megállapítások

### P1 – A flottabevetésekből túlzott nyersanyagtermelés szerezhető

**Érintett kód:** `customFleetReward()` és `launchCustomFleet()` – kb. 1894–1912. sor; `FLEET_TASKS` – kb. 184–188. sor.

A felderítő, bányászati és járőrküldetések jutalma a kiválasztott hajók számával, rakterével vagy harci erejével nő. A küldetéseknek nincs megfelelő nyersanyagköltségük, nincs érdemi újraindítási korlátjuk, és legfeljebb három bevetés futhat egyszerre.

**Ellenőrizhető példa – egyetlen VESPER felderítőhajó:**

- Alapsebesség: 360.
- Küldetési idő: kb. 38,7 másodperc.
- Jutalom sikeres küldetésenként: 345 fém, 190 kristály, 67 deutérium.
- A képletből számított kockázat: kb. 2,9%.
- Várható hozam folyamatos ismétléssel: kb. **31 190 fém, 17 177 kristály és 6 057 deutérium óránként**.

A kezdő bányák számított termelése körülbelül **91 fém, 37 kristály és 11 deutérium óránként**. Így egyetlen VESPER felderítőbevetésekkel több százszor gyorsabban gyűjthető nyersanyagot adhat, mint a kezdő bolygógazdaság.

**Ellenőrizhető példa – egy Freighter bányászati expedíció:**

- Raktér: 1 800.
- Küldetési idő: kb. 187,4 másodperc.
- Jutalom: 906 fém, 358 kristály, 202 deutérium.
- Kockázat: 7,5%.
- Várható hozam folyamatos ismétléssel: kb. **16 097 fém, 6 361 kristály és 3 589 deutérium óránként**.

Ez is jóval meghaladja a kezdő bányák hozamát. A játékos ezért gazdaságilag nem a bányák fejlesztésében, hanem a rövid flottabevetések ismétlésében érdekelt.

**Hatás:** a bánya-, raktár-, kutatás- és hajógyári árak közötti gazdasági egyensúly felborul. A fejlődés fő korlátja a kattintgatás és a küldetések újraindítása lesz.

**Javasolt javítás:** a jutalom ne skálázódjon ilyen közvetlenül minden hajóval; legyen küldetési költség, időarányos jutalom, napi/óránkénti korlát vagy kockázat- és rakományveszteség. A várható óránkénti hozamot a bányatermeléshez és a kampányjutalmakhoz kell igazítani.

### P1 – A támadóflotta nincs lefoglalva a harc idejére

**Érintett kód:** `attackFleet()` / `startAttackExpedition()` – kb. 1544–1558. sor; `launchCustomFleet()` – kb. 1899–1912. sor; harci érkezés kezelése az `advance()` függvényben – kb. 860–958. sor.

A támadás elindítása létrehoz egy `attackExpedition` állapotot, de nem vonja le és nem foglalja le a támadóhajókat. A hajók a `state.ships` készletben maradnak. Közben a flottamenüből a játékos elindíthatja ugyanezeket a hajókat egy másik, egyedi bevetésre.

Amikor a támadóflotta megérkezik, a `resolveFleetAttack()` az akkori szabad `state.ships` állományból számolja újra a harci erőt. Ha a hajók közben másik küldetésen vannak, a támadás erő nélkül érkezhet meg. Az `advance()` ezt követően akár azt az üzenetet is megjelenítheti, hogy a teljes támadóflotta megsemmisült, miközben a hajók valójában egy másik küldetésen vannak, és később visszatérhetnek.

**Hatás:** hamis veszteségüzenet, hibás harci eredmény, egymást keresztező küldetések és kihasználható állapotverseny.

**Javasolt javítás:** közös flottalefoglalási rendszer kell. Minden küldetéshez rögzített hajólista tartozzon; a lefoglalt egységeket a többi művelet ne tudja kiválasztani. A támadás, objektumfelderítés, térutazás és egyedi bevetés ugyanazt a foglalási logikát használja.

### P1 – A térugrás eltünteti a rögzített ellenséges flottákat, és kampányt zárhat zsákutcába

**Érintett kód:** `spaceJump()` – kb. 1367–1385. sor; `campaignObjectiveMatches()` – kb. 254–267. sor; `campaignPrepareFinalBoss()` – kb. 287. sortól.

A `spaceJump()` újradobja a szektor kilenc radarobjektumát, majd a teljes `state.sectorFleets[sectorId]` listát üres tömbre állítja. Ez nem csak a procedurális ellenségeket törli, hanem az előre meghatározott történeti célpontokat is.

A kampányban több konkrét azonosítójú célpont szerepel, például:

- `nemesis-guard` – Auralith-archívum őrzői.
- `rift-sentinels` – Rift őrszemek.
- `void-legion` – Üresség Légiója.
- `abyssal-unknown` – Üresség Hírnöke.

A kampánycél-illesztés a nem kalóz célpontoknál konkrét ellenségazonosítót követel. A térugrás után az új procedurális flották nem tudják ezeket helyettesíteni. A végső boss csak a végső küldetés indításakor kerül vissza a szektorba, de egy már folyamatban lévő küldetés közben a térugrás törölheti.

**Hatás:** a játékos úgy is elveszítheti a kampány teljesítésének lehetőségét, hogy nem veszít csatát; a küldetéshez szükséges célpont egyszerűen megszűnik létezni.

**Javasolt javítás:** a térugrás csak procedurális objektumokat cseréljen. A kampányhoz kötött és rögzített szektorflottákat ne törölje. Aktív kampánycél vagy folyamatban lévő expedíció alatt a térugrást blokkolni kell, vagy a célpontot automatikusan vissza kell állítani.

### P1 – Az objektumfelderítés nem igényel felderítőhajót, és nem foglal le egységet

**Érintett kód:** `exploreObject()` – kb. 1317–1324. sor; `resolveObjectExploration()` – kb. 1326–1360. sor.

Az `exploreObject()` csak azt ellenőrzi, hogy az objektum létezik, még felderítetlen, és nincs másik objektumexpedíció. Nem ellenőrzi, hogy van-e szabad VESPER vagy Interceptor, és nem von le vagy foglal le hajót.

A felderítést a felület mégis úgy jelzi, mintha felderítőhajó indult volna. Fekete lyuknál a 10%-os végzetes kimenet egy véletlenszerű, a bolygón rendelkezésre álló hajótípust csökkenthet, nem feltétlenül azt az egységet, amely a felderítést végrehajtotta volna.

**Hatás:** a felderítés gyakorlatilag ingyenes lehet, miközben a fekete lyuk egy tetszőleges hajót is elvehet. A veszély és a ténylegesen bevetett egység nincs összekapcsolva.

**Javasolt javítás:** legalább egy VESPER vagy más kijelölt felderítőegység legyen szükséges és küldetés közben foglalt. A fekete lyuk csak a tényleges expedíciós hajót veszélyeztethesse.

### P1/P2 – A régi kolóniarendszer a háttérben továbbra is működik

**Érintett kód:** `freshState()` – kb. 221–230. sor; `migrateSaveState()` – kb. 470–511. sor; `advance()` – kb. 860–958. sor; `storageCaps()` – kb. 568. sortól; `colonyResearchBonus()` – kb. 597. sor; `renderGalaxy()` – kb. 1387–1465. sor; `render()` – kb. 1711. sor.

A friss játék már üres kolónialistával indul, és a Colony Ship nincs a hajógyárban, de a régi rendszer több ponton aktív maradt:

- A régi mentés kolóniáit és szállítmányait a migráció megőrzi.
- Az `advance()` tovább termelteti a kolóniákat, és tovább lépteti a bolygóközi szállítmányokat.
- A régi kolóniák raktárkapacitást és kutatási időbónuszt adhatnak.
- A galaxis képernyő még mindig megjelenít kolóniás előnézetet és kolonizációs gombot.
- A `colonize-current` művelet csak egy „már nem érhető el” üzenetet ad.
- A kolóniákhoz tartozó régi nézet nincs benne a `render()` nézettérképében, ezért egy ilyen menüpont visszaesik az áttekintőre.

**Hatás:** eltérés van a játék deklarált egybolygós identitása és az aktív kód között. Régi mentésnél rejtett termelés és bónusz maradhat, miközben a játékos nem tudja ezeket normálisan kezelni.

**Javasolt javítás:** a migráció során a régi kolóniákat tudatosan kezelni kell: vagy átalakítani őket Nova Prime-on használható kompenzációvá, vagy szabályosan lezárni. A kolóniatermelést, szállítást, rejtett kutatási bónuszt, Colony Shipet, kolóniafelületet és a kolonizációs gombokat egyetlen egységes takarítási döntéssel kell rendezni. A felhasználó egybolygós döntése alapján a javasolt irány a játékbeli kolóniafunkció teljes eltávolítása.

---

## 4. Harcrendszer és flottabalansz

### P2 – A hajótest értéke nincs bekötve a flottaharcba

**Érintett kód:** hajóadatok – kb. 120–180. sor; `fleetPower()` – kb. 1507. sor; `selectedFleetStats()` – kb. 1227. sortól; `resolveFleetAttack()` – kb. 1561. sortól.

A hajógyár minden hajónál kijelzi a „Hajótest” statisztikát, és a hajóadatok tartalmaznak `hull` mezőt. A flottaharci erő azonban kizárólag a támadásból és a pajzs 0,38-szoros súlyából számolódik. A `resolveFleetAttack()` sem használ hajónkénti hajótestet vagy tényleges találatpontokat; egyetlen összesített erőarányból számol veszteséget és sérülést.

**Hatás:** a játékos joggal hiheti, hogy a nagy hajótestű hajó tartósabb a csatában, de ez a jelenlegi flottaharc képletében nem ad külön túlélési előnyt. A hajótest jelenleg inkább kijelzett, mint valódi harci statisztika.

**Javasolt javítás:** vagy legyen tényleges, hajónkénti életerő/hajótest és sebzéselszámolás, vagy a statisztikát át kell nevezni/eltávolítani, ha nem része a harci modellnek.

### P2 – A harci veszteség nem arányos a flotta méretével

**Érintett kód:** `resolveFleetAttack()` – kb. 1561–1585. sor.

A harci eredmény egy összesített erőarányon alapul. Ha a játékos nem győz, a veszteségszámítás a legkisebb támadóerejű hajóosztályok közül választ, és a ciklus legfeljebb egy vagy két hajóosztály után megáll. A 0,78 és 1,12 közötti erőarányban egy hajótípust érint; ennél gyengébb helyzetben legfeljebb két hajóosztályt. Közben az ellenség ereje ismételt támadásokkal 52%-ra vagy 82%-ra csökken.

**Hatás:** a nagy flotta sem feltétlenül szenved a flottaméretéhez arányos veszteséget, az ellenség pedig ismételt támadásokkal fokozatosan „ledarálható”. Ez a harcot inkább egy erőarány-csökkentő ciklussá, nem pedig összetett csatává teszi.

**Javasolt javítás:** veszteséget a tényleges bevetett hajók számából, hajótestéből és ellenséges tűzerejéből kell számítani. A részleges győzelem és vereség maradhat, de a célpont gyengülésének és a játékos veszteségének kölcsönösen arányosnak kell lennie.

### P2 – A Varkas random támadásai a fejlett játékos számára túl könnyűvé válnak

**Érintett kód:** `startPirateThreat()` – kb. 735. sortól; `pirateDefenderPower()` – kb. 730. sortól; `resolvePirateThreat()` – kb. 776. sortól.

A random támadás ereje a játékos védelmi erejének 68–86%-a, legalább 180-as erővel, és 220-as alsó referenciaértékkel:

`max(180, round(max(220, saját erő) × 0,68–0,86))`

A kezdő flotta számított harci ereje 192,48, a random támadás maximális kezdő ereje 189. Ezért egy teljesen ép kezdő flottát az első random támadás nem tud legyőzni. 220-as játékoserő felett az ellenség legfeljebb a saját erő 86%-a, vagyis a random AI ekkor is garantáltan gyengébb.

A győzelem sérülést okoz a flottának, ezért későbbi támadásoknál lehet veszély, különösen a kezdő, 220 alatti tartományban. A fejlett játékosnál azonban az ellenfél a saját erejéhez képest mindig gyengébb.

**Hatás:** a rendszer a játékostól függő erősödés helyett túl biztonságos skálázást használ. A támadás nem válik érdemben nehezebbé, amikor a játékos flottája fejlődik.

**Javasolt javítás:** a fenyegetés erősségét szektorhoz, játékidőhöz, kampányfejezethez vagy védelmi szinthez kell kötni, és néha a játékos fölé is kerülhet. A random támadás és a csali külön kockázati profilja maradjon meg.

### P2 – Az új hajók átvehetik a régi, sérült osztály állapotát

**Érintett kód:** `finishShip()` – kb. 692. sor; `shipIntegrity` a mentésállapotban – kb. 228. sor.

A hajóintegritás nem példányonként, hanem hajóosztályonként van tárolva. A gyártás befejezésekor a kód csak akkor állítja 100%-ra az integritást, ha az adott hajóosztályból korábban egyetlen hajó sem volt. Ha az osztály már sérült hajókat tartalmaz, az újonnan gyártott hajók is ugyanazt a sérültségi százalékot öröklik.

**Hatás:** az újonnan elkészült hajó nem feltétlenül teljes állapotú.

**Javasolt javítás:** hajóosztályonkénti átlagállapot helyett egyedi hajóállapotot kell tárolni, vagy legalább a gyártott darabszámot 100%-os állapotként külön nyilvántartani.

### P2 – A védelmi egységek speciális szerepe nagyrészt csak leírás

**Érintett kód:** `PLANET_DEFENSES` – kb. 100–120. sor; `defenseTotals()` – kb. 710. sortól; `resolvePirateThreat()` – kb. 776. sortól.

A hat bolygóvédelmi típus külön szerep- és bónuszleírást kapott, de a Varkas elleni harcban a védelem egyetlen összesített támadás/pajzs/hajótest számmá adódik össze. A rakétavédelem, lézeres rács és elfogóhangár nem kap külön célpont- vagy harci viselkedést. A megépített védelmi egységek nem sérülnek és nem semmisülnek meg a Varkas támadások eredményeként.

**Hatás:** a védelem felépítése stratégiai befektetés, de a különböző típusok taktikai szerepe alig különbözik, és az egyszer megépített védelem tartósan növeli az erőt.

**Javasolt javítás:** vagy valódi szerepspecifikus védekezési mechanika és javítási/veszteségi kockázat, vagy egyszerűbb, egyértelműen statisztikai védelmi kategóriák.

---

## 5. Kutatás, épületek és erőforrásgazdaság

### P2 – A Hajtóműtechnológia nem rövidíti az összes kijelzett utazást

**Érintett kód:** `TECHS.engines` – kb. 160–170. sor; `launchCustomFleet()` – kb. 1908. sor; `launchMission()` – kb. 1924. sor; `travelDuration()` – kb. 1929–1933. sor; objektum- és támadóexpedíció – kb. 1317. és 1550. sor.

A Hajtóműtechnológia leírása a flottaműveletek és utazások idejét rövidíti. A tényleges képlet csökkenti a saját flottabevetések és régi általános küldetések időtartamát, de a galaktikus szektorváltás fix 60 másodperc marad. Az objektumfelderítés 20 másodperces, a támadás 20 másodperces oda-vissza folyamata szintén nem használja a kutatási szintet.

**Hatás:** a technológia leírása szélesebb hatást ígér, mint amit ténylegesen teljesít.

**Javasolt javítás:** közös utazásiidő-függvény, amelyet a szektorutazás, felderítés és támadás is meghív. Legyen alsó időkorlát, hogy magas kutatási szinttel se váljanak a küldetések gyakorlatilag azonnalivá.

### Alapgazdaság – amit a képletek alapján sikerült megerősíteni

A kezdő állapot épületszintjei: Fém bánya 3, Kristályfinomító 2, Deutérium-finomító 1, Napenergia-állomás 3. A kezdő energiahatékonyság teljes, a nettó energiamérleg +77/óra.

A termelési függvény alapján a kezdő termelés:

| Erőforrás | Kezdő termelés |
|---|---:|
| Fém | kb. 91 / óra |
| Kristály | kb. 37 / óra |
| Deutérium | kb. 11 / óra |
| Energia | +77 nettó / óra |
| Aetherium | +5 / óra |

Az épületköltségek 1,5-szeres, az építési idők 1,45-szeres szintnövekedést használnak. A kutatási költségek és alapidők 1,65-szörös szintnövekedést használnak, a labor 12%-os időosztó bónuszt ad szintenként. A hajógyár 3%-os időcsökkentése maximum 30%-ig skálázódik.

**Értékelés:** ezek a képletek külön-külön következetesek, és a közelmúltbeli árazási módosítások után a belépő fejlesztések már nem azonnaliak. A globális gazdasági egyensúlyt azonban a flottabevetések jutalma felülírja, ezért a bányák, épületek és kutatások hosszú távú egyensúlya csak a küldetésjutalmak rendezése után ítélhető meg véglegesen.

### P2 – A `/chris1` parancs korlátlanul megkerülheti a gazdaságot és a raktárkapacitást

**Érintett kód:** `runReportConsoleCommand()` – kb. 1685–1697. sor.

A rejtett `/chris1` parancs minden aktiváláskor +10 000 fémet, +10 000 kristályt, +10 000 deutériumot és +1 000 Aetheriumot ad. Nincs felhasználási korlát, és az értékeket közvetlenül a készlethez adja, nem a normál `addResources()` függvényen keresztül, így a normál raktárkapacitást is meghaladhatja.

Ez fejlesztői/tesztparancsként érthető, különösen, ha szándékosan került a játékba. **Éles játékmeneti egyensúlyvizsgálatkor viszont nem használható**, és kiadásra szánt változatban fejlesztői kapcsoló mögé kell tenni vagy eltávolítani.

### P3 – Az Aetherium ismertetője nem sorolja fel az összes gyorsítható folyamatot

**Érintett kód:** Aetherium ismertető – kb. 62. sor; `getAetheriumQueue()` – kb. 1811. sor.

Az ismertető épület- és kutatásgyorsítást említ, de a játék a bolygóvédelmi és aktív hajógyártási sor gyorsítását is támogatja. Ez nem mechanikai hiba, hanem dokumentációs/UX-eltérés.

---

## 6. Mentés, importálás és adatintegritás

### P2 – A mentésvalidálás csak a legfelső szintű struktúrát ellenőrzi

**Érintett kód:** `isValidEmpireSave()` – kb. 513–516. sor; `migrateSaveState()` – kb. 470–511. sor; `importSaveFile()` – kb. 1954–1970. sor.

A validátor azt ellenőrzi, hogy néhány fő objektum létezik-e, és a `missions`, `shipQueue`, `visited` tömb-e. Nem vizsgálja meg a tömbök elemeit, a gyártási sor mezőit, a `resources`, `buildings`, `research` összes kötelező numerikus mezőjét, illetve a szektorflották belső objektumait.

Például egy olyan JSON, amelyben a `missions` tömb `null` vagy hibás rekordot tartalmaz, a felső szintű ellenőrzésen átjuthat, de az `advance()` a `m.remaining` mező olvasásakor hibát dobhat. Egy hibás `buildingQueue.remaining` érték NaN-ná válhat, és a sor befejezése elakadhat.

**Hatás:** egy külsőleg módosított vagy részben sérült mentés elfogadása után a játék összeomolhat, egy folyamat beragadhat, vagy a gazdasági értékek NaN-ná válhatnak.

**Javasolt javítás:** verziózott, mezőnkénti sémaellenőrzés és migráció. Minden szám legyen véges, a szintek és mennyiségek nemnegatív egész számok, az azonosítók ismert listából jöjjenek, a sorok rekordjai teljesek legyenek. A mentést előbb validálni és normalizálni kell, és csak utána lehet az aktív állapotot lecserélni.

### P2/P3 – Importált mentésből HTML-injektálás lehetséges a felületen

**Érintett kód:** `queueMarkup()` – kb. 962–967. sor; `renderGalaxy()` – kb. 1387–1465. sor; mentésimport – kb. 1954–1970. sor.

Egy importált mentésben szereplő `buildingQueue.name`, `researchQueue.name` vagy szektorflotta-név bizonyos helyeken közvetlenül kerül az `innerHTML`-be, HTML-escape nélkül. Mivel az importvalidálás nem szűri ezeket a karakterláncokat, egy módosított mentés HTML-elemeket vagy eseményattribútumokat juttathat a felületbe.

Ez helyi, importfájlhoz kötött kockázat, nem szerveroldali távoli sebezhetőség. Egy megbízhatatlan forrásból származó mentést mégis érdemes biztonságos szövegként kezelni.

**Javasolt javítás:** dinamikus, importból származó szöveghez minden esetben `escapeHtml()` vagy `textContent`; az ID-k és enummezők engedélyezőlistás validálása.

### Pozitív mentési elemek

- A fő mentés mellett külön biztonsági másolat is készül.
- A betöltés megpróbálja a biztonsági másolatot használni, ha a fő mentés hibás.
- A mentés exportálható és importálható JSON-fájlként.
- Az offline elszámolás legfeljebb 24 órát vesz figyelembe, és a kód ezt egyértelműen korlátozza.

A tartós mentés továbbra is böngésző-helyi tárhelyre épül. A böngészőadatok vagy a helyi tárhely törlése a fő és a helyi backup mentést is eltávolíthatja; ezért fontos a JSON export külön megőrzése.

---

## 7. UI, mobil és termékminőség

### P3 – A verziószám több helyen elavult

- A HTML `<title>` `v0.1.86`-ot ír, miközben a csomag v0.1.87.
- A Beállítások ablakban `VERZIÓ 0.1.78` szerepel.
- A `STATUS.md` főverziója v0.1.76, és régebbi rendszerleírásokat is tartalmaz.

**Hatás:** a játékos és a fejlesztő nem tudja biztosan megállapítani, melyik build fut. A státuszfájl régi kolóniás funkciókat is aktuális állapotként mutathat.

**Javasolt javítás:** egyetlen verziókonstansból készüljön a HTML-cím, a Beállítások verziószövege és a státusz/metaadat.

### P3 – A mobilos nagyítás tiltva van

A viewport meta `maximum-scale=1` és `user-scalable=no` beállítást használ. Ez megakadályozza, hogy a felhasználó szükség esetén kézzel nagyítson. A felület több helyen nagyon kicsi szövegeket használ, ezért ez hozzáférhetőségi kockázat.

**Javasolt javítás:** a pinch zoom engedélyezése; a legkisebb mobilos szövegméretek és érintési célpontok ellenőrzése 360–430 px széles eszközökön.

### P3 – A standalone HTML viszonylag nagy

A teljes HTML mérete kb. **12,83 MB**. Körülbelül 61 beágyazott adat-URI van benne (50 WebP, 8 PNG, 2 SVG és 1 MP3). Ez az offline, egyetlen fájlos terjesztést kényelmessé teszi, de a betöltési időt és a mobilmemória-használatot növelheti.

**Javasolt javítás:** a legnagyobb beágyazott képek és az audio tömörítésének felülvizsgálata, képek késleltetett dekódolása/betöltése, vagy opcionális külön offline asset-csomag. A standalone változat továbbra is megőrizhető.

### P3 – Kisebb kijelzési eltérés az áttekintőben

A Bolygó áttekintés egyik statisztikakártyája az Aetherium ikont használja, de a hajók számát írja ki „Aktív hajó” felirattal. Ez vizuálisan félrevezető. A hajószám a `state.ships` állományt összegzi, ezért a küldetésen lévő hajók hiányozhatnak a „FLOTTA” számból, miközben a birodalmi erő más számításai a bevetésen lévő hajókat is figyelembe vehetik.

---

## 8. Architektúra és jövőbeli bővíthetőség

A v0.1.87 egy önálló, kliensoldali, helyi mentést használó HTML-játék. Ez teljesen megfelelő lehet egy offline/egyjátékos stratégiai játéknak.

Ha az ASTRA FRONTIER hosszú távú célja továbbra is MMO vagy valódi többjátékos galaktikus világ, akkor a jelenlegi architektúra nem elegendő:

- nincs szerveroldali hitelesítés és játékállapot;
- nincs szerver által ellenőrzött harc- vagy gazdasági elszámolás;
- a nyersanyagok, fejlesztések és hajók helyi JavaScript-állapotból számolódnak;
- a mentés módosítható a felhasználó gépén;
- nincs közös játékos-adatbázis, eseményszinkronizálás vagy szerveroldali időzítés.

Ez **nem hiba**, ha a v0.1.87 célja egyjátékos, letölthető/önálló böngészős játék. MMO-fejlesztés előtt viszont külön backend- és hálózati architektúra-tervre lesz szükség.

---

## 9. Ellenőrzött, alapvetően rendben lévő részek

1. **JavaScript-szintaxis:** mindkét inline script `node --check` ellenőrzése sikeres.
2. **Statikus HTML-ID-k:** 53 statikus ID; duplikált azonosítót nem találtam.
3. **Függvénydeklarációk:** duplikált függvénydeklarációt nem találtam.
4. **ZIP-integritás:** a ZIP tesztje nem jelzett hibás bejegyzést.
5. **Standalone és csomagolt HTML:** a két fájl bájtról bájtra azonos; SHA-256: `e67eab03ec652123407df685ffc01ea29ec4af2496a77c3ae9a1a303bd789462`.
6. **Épület-, kutatás- és hajógyári alapképletek:** a közelmúltbeli árazási módosítások képletei a kódban egységesen jelen vannak.
7. **Offline elszámolás:** 24 órás felső korlátot használ; a kalóz-AI külön szüneteltetése összhangban van a korábbi tervezési leírással.
8. **Aetherium gyorsítás:** az aktív hajógyári tételre is kiterjed, a várakozó tétel nem gyorsítható közvetlenül.
9. **Kutatási kártyák képei:** a hat kutatás saját beágyazott háttérképet használ, a játék nem igényel külső képfájlokat a kutatási kártyákhoz.

---

## 10. Tesztelési korlátok

A következők ténylegesen elvégzett ellenőrzések:

- ZIP integritás ellenőrzése.
- A standalone HTML és a ZIP-ben található HTML bájtazonosságának ellenőrzése.
- Két inline JavaScript kódblokk szintaktikai ellenőrzése Node.js-szel.
- Statikus HTML-ID-k és JavaScript-függvénydeklarációk duplikációjának vizsgálata.
- A gazdasági, kutatási, hajógyártási, flottabevetési, harci és kampányképletek statikus elemzése.

**A következők nem történtek meg:**

- nem futott végig teljes, interaktív Chromium/Playwright teszt;
- nem történt fizikai Android-eszközön végzett teszt;
- nem történt teljes 1–30 napos automatizált játékmeneti szimuláció;
- nem teszteltem ténylegesen több száz kombinált mentésmigrációt;
- a mobilos érintéses, görgetési és navigációs viselkedés statikus kódelemzésen alapul, nem valós eszközös minősítés.

A Chromium headless indítása ebben a környezetben nem adott vissza használható DOM-eredményt, ezért böngészős működési tesztet nem állítok sikeresnek.

---

## 11. Javítási sorrend – javasolt ütemterv

### 1. stabilizációs kör – először ezeket kell javítani

1. Flottabevetések jutalmainak és újraindítási arányának újraegyensúlyozása.
2. Közös hajófoglalási rendszer a támadás, felderítés, utazás és flottabevetés között.
3. Térugrás védelme a rögzített ellenséges flották és kampánycélpontok törlése ellen.
4. Felderítőhajó tényleges megkövetelése és lefoglalása; a fekete lyuk csak az expedíciós hajót veszélyeztesse.
5. A régi kolóniarendszer teljes és mentéskompatibilis lezárása az egybolygós koncepció alapján.

### 2. harc- és fejlődéskiegyensúlyozási kör

6. Hajótest tényleges beépítése a harcba, vagy a kijelzett statisztika módosítása.
7. Arányosabb hajóveszteség és ellenség-gyengülési modell.
8. Varkas fenyegetés skálázásának átdolgozása.
9. Hajóintegritás hajónkénti kezelése, új hajók 100%-os állapottal.
10. Bolygóvédelmi egységek külön szerepének vagy egyszerűsített működésének pontosítása.
11. Hajtóműtechnológia utazási hatásának egységesítése.

### 3. mentés, mobil és kiadási minőség

12. Mentésséma részletes validálása és normalizálása.
13. Importált karakterláncok biztonságos megjelenítése.
14. `/chris1` fejlesztői parancs elkülönítése a normál játéktól.
15. Verziószámok egységesítése.
16. Mobilos nagyítás és szövegméretek ellenőrzése.
17. Képek és beágyazott audio méretoptimalizálása.
18. Fizikai Android-teszt, majd automatizált hosszú távú szimuláció.

---

## 12. Végső következtetés

A v0.1.87 **jó alap, de még nem tekinthető teljesen kiegyensúlyozott és hibabiztos kiadásnak**. A kódszintaxis és a csomagolás rendben van, a legnagyobb kockázatok a játékmeneti rendszerek közötti kapcsolatokban találhatók.

A legfontosabb sorrend: először a gazdasági exploit és a flottaműveletek állapotkezelése, utána a kampány softlockok és az egybolygós kolóniamaradványok, majd a harci modell, végül a mentésbiztonság és a mobilos finomhangolás.

**Audit eredménye:** hibák és kockázatok feltárva, javítás nem történt. A következő fejlesztési lépéshez ez a dokumentum szolgáljon javítási alapként.
