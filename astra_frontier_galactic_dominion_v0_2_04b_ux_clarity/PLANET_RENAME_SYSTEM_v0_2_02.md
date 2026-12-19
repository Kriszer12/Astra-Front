# ASTRA FRONTIER v0.2.02 – Bolygó átnevezése

## Működés
- A Bolygói parancsnokságon külön „Bolygó átnevezése” gomb nyitja meg a nevet szerkesztő ablakot.
- Az első tényleges névváltoztatás ingyenes.
- Minden további tényleges névváltoztatás 10 Aetheriumba kerül.
- Ha a játékos a már használt nevet adja meg, nincs díj és nem fogyaszt átnevezési alkalmat.
- A tranzakció ellenőrzi az Aetherium-egyenleget, majd a névvel és a számlálóval együtt ment.
- A név 2–24 karakter hosszú lehet; betűk, számok, szóköz, pont, kötőjel és aposztróf megengedett.
- Az HTML-megjelenítés minden dinamikus névnél escape-eli a karaktereket.

## Mentéskompatibilitás
A v0.2.01 vagy régebbi mentések `NOVA PRIME` névvel és `planetRenameCount = 0` értékkel migrálódnak, így a játékos első átnevezése továbbra is ingyenes.

## Megjelenési helyek
A név dinamikus a bolygóparancsnokság, a bolygóvédelmi oldal, a kalózriasztás, valamint a bolygóvédelmi eseményjelentések felületén. A történeti szövegekben a Nova Prime eredeti név mint hivatalos történeti megnevezés továbbra is előfordulhat.
