# ASTRA FRONTIER – Varkas kalóz AI és Nova Prime fenyegetés
## v0.1.81 – kiegyensúlyozott veszély

### Tervezési alap
A játékosnak egyetlen központi bolygója van: Nova Prime. A kalóz AI csak ezt a központi bolygót, illetve a meglévő flottaműveleteket fenyegetheti; nem hoz létre játékoskolóniákat vagy új bolygókat.

### Véletlenszerű támadás
- Minden 3600 másodperc aktív játékidő után egyetlen támadási ellenőrzés történik.
- Az ellenőrzés 20% eséllyel indít Varkas kalóztámadást.
- Egyszerre legfeljebb egy kalóztámadás lehet folyamatban.
- Az órás ellenőrzés kimarad, ha éppen aktív kalóztámadás van.
- A támadás észlelése után 600 másodperces, azaz 10 perces érkezési idő indul.
- A Bolygóvédelem menüben megjelenik az ellenséges harci erő, a Nova Prime védelmi ereje és a visszaszámlálás.

### Erőviszonyok
A Nova Prime védelmi ereje a következőkből áll:
- A bolygón állomásozó, jelenleg elérhető harci flotta meglévő harci pontszáma.
- Megépített bolygóvédelmi egységek: tűzerő + pajzs × 0,55 + szerkezet × 0,08.

A normál kalóztámadás ellenséges ereje a játékos jelenlegi védelmi erejének 68–86%-a közé esik, legalább 180 ponttal. A csali által kiváltott támadás 90–110% közötti erővel érkezik. A támadás nem használ a játékosétól eltérő, ingyenesen generált erőforrásrendszert.

### Harc eredménye
- Győzelem: ha a Nova Prime védelmi ereje eléri vagy meghaladja a támadó harci erejét.
- Győzelemkor kisebb jutalom jár, a hajók kisebb mértékben sérülhetnek.
- Vereségkor a jelenlegi fém-, kristály-, deutérium- és Aetherium-készlet 20%-át elrabolják.
- Az energia nem tárolt nyersanyag, ezért nem része a zsákmánynak.
- Vereségkor a túlélő harci hajók állapota romlik; a teljes flotta nem semmisül meg automatikusan.
- Minden támadás eredménye bekerül a Parancsnoki napló / Jelentések közé.

### Csali
- Költség: 600 fém, 300 kristály, 120 deutérium.
- A csali 100% eséllyel vált ki kalóztámadást.
- A kalózok a csali kihelyezése után 10 perccel érkeznek.
- A csali 6 óránként egyszer használható.
- A csali által kiváltott támadás erősebb lehet, és győzelemkor nagyobb kis jutalmat ad.

### Offline védelem
- A kalózok órás ellenőrzése, a támadás visszaszámlálása és a csali újratöltési ideje szünetel, amikor a játék dokumentuma háttérben van.
- Az offline termelés és a korábbi építési/kutatási játékidő-folyamatok változatlanul működnek.
- Így a játékos nem szenvedhet el figyelmeztetés nélküli kalóztámadást távollétében.

### Mentés és kompatibilitás
- A `pirateAI` állapotmező mentésre kerül.
- Régi mentés esetén automatikusan létrejön az alapértelmezett AI-állapot.
- A már folyamatban lévő támadás és annak hátralévő ideje migráció után is megmarad.
- A játék mentési verziója és a korábbi kampány-, hajó-, épület-, kutatás- és védelmi adatok változatlanok.

### Tesztelés
- JavaScript szintaxis: sikeres.
- Óránkénti 20%-os valószínűségi ellenőrzés: sikeres célzott teszt.
- Csali garantált támadása, költsége és 6 órás cooldownja: sikeres célzott teszt.
- 10 perces visszaszámlálás: sikeres célzott teszt.
- Győzelem és jutalom: sikeres célzott teszt.
- Vereség és pontos 20%-os nyersanyagveszteség: sikeres célzott teszt.
- Offline szüneteltetés: sikeres célzott teszt.
- Üres és aktív veszélypanel renderelése: sikeres célzott teszt.
- Chromium teljes képernyőteszt: a futtatókörnyezet GPU-indítási hibája miatt nem fejeződött be.
- Fizikai Android-teszt: még szükséges.
