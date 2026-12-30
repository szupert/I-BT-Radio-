# Yellowboard 4″ · 014

**Tesztkiadás** · ESP32 · 16 MB flash · PSRAM nélkül · 480 × 320

Saját 4″-os panelprofil, fejlesztői forrás és külön SD-csomag. A telepítési címeket a csomag saját partíciós leírása adja meg.

[Eredeti leírás](https://github.com/szupert/I-BT-Radio-/releases/tag/V166-YB4-014) · [Összes verzió](../../) · [Ellenőrzőösszegek](SHA256SUMS.txt) · [Portolási adatok](manifest.json)

| Letöltés | Méret (bájt) | Fájl |
|---|---:|---|
| [SD-csomag](https://github.com/szupert/I-BT-Radio-/releases/download/V166-YB4-014/I-BT-Radio_SD.zip) | 2407020 | I-BT-Radio_SD.zip |
| [Eredeti csomag](https://github.com/szupert/I-BT-Radio-/releases/download/V166-YB4-014/I-BT-Radio_Yellowboard_4_V166-YB4-014.zip) | 2572799 | I-BT-Radio_Yellowboard_4_V166-YB4-014.zip |
| [Forrás ZIP](https://github.com/szupert/I-BT-Radio-/releases/download/V166-YB4-014/I-BT-Radio_Yellowboard_4_V166-YB4-014_source.zip) | 7341282 | I-BT-Radio_Yellowboard_4_V166-YB4-014_source.zip |

## Portolás

A 014-hez mellékelt eredeti forráscsomag tartalmazza a panelhez való beállításokat, a partíciókat és a saját kijelzőkezelést.

Fordítás a kicsomagolt platformio.ini mappájából:

~~~sh
pio run -e lite4
~~~

[Git-címke](https://github.com/szupert/I-BT-Radio-/tree/V166-YB4-014) · [A kiadás Git-revíziója](https://github.com/szupert/I-BT-Radio-/commit/98977c5632de92c181a838da7e675ee7453fed14)

## SHA-256

Letöltött fájlok:

~~~text
f0d7b1faeefab70b5d1d79c261c49d64490d4d79d8db7eb70b4cf41b338fb1ff  I-BT-Radio_SD.zip
28ece7b08729911c4d5c03e8fbb0c75c0ec44eedc3eb73f6b6da604b5048f460  I-BT-Radio_Yellowboard_4_V166-YB4-014.zip
51dbc1458e04d604205efce85689d701f786ba0dfeb673284134a2c7295d933f  I-BT-Radio_Yellowboard_4_V166-YB4-014_source.zip
~~~

A ZIP-ből kicsomagolható alkalmazás (4303888 bájt):

~~~text
1bdd1d6f24ab13a2abc87bcf8939839b89dce09f50e7fccf244c05686b1d5443  firmware.bin
~~~

[Ellenőrzés és panelválasztás](../../PORTOLAS.md)
