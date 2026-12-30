# PRO / SMALL · R176-16MB

**Archív béta** · 16MB PSRAM

Az automatikus telepítő négy különböző hardverprofilt tartalmaz. Ez a bejegyzés a fenti memóriakiosztásra vonatkozik. A telepítő azonos fájl, a benne lévő profilok eltérnek. A PRO R176 forrásfa közös fejlesztési alap. A pontos hardverkörnyezetet külön válaszd ki.

[Eredeti leírás](https://github.com/szupert/I-BT-Radio-/blob/31af7472bddeb9046d48062d2d9207572e57b391/beta/16MB_PSRAM/AUTO_20261022/README.md) · [Összes verzió](../../) · [Ellenőrzőösszegek](SHA256SUMS.txt) · [Portolási adatok](manifest.json)

| Letöltés | Méret (bájt) | Fájl |
|---|---:|---|
| [Windows-telepítő](https://raw.githubusercontent.com/szupert/I-BT-Radio-/31af7472bddeb9046d48062d2d9207572e57b391/beta/16MB_PSRAM/AUTO_20261022/I-BT-Radio-Auto4-Install.exe) | 27901892 | I-BT-Radio-Auto4-Install.exe |
| [Forrás ZIP](../../source/PRO-R176-source.zip) | 9740725 | PRO-R176-source.zip |

## Portolás

[Forrásfájlok](https://github.com/szupert/I-BT-Radio-/tree/aafecb84682174926a9fa5ff0ea5cb8d3dabe043/source/pro) · Git-revízió: aafecb84682174926a9fa5ff0ea5cb8d3dabe043

A ZIP project mappája a nyilvános forrás 550 fájlját tartalmazza. A fennmaradt forrásjegyzékben szereplő 550 fájl mindegyike egyezik az SHA-256 alapján. Az egyezés a forráspéldányra vonatkozik. A telepítő bájtpontos reprodukálásához külön fordítás szükséges.

Fordítás a kicsomagolt platformio.ini mappájából:

~~~sh
pio run -e small16
~~~

## SHA-256

Letöltött fájlok:

~~~text
98fb4ff5d7e3725452575fb6847e1640d50174b2140957fb806a87a1c10dca9e  I-BT-Radio-Auto4-Install.exe
81c21aa7b1758335823a1690bc776d37722ad371b8953f755a497124866366eb  PRO-R176-source.zip
~~~

[Ellenőrzés és panelválasztás](../../PORTOLAS.md)
