# LIGHT · R216

**Archív béta** · ESP32 · 4 MB flash · PSRAM nélkül · 320 × 240

Ez az automatikus telepítő R216-et a 4 MB-os, PSRAM nélküli profilon választja. Más memória esetén eltérő verziót telepíthet.

[Eredeti leírás](https://github.com/szupert/I-BT-Radio-/blob/31af7472bddeb9046d48062d2d9207572e57b391/beta/4MB_PSRAM_NELKUL/R216/README.md) · [Összes verzió](../../) · [Ellenőrzőösszegek](SHA256SUMS.txt) · [Portolási adatok](manifest.json)

| Letöltés | Méret (bájt) | Fájl |
|---|---:|---|
| [Windows-telepítő](https://raw.githubusercontent.com/szupert/I-BT-Radio-/31af7472bddeb9046d48062d2d9207572e57b391/beta/4MB_PSRAM_NELKUL/R216/I-BT-Radio-Auto4-Install.exe) | 28292101 | I-BT-Radio-Auto4-Install.exe |
| [Forrás ZIP](../../source/LIGHT-R216-source.zip) | 5960772 | LIGHT-R216-source.zip |

## Portolás

[Forrásfájlok](https://github.com/szupert/I-BT-Radio-/tree/87d79474d5f1bce35ae6bb57ca0974151d1cfecf/source/light) · Git-revízió: 87d79474d5f1bce35ae6bb57ca0974151d1cfecf

A ZIP project mappája a nyilvános forrás 578 fájlját tartalmazza. A fennmaradt forrásjegyzékben szereplő 578 fájl mindegyike egyezik az SHA-256 alapján. Az egyezés a forráspéldányra vonatkozik. A telepítő bájtpontos reprodukálásához külön fordítás szükséges.

Fordítás a kicsomagolt platformio.ini mappájából:

~~~sh
pio run -e lite4
~~~

## SHA-256

Letöltött fájlok:

~~~text
5a1486c2519bfba8a6d0c3a82e4adb57906cc32d78b22de533dc1ee2c1ad652a  I-BT-Radio-Auto4-Install.exe
719f0419c3ac3c424c71af8227b4a438de236b39a3bdfb6d29ddd092fffcbd60  LIGHT-R216-source.zip
~~~

[Ellenőrzés és panelválasztás](../../PORTOLAS.md)
