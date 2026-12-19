# ASTRA FRONTIER – teljes audit utáni javítási jelentés

**Verzió:** v0.1.88  
**Kiinduló verzió:** v0.1.87  
**Módosítás:** hibajavító és egyensúlyozó kiadás  
**Alapelv:** Nova Prime az egyetlen saját bolygó; a régi mentések adatainak megőrzése elsődleges.

## 1. Gazdaság és flottaküldetések

- A repeatelhető flottabevetések jutalmai alacsony, fix kiegészítő jutalmakra változtak; nem skálázódnak aránytalanul a kivitt hajószámmal vagy a rakodótérrel.
- A feladatok ideje több perces nagyságrendű; egyszerre legfeljebb három bevetés lehet aktív, egy típusból csak egy, új indítások között 180 másodperces várakozással.
- A bányászati bevetés legalább 350 raktérkapacitást igényel, a felderítéshez VESPER/Interceptor kell, a járőrhöz harci erőkorlát tartozik.
- Az importált, ismételhető küldetések jutalma és kockázata most a játékban meghatározott értékekhez igazodik; a szerkesztett mentésből nem lehet mesterségesen nagy jutalmat vagy 0%-os kockázatot átvinni.
- A roncsmező- és fekete lyukjutalmak visszafogottabb tartományt használnak.

## 2. Flottazárolás, utazás és harc

- A custom küldetés flottája induláskor levonódik a szabad állományból, visszatéréskor csak a túlélők térnek vissza.
- A támadóexpedíció saját, elmentett flottamanifesztet és integritásértékeket használ; a hajók a harc teljes idejére foglaltak.
- A szektorutazás és objektumfelderítés külön VESPER/Interceptor hajót foglal, ezért ugyanaz a hajó nem lehet egyszerre több expedícióban.
- A fekete lyuk okozta veszteség kizárólag az expedícióban részt vevő hajót érinti.
- A flottaharci érték a támadást, pajzsot és hajótestet is figyelembe veszi.
- A harci veszteség a bevetett flottából számítódik. A kerekítés már nem veszít el automatikusan egyetlen hajót egy győztes, kis flottából; súlyosan alulmaradó flottánál továbbra is marad minimális veszteség.
- A sérülési érték visszatéréskor súlyozva egyesül a dokkban lévő hajóosztály állapotával.
- Az új hajók 100%-os állapotban készülnek el, nem öröklik a meglévő hajóosztály sérültségét.
- A hajógyár flottastatisztikájában a küldetésen, utazáson és harcban lévő egységek is szerepelnek a bevetett állományban.

## 3. Galaxis és kampány

- A térugrás a procedurális ellenségeket cseréli le, a rögzített és történethez kötött ellenséges flottákat megőrzi.
- A térugrás aktív flottaművelet alatt nem indítható.
- A Hajtóműtechnológia a szektorutazás, objektumfelderítés és támadóexpedíció idejét is csökkenti, minimum időkorláttal.
- Az objektumfelderítés az expedíció saját szektorába írja az előkerülő ellenséges flottát.

## 4. Bolygóvédelem és Varkas

- A rakétavédelem és a lézeres rács mérsékli a beérkező fenyegetés erejét.
- Az elfogóhangár a saját hajók harci kopását csökkenti.
- A pajzsgenerátor a zsákmányveszteségből véd meg.
- A védekezési bónuszok felső korlátot kaptak, így nem nőhetnek korlátlanul.
- A Varkas támadások skálázása közelebb került a Nova Prime aktuális védekezőerejéhez; a csapda/odacsalás erősebb kockázatú.

## 5. Egyetlen saját bolygó és régi mentések

- Nova Prime marad az egyetlen játékos által birtokolt bolygó. A kolónia- és bolygóközi szállítási akciók le vannak zárva, a kolónia navigációs elem rejtve marad.
- Az Asztrofizika szektorokat nyit meg, nem növeli a kolóniakapacitást.
- A Colony Ship nem építhető és nem kerül be a szabad flottába.
- A régi mentésekben lévő kolóniakészletek és vissza nem térő szállítmányok egyszeri migrációval Nova Prime készletébe kerülnek.
- A régi szállítmányokon lévő Freighter hajók visszakerülnek a hangárba.
- A régi kolóniahajókat és kolóniagyártási sort részleges erőforrás-visszatérítés váltja ki; a többletkészlethez raktárkapacitás is migrálódik.
- A régi, még nem hajót foglaló utazás/felderítés mentések a migráció során valós VESPER/Interceptor hajót foglalnak, ha elérhető.

## 6. Mentések, import és biztonság

- A mentésvalidáció a fő erőforrás-, épület-, kutatás-, hajó-, flotta-, küldetés-, gyártási, utazási, felderítési, támadóexpedíciós, szektor-, objektum-, kampány-, kalóz-AI- és jelentésadatokat is ellenőrzi.
- A hibás import nem cseréli le az aktuális állapotot.
- A régi küldetés-, utazás- és felderítési mentések flottazárolása migrációkor helyreáll.
- Az expedíciók integritástérképei csak érvényes hajóazonosítókat és 0–100 közötti véges értékeket fogadnak el; hibás számérték nem terjeszthet NaN-t a hajóállapotba.
- A jelentések, küldetésnevek, ellenség- és objektumnevek HTML-escape-elése bővült.
- A kiadási konzolból kikerült a `/chris1` erőforrás-cheat.

## 7. Felület és kiadás

- A mobil viewport nagyítható.
- A verziójelzések v0.1.88-ra frissültek.
- A kutatási háttérképek, hajóképek, kampányképek, bolygóvédelmi képek és korábbi játékfelületi elemek megmaradtak.
- A kutatási árak, épületárak, hajóárak és aetherium-gyorsítás rendszere nem lett visszavonva.

## Ellenőrzési eredmények

- **13/13 alap célzott logikai teszt sikeres:** harci erő, hajóvisszaadás, sérültségi átlag, flottajutalmak, küldetéskorlát, harci veszteségkerekítés, történeti ellenségek megtartása, bolygóvédelmi bónuszok, Hajtómű-kutatás és régi mentés migráció.
- **11/11 további célzott teszt sikeres:** tényleges bevetésindítás és hajófoglalás, küldetés visszatérése, statikus küldetés, támadóflotta és Freighter elkülönítése, szektorutazás, objektumfelderítés, fekete lyuk veszteség, manipulált küldetésjutalom visszaállítása, friss mentésvalidáció, sérült mentésséma elutasítása és a Varkas védelmi módosítók tényleges harci alkalmazása.
- Mindkét inline JavaScript blokk `node --check` szintaxisellenőrzése sikeres.
- Statikus ellenőrzés: a `/chris1` parancs nincs a kiadásban, mind a hat kutatási háttérkép beágyazva maradt, a kolónianavigáció elrejtve, Nova Prime egybolygós védelme aktív.
- A végleges ZIP integritás- és HTML-egyezés ellenőrzése sikeres.

## Ismert ellenőrzési korlátok

- Fizikai Android-eszközön nem történt teljes körű érintéses, háttérbe küldéses és hosszú futású teszt.
- A Chromium headless böngészőteszt a futtatókörnyezetben indulás után időtúllépéssel leállt, ezért teljes böngészős renderelést nem tekintünk igazoltnak.
- Többhetes, automatizált gazdasági szimuláció és minden kampányküldetés teljes végigjátszása még szükséges.
- A játék továbbra is kliensoldali, helyi mentéses egyjátékos projekt; valódi szerveroldali csalásvédelem és MMO backend nincs benne. A helyi JSON mentések tulajdonosi eszközökkel módosíthatók.
