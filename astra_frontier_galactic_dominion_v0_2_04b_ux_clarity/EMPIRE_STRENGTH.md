# ASTRA FRONTIER – Összesített erő számítása

A „Összesített erő” egy pillanatnyi, összehasonlító birodalmi mutató. Nem azonos a harci erővel: a katonai kapacitást és a tartós gazdasági/technológiai fejlettséget együtt jelzi.

## Összetevők

### Flotta
A harci hajók egyedi hozzájárulása: `(tűzerő × (1 + 0,07 × fegyverszint + modul-támadásbónusz) + pajzs × (1 + 0,05 × pajzsszint + modul-pajzsbónusz) × 0,38) × hajóállapot százalékban`.

A Freighter logisztikai hozzájárulása hajónként `(18 + raktér / 100) × hajóállapot`; az integritás a harci és logisztikai hajók pontszámát is súlyozza. A szabad hajók mellett beleszámítanak az aktív flottaküldetések, a szektorutazás, az objektumfelderítés, a támadóexpedíció és az esetleges szállítás alatt álló hajók is. A küldetések a saját mentett integritásukat viszik tovább. A már elveszített hajó nem számít bele. A végeredmény egész erőpontra kerekül.

### Épületek
Minden épületszint az alábbi pontértéket adja:

| Épület | Pont / szint |
|---|---:|
| Fém bánya | 22 |
| Kristályfinomító | 22 |
| Deutérium-finomító | 24 |
| Napenergia-állomás | 18 |
| Fémraktár | 8 |
| Kristályraktár | 8 |
| Deutériumtartály | 8 |
| Robotgyár | 28 |
| Hajógyár | 30 |
| Kutatólabor | 32 |
| Bolygóvédelmi platform | 55 |

### Kutatás
Minden technológiaszint az alábbi pontértéket adja:

| Technológia | Pont / szint |
|---|---:|
| Energia-technológia | 30 |
| Fegyvertechnológia | 45 |
| Pajzstechnológia | 45 |
| Hajtóműtechnológia | 35 |
| Robotika | 40 |
| Asztrofizika | 50 |

### Egybolygós modell
Nova Prime az egyetlen játékos által birtokolt bolygó. A régi kolónia- és Colony Ship pontozási maradványok nem adnak külön bolygóerőt.

## Mit nem tartalmaz?
A nyersanyagkészletet, az energiatermelési egyenleget és a még el nem készült építési/kutatási/hajógyártási sorokat nem számítja be. Így a mutató a már meglévő vagy működésben lévő kapacitást tükrözi, és nem ugrál a készletek rövid távú változásával.

A súlyok a játék jelenlegi kiegyensúlyozási értékei. Később, amikor új épületek, kutatások, hajók vagy új gazdasági/hajórendszerek kerülnek be, a pontrendszert egységesen bővíteni és újratesztelni kell.


## v0.1.79 – Bolygóvédelem
A Nova Prime-on elkészült védelmi egységek védelmi pontértékükkel növelik az Összesített erőt. A védelem nem hoz létre további játékosbolygókat.

## v0.1.90 – úton lévő flották
A birodalmi erőpont a szektorutazásra, objektumfelderítésre, támadásra, aktív flottaküldetésre és logisztikai szállításra lefoglalt hajókat is tartalmazza. A rendszer a küldetés pillanatában elmentett hajóintegritással számol; a fekete lyuk által már elveszített felderítőhajó kimarad az összesítésből.


## v0.1.91 – sérült bolygóvédelem
A bolygóvédelmi egységek pontszáma a darabszám és az adott védelmi típus átlagos integritásának szorzatával súlyozott. A javítás 100%-ra állítja vissza a megmaradt állományt; a megsemmisült egység csak újragyártással pótolható.


## v0.2.00 – galaktikus modulok
A felszerelt **Auralith célzórács** (+8% támadás) és **Fázispajzs-tekercs** (+8% pajzshozzájárulás) közvetlenül módosítja a flottaharci értéket, ezért az Összesített erő flottakomponensében is megjelenik. A **Kvantum hajtóműmag** az utazási időt, a **Roncsfeldolgozó mátrix** a roncs- és eseményraktár-jutalmat befolyásolja; ezek nem növelik közvetlenül a harci erőpontot. Egyszerre legfeljebb két modul szerelhető fel.
