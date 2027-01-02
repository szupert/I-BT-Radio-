# I-BT-Radio

**[Verziók panelenként](versions/README.md) · [Forrás ZIP-ek portoláshoz](versions/PORTOLAS.md)** · [Közös roadmap és panelválasztó](ROADMAP.md)

Válassz hardvert és verziót. A táblázatban külön elérhetők a kiadások, a korábbi béta-csomagok és a hozzájuk azonosított nyilvános források. A csomag adatlapján megtalálod a panelprofilt és a fájlok SHA-256 ellenőrzőösszegét.

**[Yellowboard 4″ · 014 firmware letöltése](https://github.com/szupert/I-BT-Radio-/releases/download/V166-YB4-014/I-BT-Radio_Yellowboard_4_V166-YB4-014.zip)** · [Kiadási jegyzet és forrás](https://github.com/szupert/I-BT-Radio-/releases/tag/V166-YB4-014) · [SD-kártyacsomag](https://github.com/szupert/I-BT-Radio-/releases/download/V166-YB4-014/I-BT-Radio_SD.zip) · [SD és ARTWORK mappa](SD/)

Internetrádió, SD-lejátszó, ébresztőóra és relaxációs programok a klasszikus ESP32-WROOM-os, 320 × 240-es érintőkijelzős rádióhoz. A LIGHT kiadás 4 MB flashsel, PSRAM nélkül fut.

**[R479 kiadás letöltése](https://github.com/szupert/I-BT-Radio-/releases/tag/V166-R479-LIGHT)** · [Telepítés](docs/releases/R479-LIGHT.md) · [Funkciók](docs/Features.md) · [Hardver és bekötés](hardware/README.md)

A nyilvános ZIP meglévő, azonos partíciókiosztású R478 LIGHT rádió frissítésére szolgál. A PRO és a BIG/P4 saját firmware-t használ.

[Funkciók](#a-light-funkciói) · [Menütérkép](#menürendszer-állapottérképe) · [Kijelzőképek](#kijelző-és-programválasztás) · [Összes skin](#skinek)

## Hardverváltozatok

| Változat | Hardver és kiadás |
|---|---|
| LIGHT | Klasszikus ESP32-WROOM, 320 × 240, 4 MB flash. Az R479 PSRAM nélkül működik. A fenti ZIP meglévő R478 LIGHT frissítéséhez készült. |
| JULIUS / Yellowboard 4″ | ESP32-32E, 480 × 320, 16 MiB flash, PSRAM nélkül. [052 R2 fejlesztési állapot](#julius-4-yellowboard--052-r2) · [014-es letöltés](https://github.com/szupert/I-BT-Radio-/releases/tag/V166-YB4-014) |
| SMALL / PRO16 | ESP32-WROOM-32, 2,8″-os, 320 × 240 képpontos Yellow Board, 16 MiB flash és külső PSRAM. [Bekötés](#small--pro16-bekötés) |
| BIG P4 | A JC1060 fejlesztői csomag 1024 × 600-as érintőkijelzőt, C6 Wi-Fi-t és beépített ES8311 monó hangot használ. [Kompatibilis panel és letöltés](beta/BIG_P4_JC1060_DEV1/README.md) |

## JULIUS 4″ (Yellowboard) · 052 R2

A JULIUS az I-BT-Radio 4″-os, 480 × 320 képpontos változata, ESP32-32E-vel, 16 MiB flashsel és PSRAM nélkül. Az ST7796S kijelző, az XPT2046 érintő és a beépített monó hangkimenet maradt a hardver alapja.

**2027. január 1.** A 052 R2 készülékes zárópróbáját befejeztem. Az SD-lejátszásból a rádióra visszatérve már nem kell újra megnyomni a lejátszás gombját; a helyi webfelület lejátszás közben is működött, és az újratanított infragomb újraindítás után is megmaradt.

- Két teljes menübejárás: mindkét alkalommal 55 oldal, 381/381 menüsor és 23/23 lépés.
- Négy SD → rádió váltás: 268–361 ms alatt újra aktív hálózati lejátszás, újabb gombnyomás nélkül.
- Rádiózás közben, közös Wi-Fi-n mind a 12 kérés sikerült. Nyolcat a `ibtradio.local` névvel, négyet IP-címmel indítottam. A próbasoron kívül két kapcsolat megszakadt.
- Az OK gomb a lejátszást indítja és állítja meg. A tanító jelezte a már foglalt kódot. Újratanítás és újraindítás után mind a 63 gombhely kiosztása változatlan maradt.
- A két teljes menüpróba alatt nem történt rendellenes újraindulás, DMA-túllépés vagy I²S meghajtóhiba. A hangszórós meghallgatás ettől külön ellenőrzés.

A 052 R2 még nem tölthető le a GitHubról. A [014-es firmware](https://github.com/szupert/I-BT-Radio-/releases/tag/V166-YB4-014) és annak SD-csomagja továbbra is elérhető; az alábbi alapfunkciók már ehhez a korábbi kiadáshoz tartoznak.

- **JULIUS lejátszó.** Két PCM-jelszintmérő, előpufferelési jelzés és basszusvezérelt csőfény. A nyitókép és a fotós főmenü a belső flashben van.
- **Online adókeresés.** A csőre koppintva nyílik. Ország, stílus, név, minimális bitráta és hangformátum állítható. A találat a készüléken menthető.
- **Wi-Fi.** QWERTZ jelszóbevitel, automatikus profilmentés, valamint hálózatonkénti IP- és DNS-beállítások.
- **Időjárás és ébresztő.** Ötnapos Open-Meteo előrejelzés és helyi ébresztőhang.
- **SD-kiegészítők.** Órahátterek, skinek, katalógusfájlok és a kiadási csomag teljes `ARTWORK` mappája. A 014-eshez az SD-kártyacsomag kézzel másolható a kártya gyökerébe.

## SMALL / PRO16 bekötés

A SMALL / PRO16 a 2,8″-os ESP32-2432S028 Yellow Board 16 MiB flashsel és külső PSRAM-mal szerelt változata. A lejátszó érintőkijelzővel és forgatóenkóderrel kezelhető. A Wi-Fi-rádió és a microSD-lejátszó hangja a PCM5102A vonalkimenetén érhető el. A firmware USB-n tölthető fel.

| Egység | Jel | ESP32-láb |
| --- | --- | --- |
| PCM5102A | BCK, DIN, LRCK | GPIO22, GPIO17, GPIO27 |
| HW-040 | CLK, DT, SW | GPIO26, GPIO35, GPIO4 |
| microSD | SCK, MISO, MOSI, CS | GPIO18, GPIO19, GPIO23, GPIO5 |
| ESP-PSRAM64H | SCLK, CE# | GPIO6, GPIO16 |

Az enkóder tápja 3,3 V. A GPIO35-höz 3,3 V-os felhúzás szükséges. A PSRAM CE# felhúzója 10 kΩ. Az alaplapi RGB LED GPIO4, GPIO16 és GPIO17 ágát a bekötés előtt le kell választani. A PCM5102A modul VIN feszültségét a modul adatlapja adja meg. A DAC és az enkóder földje közös az ESP32 földjével.

[Teljes bekötés, PSRAM-lábkiosztás és panelrajzok](hardware/README.md)

## A LIGHT funkciói

| Funkció | Kezelés |
|---|---|
| Internetrádió | **Rádió** → állomáslista, kedvencek, keresés és adóváltás. A Wi-Fi-adás a DAC-ra szól. A **Hang → Hangpuffer** oldalon látod a puffer telítettségét és az újratöltéseket. |
| SD és Bluetooth | A lejátszóban válthatsz forrást. SD-ről a helyi zenelistát böngészheted. A Bluetooth-menüben elérhető az eszközkeresés, a mentett eszközök, a telefon hangjának fogadása és a Bluetooth-kimenet beállítása. |
| Hang | **Hang** → hangerő és adatfolyam, hangkimenet, hangpuffer, DSP monó/sztereó. A **Szerviz** jelgenerátorában jelalak, frekvencia és kimenet választható. |
| Borítókép és VU | Állomáslogók, előadói borítók, SD-leltár és külön borítóletöltő. Kép hiányában a VU jelenhet meg. Állítható a sávok iránya, frissítése és átlagolása. **Kijelző → Borítókép és VU**. |
| Ébresztés és óranézet | Négy ébresztés, heti napok, hangforrás, szundi, alvásidő és időzített óranézet. Az órán digitális vagy lapozós kijelzés, három méret, egyedi számjegyszín és kapcsolható kettőspont választható. |
| Időjárás | Helyhez kötött Open-Meteo időjárás és kültéri adatok. Az órához napos, felhős, esős, havas és fagyos háttér tartozik, opcionális SD-képcsomaggal. Kompatibilis BLE-hőmérővel beltéri mérés is elérhető. |
| Relaxáció | A **Relaxáció** csempe Hang, Fény és Kombinált módot nyit. Program és időtartam választható. A külső fényprogramokhoz bekötött LED szükséges. |
| Kijelző és vezérlés | Fényerő, álló vagy fekvő nézet, öt menübetűméret, animációk, puffer- és indulási jelzők. Érintéskalibrálás, forgatógomb, gombkiosztás, menübezárás és infrás kezelés megfelelő vevővel. |
| Wi-Fi | A **Wi-Fi** menüben vannak a hálózatok, a mentett kapcsolatok és a DNS-beállítások. SD- és Bluetooth-forráshoz hálózat nélküli mód is választható. |
| Tárhely és rendszer | **Tárhely és SD** → állomások és fájlok, SD-kártya, belső tárhely és memória. **Rendszer** → firmware-információ, diagnosztika és mentés. A webes kezelő mellett soros diagnosztika és naplózó selftest segíti a hibakeresést. |

## Menürendszer állapottérképe

[![Az R471 öt főmenücsempéje, a Beállítások tíz csoportja és a borítóletöltő elérési útja](hardware/MENU_MAP.jpg)](docs/menu/README.md)

[Menüpontok és kezelési útvonalak szövegesen](docs/menu/README.md)

## Kijelző és programválasztás

| Főmenü | Relaxáció | Álló programlista |
|---|---|---|
| ![LIGHT főmenü](docs/images/light-r471/main.png) | ![Hang, Fény és Kombinált](docs/images/light-r471/modes.png) | <img src="docs/images/light-r471/list.png" height="180" alt="Programlista álló kijelzőn"> |

A három előnézetet a LIGHT felületrajzolójával készítettem.

<details><summary>Óranézet, időjárási hátterek és a Borítókép és VU menü</summary>

![Borítókép és VU](docs/images/light-r418/menu-artwork-vu.png)

Óranézet és érintésvezérlés · látványtervek

<img src="docs/images/light-r418/clock-layout-concept.png" width="320" alt="Óranézet"> <img src="docs/images/light-r418/clock-touch-concept.png" width="320" alt="Óravezérlés">

Időjárási hátterek · napos, felhős, esős, havas és fagyos idő

<img src="docs/images/light-r418/weather/SUN.jpg" width="150" alt="Napos"> <img src="docs/images/light-r418/weather/CLOUD.jpg" width="150" alt="Felhős"> <img src="docs/images/light-r418/weather/RAIN.jpg" width="150" alt="Esős"> <img src="docs/images/light-r418/weather/SNOW.jpg" width="150" alt="Havas"> <img src="docs/images/light-r418/weather/FROST.jpg" width="150" alt="Fagyos"> 

</details>

## Skinek

A galériában a projekt különböző kiadásainak képernyői láthatók. A választható skinek panelenként és kiadásonként eltérnek.

A korábbi előnézetek mellett most a teljes alkalmazásforrás is elérhető a source könyvtárban.

<h3 align="center">Winamp / Classic</h3>

<table align="center">
<tr><th align="center">Betöltő</th><th align="center">Asztal · 2 mp</th><th align="center">Lejátszó</th></tr>
<tr><td align="center"><a href="skins/classic-player-320x240/boot-xp-r161.jpg"><img src="skins/classic-player-320x240/boot-xp-r161.jpg" width="260" alt="Winamp / Classic — Betöltő" /></a></td><td align="center"><a href="skins/classic-player-320x240/desktop-xp-r161.png"><img src="skins/classic-player-320x240/desktop-xp-r161.png" width="260" alt="Winamp / Classic — Asztal · 2 mp" /></a></td><td align="center"><a href="skins/classic-player-320x240/player_eq.png"><img src="skins/classic-player-320x240/player_eq.png" width="260" alt="Winamp / Classic — Lejátszó" /></a></td></tr>
</table>

<p align="center"><em>Korábbi grafikai előnézet.</em></p>



<h3 align="center">Media Player</h3>

<table align="center">
<tr><th align="center">Betöltő</th><th align="center">Asztal · 2 mp</th><th align="center">Lejátszó</th></tr>
<tr><td align="center"><a href="skins/media-player-320x240/boot-win7-r161.jpg"><img src="skins/media-player-320x240/boot-win7-r161.jpg" width="260" alt="Media Player — Betöltő" /></a></td><td align="center"><a href="skins/media-player-320x240/desktop-win7-r161.png"><img src="skins/media-player-320x240/desktop-win7-r161.png" width="260" alt="Media Player — Asztal · 2 mp" /></a></td><td align="center"><a href="skins/media-player-320x240/player.png"><img src="skins/media-player-320x240/player.png" width="260" alt="Media Player — Lejátszó" /></a></td></tr>
</table>

<p align="center"><em>Korábbi grafikai előnézet.<br>Forráskód: <a href="https://github.com/szupert/I-BT-Radio-/tree/main/skins/source">skinforrások</a>.</em></p>



<h3 align="center">Cassette</h3>

<p align="center"><img src="skins/cassette-320x213/cassette.png" width="320" alt="Cassette" /></p>

<p align="center"><em>Statikus háttér; a feliratok lejátszáskor kerülnek rá.<br>Forráskód: <a href="https://github.com/szupert/I-BT-Radio-/tree/main/skins/source">skinforrások</a>.</em></p>

<h3 align="center">Kajon-Jon-bt-vu</h3>

<p align="center"><img src="skins/kajon-vu-320x240/player_tapered_preview.png" width="320" alt="Kajon-Jon-bt-vu" /></p>

<p align="center"><em>Korábbi mutatós elrendezési terv.</em></p>

<h3 align="center">Service</h3>

<p align="center"><img src="skins/service-320x240/concept.png" width="320" alt="Service" /></p>

<p align="center"><em>R146 Service látványterv, példaértékekkel; nem készülékfotó vagy kalibrált műszer.</em></p>

<h3 align="center">Classic Wood</h3>

<p align="center"><img src="skins/classic-wood-320x240/background.png" width="320" alt="Classic Wood" /></p>

<p align="center"><em>Statikus háttér; élő feliratok nélkül.<br>Forráskód: <a href="https://github.com/szupert/I-BT-Radio-/tree/main/skins/source">skinforrások</a>.</em></p>

<h3 align="center">Vintage HiFi</h3>

<p align="center"><img src="skins/vintage-hifi-320x240/background.png" width="320" alt="Vintage HiFi" /></p>

<p align="center"><em>Statikus háttér; élő feliratok nélkül.<br>Forráskód: <a href="https://github.com/szupert/I-BT-Radio-/tree/main/skins/source">skinforrások</a>.</em></p>

<h3 align="center">Retro Neon</h3>

<p align="center"><img src="skins/retro-neon-320x240/background.png" width="320" alt="Retro Neon" /></p>

<p align="center"><em>Statikus háttér; ez a külön vintage téma.<br>Forráskód: <a href="https://github.com/szupert/I-BT-Radio-/tree/main/skins/source">skinforrások</a>.</em></p>

<h3 align="center">Neon</h3>

<p align="center"><img src="skins/neon-320x240/player.png" width="320" alt="Neon" /></p>

<p align="center"><em>Az R137 rajzolókódjával készült előnézet, példaadatokkal és szemléltető spektrummal.<br>Forráskód: <a href="https://github.com/szupert/I-BT-Radio-/tree/main/skins/source">skinforrások</a>.</em></p>

<h3 align="center">Ébresztőóra / Alarm clock</h3>

<p align="center"><img src="skins/alarm-clock-320x240/player.png" width="320" alt="Ébresztőóra / Alarm clock" /></p>

<p align="center"><em>R124 óralap-előnézet példaadatokkal, bekapcsolt fényképes háttérrel.<br>Forráskód: <a href="https://github.com/szupert/I-BT-Radio-/tree/main/skins/source">skinforrások</a>.</em></p>

<h3 align="center">Időjárás / Weather</h3>

<p align="center"><img src="skins/weather-dac-320x240/player.png" width="320" alt="Időjárás / Weather" /></p>

<p align="center"><em>R130 éjszakai előnézet példaadatokkal.<br>Forráskód: <a href="https://github.com/szupert/I-BT-Radio-/tree/main/skins/source">skinforrások</a>.</em></p>

<h3 align="center">Bluetooth IN</h3>

<p align="center"><img src="skins/bluetooth-in-320x240/concept.png" width="320" alt="Bluetooth IN" /></p>

<p align="center"><em>R146 BT-Speaker látványterv, példaadatokkal; nem készülékfotó.</em></p>

A Wi-Fi-hang → BT továbbra is tiltott, az EQ hangfeldolgozás kikapcsolt. A Winamp EQ-görbéje látványelem. A galéria nem új nyilvános firmware-kiadás.


<h3 align="center">Videoton RT 6303 S</h3>

<table align="center">
<tr><th align="center">Betöltő</th><th align="center">Lejátszó</th></tr>
<tr><td align="center"><a href="skins/videoton-rt6303s-320x240/boot.png"><img src="skins/videoton-rt6303s-320x240/boot.png" width="320" alt="Videoton RT 6303 S — Betöltő" /></a></td><td align="center"><a href="skins/videoton-rt6303s-320x240/player.png"><img src="skins/videoton-rt6303s-320x240/player.png" width="320" alt="Videoton RT 6303 S — Lejátszó" /></a></td></tr>
</table>

<p align="center"><em>RT 6303 S felület. Az előnézeten példaadatok szerepelnek.<br>Forráskód: <a href="https://github.com/szupert/I-BT-Radio-/tree/main/skins/source">skinforrások</a>.</em></p>

## További változatok

[BIG P4 / JC1060](beta/BIG_P4_JC1060_DEV1/README.md) · [Korábbi LIGHT és PRO kiadások, skingaléria és panelbekötések](KORABBI_KIADASOK_ES_SKINEK.md) · [Forrás](source/README.md) · [Licencek](THIRD_PARTY_NOTICES.md)

## Támogatás

- **Ethereum (ETH):** `0xf044db3277a1b880713e81d66b6E507F65450EE6`
- **Bitcoin (BTC):** `3KLgXnbCs1WCD3igiVErxdy2CAH7QWchLs`
- **PayPal:** `LT253250028810624563`
