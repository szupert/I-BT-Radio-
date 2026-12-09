# I-BT-Radio SD-fájlok

A ZIP tartalmát az SD-kártya gyökerébe bontsd ki. A `System` mappa tartalmazza a projekt képeit, skinjeit és katalógusfájljait. Az `ARTWORK` mappában a kiadási csomag teljes borítóstruktúrája és az állomásazonosítóhoz kötött mintaborító található. A saját zenék, a személyes borítógyűjtemény és a készülék beállításai a készüléken maradnak.

A `MANIFEST.txt` minden csomagolt fájl méretét és SHA-256 összegét tartalmazza. A Yellowboard 014 SD nélkül is elindul. A 014-nél kézzel másold a fájlokat az SD-re. Az automatikus letöltéshez azt támogató Yellowboard firmware kell. A rádió ilyen firmware-rel Wi-Fi-n tölti le a hiányzó fájlokat az SD-kártyára.

## HKO hangminták

- Öt zenei hang, 25 másodperc. [FIVE.MP3](System/sound/FIVE.MP3)
- Hat mandarin kiejtésminta, 24 másodperc. [SIX.MP3](System/sound/SIX.MP3)
- Időpontok, hagyományos megfeleltetések, források és licenc. [Leírás](System/sound/README.txt)

A hangminták az SD System/sound mappájába kerülnek. A hozzájuk tartozó szervnevek hagyományos megfeleltetések. A felvételek oktatási minták.

## Egyenként választható hangok

A Yellowboard 019 Relaxáció menüjében az öt zenei és a hat kilégzési hang külön választható.
A rádió tétlen állapotban a [SOUND.TXT](SOUND.TXT) szerint tölti le őket, és a microSD-ről játssza le.
A fájlnevek, a kiejtésminták forrásai és licence a [hangminták leírásában](System/sound/TRACKS.txt) szerepelnek.

## Magyar relaxációs útmutató

- [Magyar útmutató](System/sound/UTMUTATO.TXT) a használatról, a hangokról és a teljes oktatói bemutató forrásáról.
- [Magyar bevezető videó](System/sound/RELAX.MP4), 83 másodperc, CC BY-SA 3.0. Az SD-fájl telefonon vagy számítógépen lejátszható.

## Yellowboard 020 – készülékes oktatóvideó

A Relaxáció → Oktatóvideó gomb az eredeti I-BT-Radio RELAX.MP4 tartalmának Yellowboardhoz igazított változatát indítja. A készülék a RELAX.YRV képsort 6 képkocka/másodperccel rajzolja, a RELAXA.MP3 44,1 kHz-es monó hangját a beépített DAC-ra küldi. A videó és a Relaxáció fotós háttere az SD/VIDEO.TXT jegyzékből szinkronizálódik. A RELAX.MP4 továbbra is használható telefonon és számítógépen.

## Yellowboard 023 – 12 fps-es oktatóvideó és teljes fotóháttér

A RELAX12.TXT jegyzékből a Yellowboard 023 a natív 480×280 képpontos RELAXHD.YRV képsort, a RELAXA.MP3 44,1 kHz-es hangfájlt és a RELAXF.R56 teljes méretű fotóháttért tölti le. Az Oktatóvideó gomb 12 képkocka/másodperccel rajzolja a képet a hangsávhoz igazítva. A hét menügomb háttere áttetsző. A régebbi firmware SD-jegyzékei változatlanul elérhetők.

## Yellowboard 024

A RELAX24.TXT jegyzék a natív 480×280 képpontos, 24 fps-es oktatóvideót, a 44,1 kHz-es MP3 hangot és a teljes fotóhátteret tartalmazza.

## Yellowboard 025

A RELAX30.TXT jegyzék a natív 480×280 képpontos, 30 fps-es oktatóvideót, a 44,1 kHz-es MP3 hangot és a teljes fotóhátteret tartalmazza.

## Yellowboard 030

A RELAX3S.TXT jegyzék a natív 480×280 képpontos, 30 fps-es oktatóvideót, a 44,1 kHz-es MP3 hangot és a teljes fotóhátteret tartalmazza.

## Yellowboard 031

A RELAX3M.TXT jegyzék a natív 480×280 képpontos, 30 fps-es oktatóvideót, a 44,1 kHz-es MP3 hangot és a teljes fotóhátteret tartalmazza.
