# Forráscsomagok portoláshoz

Válassz egy forrást, és külön könyvtárba csomagold ki. Mentsd el az eredeti profilt a saját panel beállításai mellett.

| Változat | Forrás ZIP | Kód és kapcsolási alap | PlatformIO-környezet |
|---|---|---|---|
| [LIGHT-R418](LIGHT/R418/) | [Forrás ZIP](https://github.com/szupert/I-BT-Radio-/releases/download/V166-R418-LIGHT/I-BT-Radio_V166-R418-LIGHT_source.zip) | [Eredet és ellenőrzés](LIGHT/R418/#portolás) | lite4 |
| [LIGHT-R270](LIGHT/R270/) | [Forrás ZIP](source/LIGHT-R270-source.zip) | [Pillanatkép](https://github.com/szupert/I-BT-Radio-/tree/bf7573ca8235e4d2d4d3b78597cd4e6ab43356d4/source/light) | lite4 |
| [LIGHT-R216](LIGHT/R216/) | [Forrás ZIP](source/LIGHT-R216-source.zip) | [Pillanatkép](https://github.com/szupert/I-BT-Radio-/tree/87d79474d5f1bce35ae6bb57ca0974151d1cfecf/source/light) | lite4 |
| [LIGHT-R211](LIGHT/R211/) | [Forrás ZIP](source/LIGHT-R211-source.zip) | [Pillanatkép](https://github.com/szupert/I-BT-Radio-/tree/aafecb84682174926a9fa5ff0ea5cb8d3dabe043/source/light) | lite4 |
| [PRO-R176-16MB](PRO/R176-16MB/) | [Forrás ZIP](source/PRO-R176-source.zip) | [Pillanatkép](https://github.com/szupert/I-BT-Radio-/tree/aafecb84682174926a9fa5ff0ea5cb8d3dabe043/source/pro) | small16 |
| [PRO-R176-4MB](PRO/R176-4MB/) | [Forrás ZIP](source/PRO-R176-source.zip) | [Pillanatkép](https://github.com/szupert/I-BT-Radio-/tree/aafecb84682174926a9fa5ff0ea5cb8d3dabe043/source/pro) | small |
| [YB4-014](YB4/014/) | [Forrás ZIP](https://github.com/szupert/I-BT-Radio-/releases/download/V166-YB4-014/I-BT-Radio_Yellowboard_4_V166-YB4-014_source.zip) | [Kiadási forrás](https://github.com/szupert/I-BT-Radio-/releases/tag/V166-YB4-014) | lite4 |
| [8048-MENU8048C-R4](8048/MENU8048C-R4/) | [Forrás ZIP](source/8048-MENU8048C-R4-source.zip) | [Pillanatkép](https://github.com/szupert/I-BT-Radio-/tree/31af7472bddeb9046d48062d2d9207572e57b391/source/8048) | menu8048c |

A LIGHT R418 és a Yellowboard 014 forrása az adott kiadás közvetlen melléklete. Az R418 saját ellenőrzőprogramot és fordítási jegyzéket is tartalmaz.

## Átvitel másik panelre

1. Válaszd ki a tényleges ESP32-változatot, a flash méretét és a PSRAM-profilt. Azonos képátló mellett a kijelző és az érintés vezérlője is eltérhet.
2. A ZIP-hez tartozó ellenőrzőösszeget a verzió saját SHA256SUMS.txt fájlja tartalmazza. Kicsomagolás után a régi forrásoknál a SOURCE_SHA256.txt a projekt minden fájlját külön azonosítja.
3. A platformio.ini mellett ellenőrizd a függőségeket, a partíciós fájlokat, a külső szkripteket és a fordítási kapcsolókat. A forráscsomagok az eredeti projektfát őrzik. A fordító és a külső csomagtár külön szükséges lehet.
4. Külön panelprofilban állítsd be a kijelzőt, háttérvilágítást, érintést, SD-buszt, I²S-kimenetet és kezelőszerveket. Ellenőrizd a megosztott lábakat. P4-re váltáskor a hálózati társvezérlőt és a hangkodeket is illeszd.
5. Fordítás után hasonlítsd össze az alkalmazás méretét a célpartícióval. A tesztlapra írás előtt ellenőrizd a panelt, a flashkiosztást és a visszaállítási lehetőséget. A teljes flashkép, az alkalmazás és a Windows-telepítő eltérő fájltípus.

Ellenőrzés PowerShellben:

~~~powershell
Get-FileHash -Algorithm SHA256 .\letoltott-fajl.zip
~~~

Linuxon a verzió mappájában, a kiválasztott fájl letöltése után:

~~~sh
sha256sum letoltott-fajl.zip
~~~

A forrásjegyzékek fájlszintű egyezést igazolnak. A kiadási címke, a forrás pillanatképe és az alkalmazás ellenőrzőösszege külön adat. A forráscsomagokat kibontva ellenőriztük, a fordítás és a készülékpróba eredménye az eredeti változat leírásában szerepel, ahol rendelkezésre áll.

[Licenc](../LICENSE) · [Külső összetevők](../THIRD_PARTY_NOTICES.md) · [Verziók](README.md)
