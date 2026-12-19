# ASTRA FRONTIER – v0.1.90 javítási és regressziós jelentés

**Alapverzió:** v0.1.89  
**Új verzió:** v0.1.90  
**Hatókör:** a végső kiadás előtti audit két nyitott játékmeneti hibája: flottabevetési kockázat/jutalom és birodalmi erőpont.

## 1. Flottabevetések újraegyensúlyozása

### Kockázat

A három aktív `FLEET_TASKS` feladat új alap-kockázata:

| Bevetés | v0.1.89 | v0.1.90 |
|---|---:|---:|
| Felderítő | 3,5% | 2,5% |
| Bányászati | 7,5% | 4,5% |
| Harci járőr | 16% | 9% |

A meglévő erőalapú csökkentés és a 2%-os alsó korlát változatlan: `max(2%, alap-kockázat − min(10%, harci erő / 2500))`. A Freighter logisztikai szerepe miatt nem ad harci erőt a bányászati bevetés kockázatcsökkentéséhez.

### Fix jutalmak

A jutalmak továbbra is függetlenek a flottamérettől, raktérkapacitástól és harci erőtől:

| Bevetés | Fém | Kristály | Deutérium |
|---|---:|---:|---:|
| Felderítő | 10 | 4 | 1 |
| Bányászati | 20 | 8 | 3 |
| Harci járőr | 16 | 6 | 2 |

A jutalom emelkedett a v0.1.89-es értékhez képest, de a bányászat marad az elsődleges termelési út. A 20 perces globális indítási várakozás, a legfeljebb 3 aktív bevetés, és az azonos típusból egyszerre egy bevetés korlátja változatlan.

Kezdő hajtóműszinten becsült alapidők: VESPER felderítés 10 perc; egy Freighter bányászata kb. 22 perc 51 másodperc; egy Gunship járőrözése kb. 18 perc 40 másodperc. A 20 perces globális várakozással számolva, típusonként külön-külön elméleti felső hozam: felderítés kb. 30/12/3, bányászat kb. 52,5/21/7,9, járőr kb. 48/18/6 nyersanyag/óra. Ezek nem összeadandó bevételek, mert minden feladat ugyanazt a globális indítási időzítőt használja. A bányászati bevetés hozzáadott fémhozama így kisebb a kezdő bánya kb. 91 fém/órás termelésénél.

### Kudarc következménye

- Siker esetén a hajók integritása nem csökken tovább.
- Kudarc esetén a rakomány/jutalom elvész.
- A hajók nem vesznek el véglegesen; sérülten térnek haza.
- Felderítő és bányász bevetésnél 2%, járőrnél 3% integritásvesztés történik kudarc esetén.
- A sikeres expedíció továbbra is kiváltja a kampány `fleet_expedition` eseményét; a kudarc nem teljesít sikeres expedíciós célkitűzést.

A Flotta felülete előre közli a játékossal a kudarc következményét. A járőrleírás is azt mutatja, hogy a nagyobb harci erő kisebb kockázatot ad, de a jutalom fix.

## 2. Birodalmi erőpont javítása

Az `empireStrengthBreakdown()` mostantól beleszámolja a szabad hajókon túl a következő lefoglalt hajókat is:

- aktív flottaküldetések (`state.missions`),
- logisztikai szállítás (`state.transports`),
- szektorutazás (`state.travel`),
- objektumfelderítés (`state.objectExpedition`),
- támadóexpedíció (`state.attackExpedition`).

A küldetések a saját mentett integritásukkal számítanak. A szabad és úton lévő azonos típusú hajók integritása súlyozott átlagot kap. A fekete lyuk által már elveszített felderítőhajó kimarad az összesítésből és a Flotta nézet bevetésben lévő hajóinak számából is.

A dokumentált erőpont képletet az `EMPIRE_STRENGTH.md` fájlban is összehangoltam a játékkóddal: pajzstechnológia +5% / szint, fegyvertechnológia +7% / szint; az integritás a harci és logisztikai hajók értékét is súlyozza.

## 3. Mentés- és kampánykompatibilitás

A mentésformátum nem változott. A már folyamatban lévő ismételhető bevetéseket a meglévő migráció/validáció továbbra is normalizálja: a rögzített jutalom a v0.1.90 szerinti értékre áll vissza, a mentett kockázat pedig az új feladatszint fölé nem emelkedhet. A kampányadatok és célkitűzés-kezelők nem módosultak.

## 4. Elvégzett célzott regressziós tesztek

| Vizsgálat | Eredmény |
|---|---:|
| Inline JavaScript parse | 2/2 sikeres |
| Feladatkockázat és fix jutalom | 3/3 feladat ellenőrizve |
| Kockázati előnézet | 2%-os minimum és erőalapú képlet egyezik |
| Sikeres expedíció | jutalom jóváírva, nulla plusz sérülés |
| Sikertelen expedíció | jutalom nem jár, 2–3% sérülés, 0 hajóvesztés |
| Kampányexpedíciós esemény | csak siker esetén aktiválódik |
| Birodalmi erő – úton lévő flották | mind az 5 flottaútvonal tesztelve |
| Integritás súlyozás | szabad és lefoglalt hajók együtt ellenőrizve |
| Végzetes fekete lyuk | elveszített felderítő nem számít bele |
| Verzió- és UI-szövegek | v0.1.90 és következményközlés ellenőrizve |

A célzott tesztfuttató determinisztikus Node.js-harness volt, a játékban használt függvények kivágott, változatlan implementációival és kontrollált állapotokkal.

## 5. Korlátok

- Valós Android-eszközön végzett teszt ebben a körben sem történt.
- A Chromium headless renderelés az előző ellenőrzésben időtúllépett; a valódi vizuális/interakciós böngészőteszt továbbra sincs igazolva.
- A korábbi v0.1.89 audit 10/10 kampányküldetés és 22/22 célkitűzés eseményharnesses ellenőrzését, valamint 30 napos tétlen gazdasági szimulációt tartalmaz. Ezeket a változatlan kampány- és termelési kódágakat most nem futtattam újra teljes egészükben.
- Az új jutalmak aktív játékstratégiára gyakorolt többhetes hatását külön szimulációban még validálni kell.

## 6. Eredmény

A két, v0.1.89-es végső auditban kiemelt kódoldali probléma javítva van: a bevetések nem okoznak automatikus végleges hajóvesztést, a jutalom és a kockázat arányosabb, és a birodalmi erőpont már a távol lévő flottákat is tartalmazza. A v0.1.90 célzott regressziós tesztjei sikeresek. Az eszközszintű böngészős és Android-validáció továbbra is nyitott kiadás előtti feladat.
