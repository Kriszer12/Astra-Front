# ASTRA FRONTIER: GALACTIC DOMINION
## v0.2.00 – GALACTIC EXPLORATION UPDATE

A kiadás a v0.1.91 változatra épül. A galaxis felfedezését egységes rendszerré bővíti: új szektorprofilok, frakcióhoz kötött ellenfelek, főellenfelek, időkorlátos események, ritka tervrajzok és modulok kerültek a játékba.

## 1. Galaktikus szektorok

- A térkép 9 helyett 13 szektort tartalmaz.
- Négy új szektor: **Silent Archive (5-1)**, **Rift Crown (5-2)**, **Oblivion Veil (6-1)** és **Auralith Sanctum (6-2)**.
- Minden szektorhoz tartozik nyersanyag-specialitás, veszélyességi szint, helyi frakció és rövid háttértörténet.
- Az új szektorok az asztrofizikai kutatási szinthez kapcsolódó feloldási rendet követik.
- A térképen az új célpontok, útvonalak, utazási pozíciók és célpontadatlapok is megjelennek.
- **Nova Prime marad az egyetlen játékos által birtokolt bolygó.** Az új szektorok nem kolóniák.

## 2. Dinamikus galaktikus események

Egyszerre egy globális, időkorlátos esemény lehet aktív.

- Új játékban az első jelzés 20 perc után érkezhet.
- A jelzés 45 percig marad aktív.
- Sikeres befejezés után 4 óra, lejárat után 6 óra a következő eseményig.
- Eseménytípusok: segélykérés, ritka nyersanyagraktár, Auralith archívumjel.
- Az eseménykártya mutatja a cél-szektort és a hátralévő időt, a gomb pedig a szektor megnyitását vagy kijelölését teszi lehetővé.
- A segélykérés lehet mentőakció vagy kalózcsapda. A csapdához kötött ellenség legyőzése zárja le az eseményt.
- Az eseményhez tartozó radarobjektum a térugrás új radarmezőjének létrehozásakor is megmarad.
- A cache és a distress-mentés eredménye begyűjthető ronccsá válhat; a mentés az eredeti objektumtípust is megőrzi, így a már teljesített felfedezés nem jelenik meg újra végtelenül.

## 3. Frakcióspecifikus ellenfelek és főellenfelek

- A procedurális kalóz- és anomália-rajok neve, frakciója és hajóösszetételének megnevezése a szektorhoz igazodik.
- Az ellenséges alap-erő a szektor szintjével növekszik: normál/elit rajoknál szintenként 10%-os, anomáliából előtörő rajoknál szintenként 9%-os fokozóval számol a képlet az első szint fölött.
- Egyedi főellenfelek jelentek meg a Ceres Belt, Titan Graveyard, Void Citadel, Rift Crown és Auralith Sanctum szektorokban. Az Abyssal Edge kampány-főellenfele megmaradt.
- A főellenfelek állapota menthető; legyőzött főellenfél nem éled újra pusztán attól, hogy a játékos újranyitja a szektor térképét.
- A főellenfelek külön tervrajjutitalmat adnak. Ismétlődő tervrajj esetén Aetherium jár helyette.

## 4. Ritka modulok és tervrajzok

Négy modul és négy hozzá tartozó tervrajz került a játékba:

| Modul | Hatás |
|---|---|
| Auralith célzórács | +8% flottatámadás |
| Fázispajzs-tekercs | +8% pajzshozzájárulás a harci értékhez |
| Kvantum hajtóműmag | 8%-kal rövidebb galaktikus szektorutazás |
| Roncsfeldolgozó mátrix | +12% roncs- és eseményraktár-jutalom |

- A tervrajz a főellenfelekből vagy az ősi relikviákból szerezhető meg.
- A tervrajz önmagában nem adja oda a modult: a játékosnak nyersanyagért le kell gyártania.
- Egyszerre legfeljebb két modul lehet felszerelve.
- A támadás- és pajzsbónusz a tényleges flottaharci számításban és az összesített birodalmi erőpontban is érvényesül.
- A kvantum hajtómű a tényleges `travelDuration()` képletben csökkenti a galaktikus szektorutazást; az alap 60 másodperces út modul nélkül változatlan.
- A roncsfeldolgozó bónusz a roncsok és szektor-raktárak jutalmára érvényes.

## 5. Mentés és kompatibilitás

- A v0.1.91 és korábbi mentések új játékmezői biztonságos alapértékeket kapnak: üres tervrajz-/modullista, nincs aktív galaktikus esemény, 20 perces kezdeti esemény-időzítő.
- A korábbi szektorobjektumok és ellenséges flották megmaradnak.
- A szektorobjektum-migráció csak a hiányzó felfedezéstípusokat egészíti ki; a már átvizsgált cache és mentett konvoj eredeti típusa megakadályozza a végtelen újraszaporodást.
- A legyőzött főellenfelek állapota megmarad.
- Az aktív eseményhez tartozó radarobjektum térugráskor is megmarad.
- A korábbi kampányküldetések és kampánycélok definíciója változatlan.
- A bolygóvédelmi egységek és azok sérülés-/javítási rendszere változatlanul megmarad.

## Kiadási megjegyzés

A v0.2.00 a meglévő egyjátékos, helyi mentéses játék bővítése; nem MMO backend és nem többbolygós kolónia-rendszer. A következő cél a teljes böngészős és Androidos játékmeneti validáció.
