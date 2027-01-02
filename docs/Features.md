## Magyarországon kapható BLE-hőmérők · LIGHT R474

| Modell | Mit vehet a rádió? | Ellenőrzés |
|---|---|---|
| Xiaomi Mi Temperature and Humidity Monitor 2 (LYWSD03MMC, NUN4126GL) | Hőmérséklet és relatív páratartalom. A rádió a sugárzott BLE-nevet használja, ennek hiányában a felismert modellt. A titkosított gyári mérési csomaghoz az adott példány kulcsa szükséges. | R474, LIGHT 4 MB: a rádió a Bluetooth indításakor újraindult. A név és a két mérési érték készülékes ellenőrzése nyitott. [Magyar termékadatlap](https://mstore.hu/xiaomi-mi-temprerature-humidity-monitor-2-1473) |
| Shelly BLU H&T (SBHT-003C) | Hőmérséklet és páratartalom nyílt BTHome-adásból. | A gyártói adatmezők alapján támogatott, fizikai Shelly-próba függőben. [Adatformátum](https://shelly-api-docs.shelly.cloud/docs-ble/Devices/BLU/ht/) · [Hazai kínálat](https://defloc.hu/shelly-blu-h-t-kulteri-bluetooth-paratartalom-es-homerseklet-szenzor-fekete-szinu) |
| Shelly BLU H&T ZB (SBHT-203C) | A Bluetooth-adás hőmérséklet- és páratartalom-mezői. | Nyílt BTHome-adással jelölt a készülékes próbára. [Adatformátum](https://shelly-api-docs.shelly.cloud/docs-ble/Devices/BLU_ZB/ht_ZB/) · [Hazai kínálat](https://shellyshop.hu/products/shelly_blu_ht_zb_kulteri_para_es_homerseklet_szenzor_bluetooth_zigbee_mokka) |

## LIGHT R471 · funkciók

- **Internetrádió:** állomásválasztás, kedvencek, keresés és Wi-Fi → DAC lejátszás. A hangpuffer foglaltsága és az újratöltések száma megtekinthető.
- **Borító és VU:** állomáslogók, előadói borítók, SD-leltár és a kép helyén használható VU-mérő. Az R471 a hálózati borítófeladatot leállított webrádió mellett engedi.
- **SD és Bluetooth:** helyi zenefájlok, DAC-kimenet és Bluetooth-menü. A külső hangút működése a csatlakozó eszköztől is függ.
- **Ébresztőóra és időjárás:** lapozós óra, négy ébresztés, szundi, alvásidő, időzített óranézet és időjárásfüggő háttér.
- **Relaxáció:** hang-, fény- és kombinált programok. A külső fényhez megfelelően bekötött LED szükséges.
- **Kezelés:** képes főmenü, forgatható kijelző, állítható menübetűméret és érintéskalibrálás.

[Menütérkép](menu/README.md) · [R471 kiadási jegyzet](releases/R471-LIGHT.md)

---

## JULIUS 4″ – 052 R2 (2027. január 1.)

A JULIUS-nál a kényelmes kezelés és a folyamatos rádiózás volt most a fő szempontom. A 16 MiB flashsel szerelt, PSRAM nélküli panelen a következő javításokat próbáltam ki:

- **Fotós főmenü forgatógombbal.** A kijelölt csempe két szélén sárga jelzés látható, rövid gombnyomással megnyitható. Ha kevés a belső memória, a rádió a beépített fotós menüt használja.
- **Automatikus visszaváltás.** SD-lejátszás után nem kell külön elindítani a rádiót. A négy mért visszatérés 268–361 ms alatt sikerült.
- **Webes kezelés lejátszás közben.** Közös Wi-Fi-n a `ibtradio.local` névvel 8/8, közvetlen IP-címmel 4/4 kérés sikerült. A névfeloldás 6–14 ms, a lejátszó állapotának lekérdezése 43–52 ms volt. A kézi ellenőrzésben a 12 kéréses sorozaton kívül kétszer megszakadt a kapcsolat.
- **Távirányító tanítása.** A tanítás elindítható és megszakítható, a beolvasott kód elmenthető, a dupla hozzárendelésnél ütközést jelez. Az OK maradt Play/Stop; újratanítás és újraindítás után mind a 63 kódhely megmaradt, a fizikai gombpróba működött.
- **Stabilabb menü.** Két teljes bejáráson 55 oldal, 381/381 kirajzolt menüsor és 23/23 vezérelt lépés sikerült. Nem volt rendellenes újraindulás, DMA-túllépés vagy I²S meghajtóhiba. A hangszórón hallható folytonosságot ez a műszeres mérés önmagában nem bizonyítja.

A 052 R2 készülékes zárópróbájával befejeztem ezt a fejlesztési kört. A [panelválasztóban](../ROADMAP.md) elérhető tesztkiadás a [014-es változat](https://github.com/szupert/I-BT-Radio-/releases/tag/V166-YB4-014).

---

## Merre tovább a BIG/P4-gyel? (2026. december 31.)

A BIG-et szeretném úgy továbbfejleszteni, hogy ne csak rádió legyen. Este segítsen lelassulni és elaludni, reggel pedig lehetőleg akkor ébresszen, amikor már könnyebb felkelni. Az alábbi ötletek a következő fejlesztésekhez tartoznak, a jelenlegi letölthető firmware-ek még nem tartalmazzák őket.

- **Okosórás kapcsolat.** Pulzus, az ütések közötti időköz, légzésszám és mozgás átvétele Bluetooth-on. Elsőként a Garmin Connect IQ platformjával foglalkozom, később Samsung Galaxy Watch, Wear OS, Apple Watch, Polar és más órák is sorra kerülhetnek. Nem minden óra adja ki ugyanezeket az adatokat.
- **Biofeedback relaxáció.** Az ILUMINA fény- és hanginstalláció adta az ötletet: a rádió a szívritmus változásához igazítaná a fény és a hang intenzitását. Saját légzésvezetést, pulzusgörbét, finom fényátmeneteket és saját vagy szabadon használható hanganyagokat szeretnék hozzá.
- **Intelligens, lágy ébresztés.** Beállítható időablak az ébresztés előtt, amelyben a rádió megpróbálja felismerni, mikor vagyunk közelebb az ébredéshez. Fokozatosan erősödő fény, majd halk hang. Ha nincs megbízható adat, a rádió a beállított időpontban ébreszt.
- **Elalváshoz igazodó hang.** Az esti háttérhang fokozatosan elhalkulhat, amikor a rádió elalvást észlel. Éjszakai felébredésnél opcionálisan, halkan visszatérhet.
- **Rövid pihenő és műszakos ébresztés.** Egyszerű, ismételhető power nap program, valamint nappalos, éjszakás és váltott műszakhoz külön alvás- és ébresztési rutinok.
- **Saját légzésritmus.** Választható, kényelmes légzési ütem, és később az egyéni pulzusmintához igazítható gyakorlás.
- **Szobához igazodó hang és fény.** Opcionális környezeti érzékelőkkel a háttérhang és a fényerő finom szabályozása. A zajszintmérés nem igényel beszéd- vagy hangfelvétel tárolását.
- **Két külön ébresztési profil.** Két, önként csatlakoztatott okosóra adatai elkülöníthetők; a megfelelő személy ébresztése akár az órája rezgésével is történhet.
- **Óra nélküli használat.** Később egy érintésmentes mozgás- és légzésérzékelő is jól jöhet. Az alap ébresztő és relaxáció természetesen érzékelő nélkül is működjön.
- **Alvási szokások áttekintése.** Helyi napló, személyes visszajelzések és egyszerű lefekvési emlékeztető, amely a saját ritmusunkhoz alkalmazkodik.

A cél az, hogy a rádió alapvetően önálló, telefon és internet nélkül is használható legyen. A többféle okosóra támogatásához opcionális helyi integrációkat is szeretnék, például a Sleep as Android és a Home Assistant felé. A pulzus- és alvásadatokat a rádió csak a felhasználó engedélyével kezelné; az alvásállapot becslés, nem orvosi mérés.

Az ötlet forrásai: [ILUMINA](https://ilumina-art.com/), [Sleep as Android](https://sleep.urbandroid.org/docs/sleep/smart_wake_up.html), [Muse](https://choosemuse.com/pages/starter-guide-muse-s), [Oura](https://support.ouraring.com/hc/en-us/articles/360025445154-Bedtime-Guidance), [Timeshifter](https://www.timeshifter.com/shift-work-app).

---

## Korábbi verziók

# Funkciók és fejlesztési állapot — V166-R125 BETA

Frissítve: **2026. október 16.** Az I-BT-Radiót egy klasszikus ESP32-WROOM + PSRAM köré építem. A SMALL változatot fejlesztem; a nagy kijelzőn egyelőre a menüdemó működik.

## Ami a készüléken már működött

| Funkció | Jelenlegi állapot |
|---|---|
| Internetes rádió → külső DAC | R124 alatt két, nagyjából kétperces Budapest Rock mérés lefutott; menüvel is haladt a lejátszás. Ez rövid kontroll, nem hosszú stabilitási garancia. |
| SD → DAC | Korábbi készülékes próbákon lejátszott; R124 alatt a BT-próbák előtt is eljutott dekódolt, előrehaladó lejátszásig. |
| Telefon → BT-IN → DAC | Korábban a készüléken is működött. A jelenlegi kiadást ezen az úton még külön ellenőrzöm. |
| Menü és helyi kezelés | Érintés, rotary, rádió- és SD-lista. R90 alatt a menüváltás tiszta volt, legfeljebb 1–2 rövid villanással. R124-ben 236 menüsor kirajzolása igazolt; ez nem az összes menüfunkció végrehajtása. |
| Nagy kijelző menüdemó | ESP32-8048S070C,800×480: érintés, görgetés és visszalépés működött. Nem teljes rádióport. |

## Elkészült, de még ellenőrzöm

| Funkció | Mit tartalmaz, mi van még nyitva? |
|---|---|
| SD → BT-OUT | Korábban elindult, pufferkihagyások is voltak. R124 alatt a kapcsolódás szolgáltatásfelderítési hibánál megállt; ebből a futásból nincs BT-hangmérés. |
| R125 BT-kezelés | DAC-ra visszaesés után megszűnt a fölösleges tesztvárakozás; külön ACL-, párosítás- és A2DP-napló segít a kapcsolódási okot elkülöníteni. Hostteszt PASS, készülékes kontroll még hátravan. |
| Óra és ébresztő | Heti napok, időpont, felfutás–tartás–lefutás, hangerő és fényerő, rádió/SD-forrás, helyi „ti-ti-ti” tartalékhang. Az összes időzített helyzetet még nem próbáltam végig. |
| Időszinkron | NTP, négy szerver megadása, időzóna és nyári/téli idő szabálya. Az óra nem találja ki automatikusan a helyet; megfelelő beállítás és elérhető szerver kell. |
| Xiaomi BLE-hőmérő | LYWSD03MMC bekötés, MAC és kulcs megadása, hőmérséklet/pára. R125-ben scan és közvetlen olvasás együtt legfeljebb egyszer indulhat percenként; a ritka direkt fallback 10perces. Csak a hang- és memóriafeltételek mellett, az új ütemezés fizikai próbája még hátravan. |
| Időjárás és borítókép | Beállítások és megjelenítési út elkészült; az API-, szenzor- és forráskombinációk teljes ellenőrzése még folyamatban. |
| Egyszerű WebUI | Lejátszás és kibontott beállítások; a terhelést és a frissítések számát alacsonyan tartom. Nem cél a folyamatos böngészős lekérdezés. |
| Kijelzés | Dinamikus részek frissítése, legfeljebb20fps; terhelés és hanghiba esetén visszalassít. A20fps cél, nem minden helyzetben garantált érték. |
| Selftest és feltöltő | Menüjárás lejátszás mellett,30/60perces futtató, kapcsolati újrakeresés, naplózás. Élő COM/BOOT és valódi feltöltési százalék, csomagellenőrzés; a teljes telepítés külön megerősítéses. |

## Kikapcsolt vagy nem támogatott

- **EQ: a hangfeldolgozás teljesen kikapcsolva.** A Winamp EQ csak látvány; hangerő és balansz marad.
- **Internetes rádió/Wi-Fi-hang → Bluetooth-kimenet: tiltva.** Ez nem tiltja a WebUI-t vagy a rádió→DAC utat.
- USB-hangforrás, második ESP és teljes nagy kijelzős rádióport jelenleg nincs kész.
- BLE nem futhat a lejátszás rovására; a Service sem kerülheti meg a hardveres biztonsági határokat.

## Tervezett és hátralévő munka

1. A BT-szolgáltatásfelderítési hiba pontos elkülönítése, majd az SD-BT puffer és terhelés újramérése.
2. A korábbi hálózati heap- és BT-watchdog hiba célzott kizárása; hosszabb, megszakításokat is megőrző teszt.
3. Teljes ébresztő/szundi, időszinkronvesztés, tartalékhang és indulás közbeni leállítás készülékes ellenőrzése.
4. BLE saját érzékelőre szűrés és az új percenkénti korlát készülékes igazolása; időjárás és legfeljebb két érzékelő felületének véglegesítése.
5. Alaplapi fényérzékelő és automatikus fényerő, akkumulátormérés ellenőrzése a tényleges GPIO-k és bekötés alapján.
6. Radio Browser állomáskeresés és import.
7. Android-távirányító automatikus helyi hálózati felismeréssel, ritka kérésekkel; a többletfeladatokat a telefon végezné.
8. CPU/RAM/PSRAM további takarékos használata, a memóriahatárok csökkentése nélkül.

Minden skin előnézete nyilvános. A Winamp és a Service nyilvános marad; a többi alatt: **A tulajdonos kérésére a forráskód privát.** A régi vegyes kódcsomagokat nem teszem vissza. Korábban közzétett anyagok a Git-előzményekben megmaradhatnak.
