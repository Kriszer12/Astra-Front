# ASTRA FRONTIER v0.2.04 – egybolygós rendszer és Adatfoszlány

## Döntések és hatókör

A v0.2.04 a v0.2.03 alapra épül, és kizárólag az alábbi, kért változtatásokat tartalmazza:

1. A parancskonzol érintetlen marad, későbbi kuponkódok kialakítására.
2. A flottaküldetések rendszere érintetlen marad.
3. Az aktív kolóniarendszer eltávolításra kerül. Nova Prime az egyetlen saját bolygó.
4. A kampány történeti gyűjthető elemének neve „Adatfoszlány”.

## Eltávolított aktív elemek

- Kolónia- és bolygóprofilok, valamint a hozzájuk tartozó felületi elemek.
- Kolóniaalapítási folyamat és hajógyári kolonizáló hajó.
- Kolóniafejlesztés, kolónia-modulok és kolónia-kutatási bónusz.
- Bolygóközi szállítási kezelőfelület és aktív szállítási időzítők.
- Kolónia-nézet és a hozzá tartozó elavult UI-/CSS-kód.
- A már nem használt kolonizálóhajó-képállomány.

## Régi mentések kezelése

Az egyszeri migrációs útvonal megmaradt a régi mentésekhez. Ha a mentés még nem esett át az egybolygós átálláson:

- A régi kolóniák nyersanyagkészlete Nova Prime készletéhez adódik.
- A vissza nem érkezett szállítmány rakománya átkerül Nova Prime-ra.
- A szállítmányokhoz tartozó Freighter hajók visszakerülnek a játékos flottájába.
- A már megépített kolonizáló hajók részleges nyersanyag-visszatérítést kapnak.
- A sorban álló kolonizáló hajógyártás törlődik, részleges költség-visszatérítéssel.
- A Nova Prime raktárszintjei az örökölt nyersanyagkészlet megtartásához igazodnak.
- A régi kolónia- és szállítási mezők az átalakítás után törlődnek.

A migrációs kód kizárólag a régi mentések kompatibilitását szolgálja; az új játékban nem marad aktív kolóniarendszer. A migráció idempotens: ismételt mentésbetöltéskor nem adja jóvá újra a korábbi készleteket.

## Elnevezés

- Kampánytörténeti gyűjthető: „Adatfoszlány”.
- Korábbi mentésekben tárolt „Auralith adattöredék I/II” kampányjutalom automatikusan „Adatfoszlány I/II” névre migrálódik.
- A külön 10 darabos ritka erőforrás továbbra is „Auralith-töredék”; az Auralith-rezonancia feloldásának szabálya nem változik.

## Szándékosan változatlan rendszerek

- Parancskonzol és Jelentések felület.
- Flottaküldetések feladattípusai, jutalmai, kockázatai, indítása és lezárása.
- Kampánycélok és kampányküldetések menete, a gyűjthető történeti elemek elnevezésén kívül.
- Gazdaság, kutatás, hajógyár (a kolonizáló hajó kivételével), galaxis, expedíciók, harc, bolygóvédelem, Auralith-töredék készlet, bolygó- és parancsnoknév.

## Kiadás

**ASTRA FRONTIER v0.2.04 – SINGLE HOMEWORLD UPDATE**
