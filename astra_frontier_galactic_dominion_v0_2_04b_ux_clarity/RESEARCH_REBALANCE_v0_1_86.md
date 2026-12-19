# ASTRA FRONTIER v0.1.86 – Kutatási rendszer egyensúlyozása

## Cél
A kutatási rendszer kezdő szintjei ne legyenek néhány másodperc alatt megszerezhetők, a fejlesztési árak legyenek összhangban a v0.1.85 épületgazdaságával és a v0.1.84 hajógyárával. A magasabb szintek meglévő 1,65-ös költség- és időszorzója változatlan.

## Új alapárak és alapidők
Az aktuális szint költsége: `ceil(alapköltség × 1,65^jelenlegi_szint)`.
Az alapidő másodpercben értendő. A labor szintenként 12%-os időosztó-bónuszt ad: `ceil(alapidő × 1,65^jelenlegi_szint / (1 + labor_szint × 0,12))`. A korábbi mentések esetleges kutatási előőrseinek időbónusza megmarad, és az előnézet ugyanazt a közös időfüggvényt használja, mint a kutatás indítása.

| Kutatás | Fém | Kristály | Deutérium | Alapidő |
|---|---:|---:|---:|---:|
| Energia-technológia | 500 | 900 | 300 | 2:00 |
| Fegyvertechnológia | 700 | 500 | 250 | 2:30 |
| Pajzstechnológia | 550 | 800 | 350 | 2:30 |
| Hajtóműtechnológia | 800 | 450 | 450 | 3:00 |
| Robotika | 1 200 | 700 | 250 | 3:30 |
| Asztrofizika | 1 400 | 1 800 | 1 000 | 4:00 |

A hat kutatás első szintjének összesített költsége: 5 150 fém, 5 150 kristály és 2 600 deutérium. 1. szintű Kutatólaborral, egyéb örökölt időbónusz nélkül az első szintek idői: 1:48, 2:14, 2:14, 2:41, 3:08 és 3:35; egymás után összesen 15:40.

## Technológiai hatások
- **Energia-technológia:** szintenként +8% energiatermelés, +1,5% kristálytermelés és +1% deutériumtermelés; a meglévő képlet változatlan.
- **Fegyvertechnológia:** szintenként +7% a harci hajók támadóerejére. A bónusz csak a fegyver/támadás komponensre hat, a pajzsértékre nem.
- **Pajzstechnológia:** szintenként +5% tényleges pajzskapacitás a harci hajóknál és a Nova Prime védelmi egységeinél. A flotta- és bolygóvédelmi harci erő ugyanazt a pajzsszámítást használja.
- **Hajtóműtechnológia:** szintenként +8% utazási/műveleti sebességnek megfelelő időcsökkentés; a meglévő képlet változatlan.
- **Robotika:** szintenként +3% az építési idő osztójához és +1% fémtermelés. A korábbi +5%-os építési kutatási bónusz, illetve +2%-os fémtermelési bónusz mérséklődött.
- **Asztrofizika:** távolabbi, magasabb szintű galaktikus szektorokat nyit meg. Nem növeli a kolóniakapacitást; a szektor-hozzáférés marad a funkciója.

## Egységes kutatási idő
A kutatási kártyán megjelenő előnézet és az indításkor eltárolt idő most ugyanazt a `researchDuration()` függvényt használja. A Kutatólabor 12%-os/szint időbónusza és a régi mentésben esetleg már meglévő kutatási előőrs-bónusz is ugyanúgy számít mindkét helyen. A már folyamatban lévő kutatás mentett hátralévő ideje nem változik.

## Mentéskompatibilitás
- Nincs új mentési mező és nincs mentésformátum-váltás.
- A folyamatban lévő kutatási sorok hátralévő ideje változatlan marad.
- A már megszerzett technológiai szintek nem változnak; az új költségek és idők a következő, újonnan indított kutatásra érvényesek.
- A hajók, épületek, kampányok, flottaműveletek, Aetherium-gyorsítás és mentés/export/import rendszere változatlan.

## Tesztelés
- Inline JavaScript szintaktikai ellenőrzése: sikeres.
- Hat kutatás alapárai, összesített költségei és 1,65-ös magasabb szintű skálázása: sikeres.
- 1. szintű Kutatólabor melletti hat kutatási idő és az időfüggvény: sikeres.
- Fegyvertechnológia csak a támadási komponenst erősíti: sikeres célzott képletteszt.
- Pajzstechnológia hajó- és bolygóvédelmi pajzsra is hat: sikeres célzott képletteszt.
- Robotika 3%-os kutatási időbónusza és 1%-os fémtermelési bónusza: forrás- és képletteszt sikeres.
- Asztrofizika nem növeli a kolóniakapacitást: sikeres.
- ZIP integritás és a csomagolt `index.html` byte-pontos egyezése a standalone HTML-lel: sikeres.
- Fizikai Android-eszközön végzett teszt: nem történt meg.
