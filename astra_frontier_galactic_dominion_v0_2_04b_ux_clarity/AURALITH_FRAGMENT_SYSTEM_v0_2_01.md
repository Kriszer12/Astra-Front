# ASTRA FRONTIER v0.2.01 – Auralith-adattöredék és ősi technológia

## Új készlet
- Minden Auralith-archívum felderítése +1 Auralith-adattöredéket ad.
- A gyűjtemény a Raktár / Inventory képernyőn látható, 0–10 darabos kijelzővel és haladási sávval.
- A régi archívumjutalmak megmaradnak: a játékos a még hiányzó ritka modulok egyikének tervrajzát kapja; ha az összes tervrajz már megvan, +18 Aetherium jár.
- A már feloldott Auralith-rezonancia után további töredék nem halmozódik; az archívum továbbra is adja a korábbi tervrajz-/Aetherium-jutalmat.

## Ősi technológia: Auralith-rezonancia
- A 10. töredék automatikusan és véglegesen feloldja.
- Hatás: +5% flottatámadóerő és +5% pajzshozzájárulás a harci erő számításában.
- A hatás megjelenik a flottaküldés előnézetében, a tényleges harci erőben és a birodalmi erőpont flottakomponensében.
- Egyszeri feloldás, nincs külön nyersanyag- vagy időigénye a töredékeken túl.

## Mentéskompatibilitás
- A v0.2.00 és régebbi mentések változatlanul betölthetők.
- A hiányzó `auralithFragments` mező 0-ra, az `ancientTech.auralithResonance` hamisra migrálódik.
- A töredékszám 0–10 tartományra normalizálódik; 10 vagy több korábbi érték esetén a technológia feloldott állapotba kerül.
