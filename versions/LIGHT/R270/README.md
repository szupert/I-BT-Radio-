# LIGHT · R270

**Archív béta** · ESP32 · 4 MB flash · PSRAM nélkül · 320 × 240

Ez az automatikus telepítő R270-et a 4 MB-os, PSRAM nélküli profilon választja. Más memória esetén eltérő verziót telepíthet.

[Eredeti leírás](https://github.com/szupert/I-BT-Radio-/blob/31af7472bddeb9046d48062d2d9207572e57b391/beta/4MB_PSRAM_NELKUL/R270/README.md) · [Összes verzió](../../) · [Ellenőrzőösszegek](SHA256SUMS.txt) · [Portolási adatok](manifest.json)

| Letöltés | Méret (bájt) | Fájl |
|---|---:|---|
| [Windows-telepítő](https://raw.githubusercontent.com/szupert/I-BT-Radio-/31af7472bddeb9046d48062d2d9207572e57b391/beta/4MB_PSRAM_NELKUL/R270/I-BT-Radio-Auto4-Install.exe) | 28274332 | I-BT-Radio-Auto4-Install.exe |
| [Forrás ZIP](../../source/LIGHT-R270-source.zip) | 6296995 | LIGHT-R270-source.zip |

## Portolás

[Forrásfájlok](https://github.com/szupert/I-BT-Radio-/tree/bf7573ca8235e4d2d4d3b78597cd4e6ab43356d4/source/light) · Git-revízió: bf7573ca8235e4d2d4d3b78597cd4e6ab43356d4

A ZIP project mappája a nyilvános forrás 644 fájlját tartalmazza. A fennmaradt forrásjegyzékben szereplő 644 fájl mindegyike egyezik az SHA-256 alapján. Az egyezés a forráspéldányra vonatkozik. A telepítő bájtpontos reprodukálásához külön fordítás szükséges.

Fordítás a kicsomagolt platformio.ini mappájából:

~~~sh
pio run -e lite4
~~~

## SHA-256

Letöltött fájlok:

~~~text
ab6d4b30e0f03694f568adc9e291d556d46eda8470d44cb5a4283ccf305fb7f4  I-BT-Radio-Auto4-Install.exe
696efc428bd881f6c22ceda22c88aeaa9cf8758dc6dafcadd6d9b6beb359178b  LIGHT-R270-source.zip
~~~

[Ellenőrzés és panelválasztás](../../PORTOLAS.md)
