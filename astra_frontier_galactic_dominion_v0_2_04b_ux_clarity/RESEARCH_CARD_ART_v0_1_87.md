# ASTRA FRONTIER v0.1.87 – Kutatási kártyák háttérgrafikái

## Változások
- Mind a hat kutatási kártya saját, témához illő háttérillusztrációt kapott: Energia-technológia, Fegyvertechnológia, Pajzstechnológia, Hajtóműtechnológia, Robotika és Asztrofizika.
- A képek sötétkék–cián színvilágúak; a kártyákon két rétegű sötét gradiens segíti a címek, leírások, költségek és gombok olvashatóságát.
- A háttérgrafikák a HTML-be ágyazott WebP adatként kerültek be, ezért a standalone HTML külön képmappák nélkül működik.
- A kutatási árak, idők, előfeltételek, kutatási sor, hatások és mentési adatok nem változtak.
- A képek kizárólag dekoratív háttérelemek; minden szöveg és interaktív vezérlő továbbra is az eredeti játékadatokból renderelődik.

## Ellenőrzés
- Mind a hat technológia saját háttérképre mutat: sikeres célzott renderpróba.
- A WebP képek beágyazva vannak; mind a hat kép dekódolható, hálózati hozzáférés nem szükséges.
- JavaScript `node --check` mindkét inline scriptre: sikeres.
- ZIP-integritás és a csomagolt `index.html` byte-pontos egyezése a standalone HTML-lel: sikeres.
- Fizikai Android-eszközön végzett teszt nem történt.
