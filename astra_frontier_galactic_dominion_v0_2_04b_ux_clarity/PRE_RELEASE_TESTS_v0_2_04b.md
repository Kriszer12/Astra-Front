# ASTRA FRONTIER – célzott ellenőrzések v0.2.04b

## Módosítások
- Kezdő Parancsnoki protokoll: „flottaküldetés” kifejezés és egyértelmű visszatérési lépés.
- Galaktikus eseménykártya: opcionális jelzés, a fő kampánytól való függetlenség feltüntetése.
- Auralith-archívum: a tényleges jutalmakat leíró szöveg; az Adatfoszlány kampányjutalomtól elkülönülő objektumnév.
- Aetherium információ: átnevezési költségek feltüntetése.
- „Raktár / Inventory” felirat egységesítése „Raktár”-ra.

## Megőrzött rendszerek
- A gazdasági adatok, erőforrás-költségek és termelési értékek nem változtak.
- A küldetések azonosítói, feltételei, jutalmai és teljesítési logikája nem változott; kizárólag a mérföldkő szövege módosult.
- A galaktikus események előfordulása, időtartama, jutalmai és lezárása nem változott.
- Az Auralith-töredékek és kampány Adatfoszlányok adatszerkezete nem változott.
- A mentési struktúra, migráció és `/chris1` parancs változatlan.

## Ellenőrzések
- Az index.html módosításai célzott szövegcsere útján történtek; a módosított függvények és az adatstruktúrák működési részei nem változtak.
- PASS: mindkét inline JavaScript-blokk Node.js `--check` szintaxisellenőrzése.
- PASS: a rögzített HTML-elemek azonosítói egyediek. A sablonokban használt dinamikus azonosító-minták megegyeznek a v0.2.04a mintáival; új ismétlődő minta nem jelent meg.
- PASS: az `index.html` tartalmából az engedélyezett szöveg- és verziócserék visszafordítása után bájtpontosan visszaáll a v0.2.04a eredeti fájlja. Ez igazolja, hogy a játékmeneti logika és az adatszerkezet nem változott.
- PASS: ZIP CRC-integritás és a csomag összes fájljának jelenléte.
- Valós Android-eszközös interaktív tesztet ez a csomagellenőrzés nem igazol; a felhasználó készülékén történő indítás még szükséges.
