# ASTRA FRONTIER – Bolygóvédelem
## v0.1.91 működési leírás

A védelmi rendszerek Nova Prime egyetlen központi bolygójához tartoznak. Nem hoznak létre kolóniákat vagy további játékosbolygókat.

### Védelmi egységek
| Egység | Szerep | Alap gyártási idő |
|---|---|---:|
| Felszíni gépágyú | Felszíni közeli védelem | 12 perc |
| Rakétavédelmi rendszer | Rakétás elhárítás | 19 perc |
| Lézeres pontvédelmi rács | Precíziós védelem | 22 perc |
| Pajzsgenerátor | Bolygópajzs | 30 perc |
| Elfogóvadász-hangár | Automatikus légvédelem | 38 perc |
| Orbitális védelmi ágyú | Nehéz orbitális tüzérség | 50 perc |

### Állapot és sérülés
- Mind a hat védelmi típushoz külön 0–100%-os integritás tartozik.
- A kijelzett százalék az adott típus teljes állományának átlagos állapotát mutatja; ez a játékban használt csoportos modell, nem egyedi egységenkénti lista.
- A védelmi egységek sérülése arányosan csökkenti a típus tűzerejét, pajzsát és szerkezeti hozzájárulását.
- A sérült védelmi rendszerek a kalózok elleni védelmi bónuszokat is gyengítik, és az Összesített erő bolygóvédelmi részpontszáma is az állapotot tükrözi.
- A 0%-os állapotú, de meg nem semmisült védelmi egység működésképtelen, javítással állítható helyre.
- Új egységek 100%-os állapotban készülnek el; vegyes állapotú állomány esetén az új egységek a típus átlagos integritását súlyozottan javítják.

### Kalóztámadások következményei
- Győzelem esetén is előfordulhat kisebb védelmi állapotromlás; erős fölény mellett ez alacsonyabb.
- Vereség esetén a védelmi egységek jelentősebb sérülést szenvednek.
- Vereségkor egyes védelmi egységek meg is semmisülhetnek. A veszteség a vereség súlyától függő véletlen eséllyel történik. A felső korlát a teljes állomány 10%-a, súlyos vereségnél 20%-a; az arány egész egységre felfelé kerekül, és ha veszteség történik, legalább egy egység elvész.
- A kalózcsata jelentése felsorolja az elveszített védelmi egységeket, valamint az állapotromlást.

### Javítás
- A sérült védelmi típusok külön javíthatók 100%-os állapotra.
- Egyszerre egy javítási megbízás futhat; a védelmi gyártási sor ettől függetlenül használható.
- A javítás nyersanyagköltsége a hiányzó integritással és a meglévő darabszámmal arányos: a teljes állomány teljes helyreállítása az adott típus alap gyártási költségének 18%-ába kerül.
- A javítási idő a típus alap gyártási idejének, darabszámának és hiányzó integritásának 55%-os szorzata, legalább 30 másodperc.
- A javítási költséget indításkor levonja a rendszer; a javítási sor mentésbe kerül, és idővel 100%-ra állítja az adott típus megmaradt állományát.

### Gyártás, mentés és erőpont
- A védelmek saját, az építéstől/kutatástól/hajógyártástól független gyártási sort használnak.
- Egyszerre 1–20 darab rendelhető; a nyersanyagköltség indításkor levonásra kerül.
- A termelés és javítás valós időben halad, mentett időadatokkal.
- A korábbi mentések, amelyek még nem tartalmaznak védelmi integritást, minden meglévő védelmi típust automatikusan 100%-os állapottal töltenek be.
- Az elkészült és sérült védelmi egységek állapottal súlyozva számítanak bele az Összesített erő Bolygóvédelem részpontszámába.
