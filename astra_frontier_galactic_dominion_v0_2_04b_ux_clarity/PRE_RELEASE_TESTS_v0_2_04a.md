# ASTRA FRONTIER – célzott ellenőrzések v0.2.04a

## Módosítás
- A `/chris1` fejlesztői parancs visszaállítása a v0.2.04 eredeti `index.html` fájljában.
- +10 000 fém, +10 000 kristály, +10 000 deutérium és +10 000 Aetherium jóváírása.
- A jóváírás tiszteletben tartja a mentési migrációban és a normál gazdaságban használt tárolási korlátokat.
- Az energia nettó/óra termelési mutató; nem készlet, ezért nem kap közvetlen jóváírást.

## Ellenőrzések
- A fejlesztői parancs kizárólag pontos `/chris1` bemenetre fut le (kis-/nagybetűtől függetlenül).
- A parancs a négy tárolható erőforrás készletét növeli, és raktárkorlát esetén a tényleges jóváírást jelzi.
- Az állapot mentése a meglévő `saveState()` függvénnyel történik.
- Az erőforrássáv `renderResources()` hívással frissül.
- A tranzakció sikeres/korlátozott eredménye a konzolban és a parancsnoki naplóban megjelenik.
- A v0.2.04 eredeti fájlstruktúrája és egyetlen HTML-fájlra épülő indítása változatlan.

## Korlátok
- A JavaScript szintaxis- és célzott logikai tesztjei automatizáltan futnak.
- Valós Android-eszközös interaktív tesztet ez a csomagellenőrzés nem igazol.

## Automatizáltan megismételt célteszt
- PASS: a v0.2.04 képernyőképen látható készletértékekkel (fém 3 346; kristály 1 418; deutérium 1 005; Aetherium 16) a parancs rendre 13 346; 11 418; 11 005; 10 016 értéket eredményez.
- PASS: a `saveState()`, `renderResources()` és `renderReports()` meghívása megtörténik.
- PASS: ismeretlen parancs nem módosítja a készleteket, és hibajelzést ad.
- PASS: mindkét inline JavaScript-blokk `node --check` szintaxisellenőrzése sikeres.
