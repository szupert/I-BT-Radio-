# LIGHT · R418

**Tesztkiadás** · ESP32 · 4 MB flash · PSRAM nélkül · 320 × 240

Az eredeti tesztcsomag tartalmazza a partíciókat és a feltöltőeszközöket. A készülékes ellenőrzés korlátai az eredeti leírásban szerepelnek.

[Eredeti leírás](https://github.com/szupert/I-BT-Radio-/releases/tag/V166-R418-LIGHT) · [Összes verzió](../../) · [Ellenőrzőösszegek](SHA256SUMS.txt) · [Portolási adatok](manifest.json)

| Letöltés | Méret (bájt) | Fájl |
|---|---:|---|
| [Eredeti csomag](https://github.com/szupert/I-BT-Radio-/releases/download/V166-R418-LIGHT/I-BT-Radio_LIGHT_R418_TEST.zip) | 2150003 | I-BT-Radio_LIGHT_R418_TEST.zip |
| [Forrás ZIP](https://github.com/szupert/I-BT-Radio-/releases/download/V166-R418-LIGHT/I-BT-Radio_V166-R418-LIGHT_source.zip) | 6685851 | I-BT-Radio_V166-R418-LIGHT_source.zip |
| [Forrás SHA-256](https://github.com/szupert/I-BT-Radio-/releases/download/V166-R418-LIGHT/I-BT-Radio_V166-R418-LIGHT_source.zip.sha256) | 104 | I-BT-Radio_V166-R418-LIGHT_source.zip.sha256 |

## Portolás

**[A 4 MB-os LIGHT R418 forrása](https://github.com/szupert/I-BT-Radio-/releases/download/V166-R418-LIGHT/I-BT-Radio_V166-R418-LIGHT_source.zip)** · 743 projektfájl · PlatformIO: lite4

A ZIP kibontása után a projekt a `project` mappában van. A csomag saját README.md fájlja ismerteti a környezet helyi útvonalait és az SDK-javításokat. A `verify.py` Python 3.9 vagy újabb verzióval ellenőrzi a forrásjegyzéket, és a kiadási ZIP megadásával az eredeti alkalmazást is.

~~~sh
python verify.py I-BT-Radio_LIGHT_R418_TEST.zip
~~~

A kiadási jegyzék és két ellenőrző jegyzék ugyanazt a forrásrevíziót, BIN- és ELF-azonosítót rögzíti. A webfelület tömörített bájtjai is egyeznek. A firmware verziószövege a közvetlen szülőt tartalmazza. A forrás a végleges fordítási jegyzék állapotát rögzíti. Bájtazonos újrafordítást külön kell igazolni. A tesztkiadás besorolása megmarad.

- Helyi forráscommit: `39e06a06b81cfb476c1205dcbd741bb7b840eb34`
- Eredeti Git-fa: `0521fbf446b78c5186201f1baf970e46d1f2cd2e`
- A firmware-be ágyazott ELF SHA-256: `413ac03ce45a74879ff0a719c67c1caa0a142e442ee766bdab9326eb87468785`
- Forrás ZIP SHA-256: `37a43099ca197b397fdf919a6fdd3de033ec18b9227dbda7a36ed2a1efa3dbd6`

A GitHub automatikus forrásarchívuma korábbi LIGHT kódot tartalmaz. A portoláshoz a fenti, külön csatolt **I-BT-Radio_V166-R418-LIGHT_source.zip** csomagot válaszd.

[Git-címke](https://github.com/szupert/I-BT-Radio-/tree/V166-R418-LIGHT) · [A kiadás Git-revíziója](https://github.com/szupert/I-BT-Radio-/commit/155c391be75e909ca9dee1074539b28d416c30c7)

## SHA-256

Letöltött fájlok:

~~~text
1b3e46b7693402a922ec05101655a9504d87bf9dab4919a4bbcc710e36cfe1b9  I-BT-Radio_LIGHT_R418_TEST.zip
37a43099ca197b397fdf919a6fdd3de033ec18b9227dbda7a36ed2a1efa3dbd6  I-BT-Radio_V166-R418-LIGHT_source.zip
6895e9959d1846756b77cd0fa816d24b5d5c44730638034ecbe4f596fc05ebcc  I-BT-Radio_V166-R418-LIGHT_source.zip.sha256
~~~

A ZIP-ből kicsomagolható alkalmazás (3137472 bájt):

~~~text
14502a928b9ca469b3c33b51317088ee234cf4f4bbf46ad3df24b3fa85618caa  INSTALLER/VARIANTS/4MB_PSRAM_NELKUL/INSTALLER/firmware.bin
~~~

[Ellenőrzés és panelválasztás](../../PORTOLAS.md)
