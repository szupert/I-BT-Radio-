# I-BT-Radio · panelválasztó és verziók

A kijelző mérete mellett a panel típusát, a flash méretét és a PSRAM meglétét is ellenőrizd. Az alábbi táblázat az egyes panelek verziójegyzékének első csomagjához vezet. A korábbi változatokat a [teljes verziólistában](versions/README.md) találod.

| Panel | Hardver | Csomag | Státusz |
|---|---|---|---|
| LIGHT | ESP32 · 4 MB flash · PSRAM nélkül · 320 × 240 | [R479](versions/LIGHT/R479/) | Kiadás |
| 16 MB, PSRAM nélkül | 16MB PSRAM NELKUL | [R189](versions/LIGHT16/R189/) | Archív béta |
| PRO / SMALL | 16MB PSRAM | [R176-16MB](versions/PRO/R176-16MB/) | Archív béta |
| JULIUS 4″ | ESP32 · 16 MB flash · PSRAM nélkül · 480 × 320 | [014](versions/YB4/014/) | Tesztkiadás |
| BIG P4 | ESP32-P4 · JC1060 · 16 MB flash | [DEV1](versions/BIG/DEV1/) | Archív béta |
| 8048 | ESP32-S3 · 16 MB flash · 8 MB PSRAM · 800 × 480 · kapacitív érintés | [MENU8048C-R4](versions/8048/MENU8048C-R4/) | Archív béta |
| ESP32 telepítő | Windows x64 · az eredeti telepítő panelazonosítása szerint | [R356](versions/ESP32/R356/) | Archív béta |

## JULIUS 4″ · letöltés és mérési eredmény

A [014-es tesztkiadás](versions/YB4/014/README.md) adatlapján van az alkalmazás, az SD-csomag és a hozzá tartozó forrás. Letöltés után a [SHA-256 jegyzékkel](versions/YB4/014/SHA256SUMS.txt) ellenőrizheted a fájlokat. A 014-es `firmware.bin` azonosítója:

```text
1bdd1d6f24ab13a2abc87bcf8939839b89dce09f50e7fccf244c05686b1d5443
```

A [JULIUS készülékpróbájának](docs/Features.md#julius-4--052-r2-2027-január-1) eredményei a 052 R2-re vonatkoznak. A 014-es csomag másik verzió. A távirányítón az OK a lejátszás indítására és megállítására szolgált.

## Telepítés előtt

A LIGHT R479 alkalmazásfrissítéshez megfelelő korábbi partíciókiosztás kell. A JULIUS és a LIGHT lemezképe eltér. A letöltési oldal és a panel adatlapja együtt határozza meg, melyik fájlt hová kell írni. [Portolási útmutató](versions/PORTOLAS.md) · [Kezelés](docs/Controls.md) · [SD-tartalom](SD/)
