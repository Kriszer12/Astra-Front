# ASTRA FRONTIER – bolygóvédelem integritás és javítás
## v0.1.91 fejlesztési jelentés

### Elkészült funkciók
- Hat védelmi típusonként önálló, mentett 0–100%-os állapot.
- A régi v0.1.90 és korábbi mentések hiányzó állapotadatai 100%-ra migrálódnak; a meglévő darabszámok nem változnak.
- A sérülés arányosan csökkenti a védelmi tűzerőt, pajzsot, szerkezetet, a kalózvédelem típusonkénti bónuszait és a birodalmi erőpont bolygóvédelmi részét.
- Kalózgyőzelemkor 4–20% közötti állapotromlás a védelmi fölénytől függően.
- Kalózvereségkor 28–60% állapotromlás. A vereség súlyával nő az egységvesztés esélye; a megsemmisült egységek száma 10%-os, súlyos vereségnél 20%-os felső korlátú.
- A csatajelentés megjeleníti az állapotromlást és a megsemmisült védelmi egységeket.
- Védelmi típusonkénti javítási ajánlat, javítási költség, idő és indítható javítási sor.
- A javítás költsége: az egység teljes alapgyártási költségének 18%-a × darabszám × hiányzó integritás aránya.
- A javítás ideje: alap gyártási idő × darabszám × hiányzó integritás aránya × 55%, legalább 30 másodperc.
- Újonnan gyártott védelmi egységek 100%-os állapottal kerülnek az állományba; az átlagos állapot súlyozottan újraszámolódik.

### Regressziós tesztek
| Teszt | Eredmény |
|---|---|
| Sérülés hatása a támadásra, pajzsra és szerkezetre | PASS |
| Kalózgyőzelem okozta kisebb sérülés | PASS |
| Súlyos kalózvereség sérülése és lehetséges vesztesége | PASS |
| Veszteségjelentés tartalmazza a megsemmisült egységeket | PASS |
| Javítás költség levonása, sorindítás és 100%-os helyreállítás | PASS |
| Új egység integritásának súlyozott hozzáadása | PASS |
| Bolygóvédelmi UI állapotszázalékai és javítási gombjai | PASS |
| Két inline JavaScript blokk szintaktikai ellenőrzése | PASS |

### Fontos modellkorlát
Az integritás védelmi típusonként csoportos átlagot tárol, nem egyedileg követi minden egyes gépágyú vagy hangár külön életerejét. Ez a meglévő darabszámos védelmi mentésmodellhez igazodik, és megőrzi a régi mentésekkel való kompatibilitást.

### Nem elvégzett ellenőrzések
Valós Android-eszközös próbát, illetve valódi böngészős, grafikus végigjátszást ebben a körben nem sikerült igazolni. A logikai regressziós teszt a védelmi sérülésre, javításra és UI-generálásra vonatkozott.
