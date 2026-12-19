# ASTRA FRONTIER – végső kiadás előtti audit

**Vizsgált verzió:** v0.1.89  
**Audit típusa:** kiadás előtti regressziós és játékmeneti ellenőrzés  
**Módosítás történt:** nem. A játékfájlok változatlanok maradtak.

## Vezetői összefoglaló

A v0.1.89 csomag statikus technikai ellenőrzése sikeres: a ZIP olvasható, a becsomagolt `index.html` bájtról bájtra egyezik az önálló HTML-fájllal, a két inline JavaScript-blokk szintaktikailag helyes, a statikus HTML-ben nincs duplikált `id`, és a fixen megadott UI-akciók mindegyikéhez van kezelőág.

A kampány adatai és eseménykezelője tesztharnessben mind a 10 küldetést és mind a 22 célkitűzést teljesíthető állapotig vitték. Egy 30 napos, friss játékállapotból futtatott tétlen gazdasági szimuláció a termelési és raktárkapacitás-korlátok működését is ellenőrizte.

**A verziót azonban még nem javaslom végleges kiadásra.** A három, a játékos számára ténylegesen elérhető flottabevetés kockázat/jutalom aránya lényegesen negatív várható értékű: sikertelenség esetén egy teljes hajó elveszhet, miközben a sikeres jutalom csak néhány nyersanyag. A böngészős és Android-eszközös teljes futtatást a tesztkörnyezet korlátai miatt nem lehetett igazolni.

## 1. Ellenőrzési terjedelem

- A v0.1.89 ZIP-csomag és az önálló HTML azonossága.
- JavaScript parserellenőrzés mindkét inline kódblokkra.
- Statikus HTML-azonosítók, mobil viewport és külső függőségek.
- UI-akciók és eseménykezelő ágak lefedettsége statikus ellenőrzéssel.
- A 10 kampányküldetés, 5 fejezet és 22 célkitűzés adatellenőrzése.
- A kampány eseménykezelőjének determinisztikus tesztharnesses végigfuttatása.
- A kezdő gazdaság 30 napos, játékidő-alapú, tétlen szimulációja.
- A flottabevetések kockázat/jutalom és javítási költség várható értékének számítása.
- A régi, nem használt küldetésdefiníciók és a ténylegesen elérhető flottamenü összehasonlítása.
- Az egybolygós Nova Prime modell és a régi kolónia-kód maradványainak ellenőrzése.

## 2. Technikai csomagellenőrzés

| Vizsgálat | Eredmény |
|---|---|
| ZIP tartalom | 31 fájl |
| ZIP integritás | Sikeres |
| ZIP-ben lévő `index.html` és önálló HTML | Bájtról bájtra azonos |
| HTML SHA-256 | `45c9ca2db563036e4c2ce220ccb425fc43151494d6dbbbe5fb5f08a77e9ff4e1` |
| Inline JavaScript parse | Mindkét blokk sikeres |
| Statikus HTML duplikált `id` | Nem találtam |
| Statikus UI-akciók | 32 fix akció, mindegyikhez található kezelőág |
| Mobil viewport | Beállítva, nagyítás engedélyezett |
| Külső JS/CSS függőség | Nem találtam; a grafikai adatok beágyazottak |

A dinamikusan előállított felületelemek további eseményeket is használnak; a fenti 32/32 a HTML-ben statikusan megtalálható akciónevekre vonatkozik. Ez nem jelent minden gombon elvégzett kézi kattintástesztet.

### Böngészős futtatás korlátja

A környezetben telepített Chromium headless indítása a játékfájllal és egy egyszerű tesztoldallal sem adott vissza DOM-kimenetet; a folyamat időtúllépéssel leállt, a napló DBus-kapcsolati hibákat jelzett. Ezért a böngészős vizuális és interakciós teszt **nem tekinthető sikeresnek vagy elvégzettnek**. Valódi Android-készüléken sem történt teszt.

## 3. Kampány és történet

| Ellenőrzés | Eredmény |
|---|---|
| Kampányküldetések | 10/10 definiálva és játszhatóként jelölve |
| Fejezetek | 5 |
| Célkitűzések | 22 |
| Hivatkozott szektorok | Mindegyik megtalálható a szektordefiníciókban |
| Cél-eseménytípusok | Mindegyikhez található eseménykezelő hívás |
| Kampány ellenségazonosítók | Mindegyik megtalálható vagy a végső főellenség előkészítésével létrejön |

A kampányesemény-harness a küldetések objektíváit a játék valódi `campaignEvent` és `campaignObjectiveMatches` logikájával szintetikus eseményekkel végigléptette. Eredmény: **10/10 küldetés, 22/22 célkitűzés, a kampány befejezett jelzője igaz lett, hiányzó célkitűzés nélkül.**

Ez az eseménykezelő és a küldetésadatok determinisztikus tesztje. Nem teljes, valódi felületen játszott kampányvégigjátszás: nem bizonyítja, hogy minden ellenség, véletlen objektum, vizuális interakció és küldetésindítás valós böngészős környezetben hibátlanul működik.

## 4. Gazdaság – 30 napos tétlen szimuláció

A szimuláció friss állapotból indult, a termelési függvényeket, raktárkapacitásokat és időléptetést használta. Nem költött nyersanyagot, nem fejlesztett épületet/kutatást, nem indított küldetést, és nem futtatott kalóztámadást. Ez tehát **tétlen termelési alapvonal**, nem aktív játékstratégia.

Kezdő óránkénti termelés:

| Fém | Kristály | Deutérium | Nettó energia |
|---:|---:|---:|---:|
| 91/óra | 37/óra | 11/óra | +77 |

Kezdő raktárkapacitások: 20 000 fém, 16 000 kristály, 12 000 deutérium.

| Időpont | Fémkészlet | Kristálykészlet | Deutériumkészlet | Aetherium |
|---|---:|---:|---:|---:|
| 1. nap | 8 684 | 4 688 | 2 164 | 138 |
| 6. nap | 19 604 | 9 128 | 3 484 | 738 |
| 7. nap | 20 000 (limit) | 10 016 | 3 748 | 858 |
| 14. nap | 20 000 | 16 000 (limit) | 5 596 | 1 698 |
| 30. nap | 20 000 | 16 000 | 9 820 | 3 618 |

**Értelmezés:** fejlesztés és költés nélkül a fémraktár a 7. nap körül, a kristályraktár a 14. nap körül megtelik. Ez nem kódhiba, hanem a kezdő tárolókapacitás és a termelés következménye. Aktív játékban az építkezés és a kutatás fogyasztja a készleteket; a raktárfejlesztés jelentőségét azonban a játék elején világosan kell kommunikálni.

## 5. Flottabevetések – kiemelt egyensúlytalanság

A ténylegesen megjelenített Flotta menüben a játékos három `FLEET_TASKS` feladat közül választ: Felderítő bevetés, Bányászati expedíció és Harci járőr. A jutalom hajómennyiségtől független fix összeg, a globális várakozás 20 perc, legfeljebb három bevetés lehet aktív, és azonos típusból egyszerre csak egy.

A jutalmak önmagukban mérsékeltek, de a sikertelenségi következményhez képest túl alacsonyak: egyetlen kudarc egy hajót teljesen elveszíthet. Az alábbi várhatóérték-számítás a sikeres jutalmat, a hajó elvesztésének esélyét és a sikeres visszatérés utáni javítás várható költségét veszi figyelembe. Nem tartalmazza a játékos időráfordításának értékét.

### Példák a legkisebb érvényes flottákra

| Bevetés és példa | Becsült kockázat | Sikeres jutalom | Várható nettó eredmény egy bevetésre |
|---|---:|---:|---:|
| 1 VESPER felderítő | 2,81% | 5 fém, 2 kristály, 1 deut. | kb. −13,9 fém, −5,9 kristály, +1 deut. |
| 1 Freighter bányász | 7,50% | 10 fém, 4 kristály, 2 deut. | kb. −341,6 fém, −167,8 kristály, −33,2 deut. |
| 1 Gunship járőr | 6,59% | 8 fém, 3 kristály, 2 deut. | kb. −495,8 fém, −270,4 kristály, −70 deut. |

A példák a következő jelenlegi szabályokból származnak:

- Sikertelenségkor egy hajót elveszít a bevetés (a feladatban kiválasztott hajótípusok közül választ a rendszer).
- A Freighter logisztikai szerepű, ezért a `selectedFleetStats()` harci erejébe nem ad támadóerőt; egyetlen Freighter bányászbevetése így a teljes 7,5%-os alap kockázatot kapja.
- Siker esetén a felderítő és bányász feladat 2%, a járőr 4% sérülést okoz; a javítás ára a hajó árának 16%-os javítási szorzójával számolódik.
- A jutalom fix: felderítő 5/2/1, bányász 10/4/2, járőr 8/3/2 (fém/kristály/deutérium).

**Következtetés:** a három aktív bevetés gazdaságilag nem vonzó; a legolcsóbb jogszerű flotta is negatív várható nettó eredményt ad. A bányászati küldetés különösen rossz: egy Freighter elvesztésének várható költsége sokszorosa a sikeres jutalomnak. Ez a legfontosabb fennmaradó játékmeneti hiba.

Javasolt későbbi megoldási irányok (itt nem kerültek alkalmazásra): a kudarc ne automatikusan teljes hajóvesztést jelentsen; inkább rakományvesztés, sérülés vagy részleges jutalom járjon, illetve a kockázat és a jutalom kerüljön közös újrasúlyozásra. A felderítés, bányászat és járőr különböző típusú kockázatokat kapjon.

### Régi, már nem használt küldetésútvonal

A forrásban továbbra is szerepel a régi `MISSIONS` tömb (survey/mining/raid), valamint a `launchMission()` és annak befejezési ága. A jelenlegi `renderFleet()` viszont kizárólag a három `FLEET_TASKS` feladatot jeleníti meg; a statikus HTML-ben nincs `data-action="launch-mission"` indítógomb. Ezért a régi 4%-os normál bányászati kockázatot nem szabad összekeverni a jelenlegi, ténylegesen használt bányászati feladat 7,5%-os kockázatával. A régi útvonal alvó kódmaradvány; később biztonságosan el kell távolítani vagy a jelenlegi rendszerbe integrálni.

## 6. Harc, flottaállapot és pontszám

A korábbi auditokkal összhangban a hajófoglalási, visszaadási és harci logikák célzott tesztjei korábban sikeresek voltak. A végső ellenőrzésben találtam egy megjelenítési/összesítési eltérést:

- `empireStrengthBreakdown()` beleszámítja a szabad hajókat, a `state.missions` hajóit és a régi szállításokat.
- Nem számítja hozzá a `state.travel`, `state.objectExpedition` és `state.attackExpedition` alatt lévő hajókat.
- A Flotta nézet ezzel szemben külön felsorolja ezeket a bevetett hajókat.

Emiatt az összesített birodalmi erőpont ideiglenesen csökkenhet, miközben egy hajó úton van vagy objektumot vizsgál. Ez nem változtatja meg közvetlenül a harc kimenetelét, de a fejlettségi kijelzés következetlensége. **Alacsony–közepes prioritású javítás.**

## 7. Mentés és egybolygós modell

A korábbi v0.1.88–v0.1.89 javítási tesztek alapján a kolóniás mentésmigráció, a küldetésadatok normalizálása, a hibás kampányhaladás kiszűrése és a biztonsági mentéses visszaállítás ellenőrzése sikeres volt.

A végső statikus ellenőrzés továbbra is ezt mutatja:

- Nova Prime az egyetlen ténylegesen használható saját bolygó.
- A régi kolóniaalapítási felület/műveletek nem aktívak; néhány régi mező, függvény és küldetésdefiníció megmaradt migrációs vagy kompatibilitási maradványként.
- Az aktív flottabevetés játékbeli korlátja három, a mentésvalidátor viszont legfeljebb húsz `missions` bejegyzést fogad el. Normál játékfolyamatban ez nem állítható elő, de kézzel módosított vagy szokatlan régi mentésnél eltérhet a mentett állapot a játék szabályától. **Alacsony prioritású invariáns-eltérés.**

A helyi, egyszemélyes HTML-játékban a mentés szerkeszthetősége önmagában nem szerveroldali csalásvédelmi kérdés; ez nem online játék és nincs szerveroldali autoritás.

## 8. Kiadásra készültség

| Terület | Állapot | Megjegyzés |
|---|---|---|
| ZIP és fájlintegritás | Zöld | Ellenőrzött |
| JavaScript szintaxis | Zöld | Két blokk sikeres |
| Statikus HTML/azonosítók | Zöld | Nincs duplikált `id` |
| UI-akciók statikus lefedettsége | Zöld | 32/32 fix akcióhoz kezelőág |
| Kampány adat- és eseménylogika | Zöld, korlátozott bizonyíték | 10/10, 22/22 tesztharness; nem teljes UI-végigjátszás |
| Tétlen 30 napos gazdaság | Sárga | Raktártelítődés számszerűsítve; aktív stratégiai szimuláció nincs |
| Flottabevetések egyensúlya | Piros | Mindhárom aktív feladat negatív várható nettó értéke példákkal igazolt |
| Birodalmi erő kijelzése | Sárga | Három típusú úton lévő flotta kimarad az összesítésből |
| Böngészős UI-futtatás | Nem igazolt | Chromium a környezetben időtúllépett |
| Android-készülékes futtatás | Nem történt | Valódi készülékteszt szükséges |

## 9. Végső döntés

**A v0.1.89 csomag technikailag konzisztens, de nem tekinthető teljesen kiadáskésznek.** A legfontosabb fennmaradó probléma a három aktív flottabevetés kockázat/jutalom aránya. A birodalmi erőpont úton lévő flottákkal kapcsolatos eltérése kisebb, a régi `MISSIONS` útvonal pedig használaton kívüli kódmaradvány.

Kiadás előtti végső teendők:

1. A három aktív flottabevetés kockázati következményeinek és jutalmainak újraegyensúlyozása.
2. A birodalmi erőpont számításának összehangolása az úton lévő flottákkal.
3. A régi, UI-ból nem elérhető `MISSIONS`/`launchMission()` útvonal eltávolítása vagy tudatos integrálása.
4. A teljes kampány és a mentés-visszaállítás tényleges böngészős tesztje.
5. Androidos kijelzőn és érintéses vezérléssel végzett ellenőrzés.

**A jelen audit nem módosította a v0.1.89 játékfájljait.**
