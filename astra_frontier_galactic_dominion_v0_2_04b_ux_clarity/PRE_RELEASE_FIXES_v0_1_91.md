# ASTRA FRONTIER v0.1.91 – javítási összefoglaló

A kiadás a v0.1.90-re épül. A korábbi fájlokat és képi eszközöket megőrzi.

## Új bolygóvédelmi állapotmodell
- Hat védelmi típusonként mentett, százalékos integritás. A százalék az adott típusú állomány átlagos állapotát jelzi.
- A sérülés csökkenti a védelmi támadást, pajzsot, szerkezetet, a kalózok elleni típusbónuszokat és a birodalmi erőpontot.
- Kalózgyőzelemkor is sérülhet a bolygóvédelem; vereségkor nagyobb sérülés és véletlenszerű egységvesztés is lehetséges. A veszteség a teljes állomány 10%-áig, súlyos vereségnél 20%-áig terjedhet, egész egységre felfelé kerekítve és legalább egy veszteség lehetőségével.
- A harc utáni jelentés megmutatja a védelmi sérülést és a megsemmisült egységeket.

## Javítás
- Védelmi típusonként külön javítási gomb, költség és idő.
- Javítási költség: a teljes alap gyártási költség 18%-a × darabszám × hiányzó integritás aránya.
- Javítási idő: alap gyártási idő × darabszám × hiányzó integritás aránya × 55%, legalább 30 másodperc.
- A javítás önálló, menthető időzített sorban fut és 100%-ra állítja vissza a megmaradt állományt.
- Az újonnan legyártott egységek 100%-os állapotban kerülnek az állományba.

## Mentéskompatibilitás
A v0.1.90 és korábbi mentések védelmi integritás nélküli állományai automatikusan 100%-os állapotot kapnak; a védelmi darabszám és a többi játékrendszer változatlan marad. A javítási sor mentésbe kerül.

## Ellenőrzések
- 6 célzott játékmeneti regressziós teszt sikeres.
- Javítási sor időzített előrehaladásának külön tesztje sikeres.
- 2 inline JavaScript blokk `node --check` ellenőrzése sikeres.
- Nincs duplikált HTML-azonosító.
- A ZIP- és önálló HTML-csomag egyezését a végső csomag elkészülte után ellenőrizzük.

Valós Android-eszközös próbát ebben a körben nem végeztem.
