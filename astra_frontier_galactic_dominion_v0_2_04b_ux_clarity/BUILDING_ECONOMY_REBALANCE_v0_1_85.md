# ASTRA FRONTIER v0.1.85 – Épületgazdaság és fejlesztési idők

## Cél
A v0.1.84 épületrendszerének gazdasági egyensúlyozása úgy, hogy a nyersanyagárak továbbra is szintenként 1,5-szeres szorzóval növekedjenek, a fejlesztési idők jobban érzékeltessék az épületek értékét, és a Bolygóvédelmi platformnak tényleges harci hatása legyen.

## Módosított épület-alapadatok
Az árak a következő szint kiszámításához használt alapköltségek. Az aktuális ár: `ceil(alapköltség × 1,5^jelenlegi_szint)`.
Az idők másodpercben értendők; az aktuális idő: `ceil(alapidő × 1,45^jelenlegi_szint × Robotgyár/Robotika időszorzó)`.

| Épület | Fém | Kristály | Deutérium | Új alapidő |
|---|---:|---:|---:|---:|
| Fém bánya | 60 | 15 | – | 30 mp |
| Kristályfinomító | 48 | 24 | – | 32 mp |
| Deutérium-finomító | 225 | 75 | – | 45 mp |
| Napenergia-állomás | 75 | 30 | – | 15 mp (változatlan) |
| Fémraktár | 1 000 | – | – | 40 mp |
| Kristályraktár | 1 400 | 700 | – | 40 mp |
| Deutériumtartály | 900 | 300 | – | 42 mp |
| Robotgyár | 3 600 | 1 800 | – | 240 mp |
| Hajógyár | 400 | 200 | – | 36 mp |
| Kutatólabor | 200 | 400 | – | 36 mp |
| Bolygóvédelmi platform | 1 100 | 450 | 180 | 50 mp |

## Robotgyár és építési idő
- Robotgyár: szintenként +8% az építési idő osztójához.
- Robotika kutatás: szintenként +5% az építési idő osztójához.
- Közös szorzó: `1 / (1 + Robotgyár_szint × 0,08 + Robotika_kutatás_szint × 0,05)`.
- A felületen mutatott idő és az elindított fejlesztés tényleges ideje ugyanazt a közös függvényt használja.
- A robotgyár első szintje így 3 600 fém, 1 800 kristály és 4 perc alapidő, cserébe tartós globális építési bónuszt ad.

## Raktárak
- A Kristályraktár alapköltsége 800/400-ról 1 400/700-ra nőtt.
- A raktárépületek alapideje 40–42 másodpercre nőtt.
- A tárolókapacitás növekedése változatlan; régi mentésben meglévő raktárszintek nem módosulnak.

## Bolygóvédelmi platform
- Alapköltség: 1 100 fém, 450 kristály, 180 deutérium.
- Alapidő: 50 másodperc.
- Minden platformszint +5%-kal növeli a Nova Prime-on megépített bolygóvédelmi egységek tűzerejét, pajzsát és szerkezetét.
- A bónusz maximuma +50% (10. szint).
- A Bolygóvédelem menü és az épület részletei mutatják az aktuális bónuszt.

## Mentéskompatibilitás és változatlan rendszerek
- Nincs új mentési mező és nincs szükség mentésmigrációra.
- A már folyamatban lévő építési sor a mentett hátralévő idejével folytatódik; az új időszámítás csak az újonnan indított fejlesztésekre vonatkozik.
- A bányák termelése, a raktárak kapacitásnövekedése, a hajók statisztikái, hajógyártási árak és idők, kutatási költségek, küldetések és mentési formátum változatlanok.
- A változtatás nem ad hozzá új játékosbolygót vagy kolonizációs rendszert; Nova Prime marad a játékos egyetlen saját bolygója.
