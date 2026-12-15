# SMALL és LIGHT borítókérések

A `V1.TSV` a BIG rádiónak átadható nyilvános számborítók listája. Az üres fájl egyetlen sora `IBTQ1`. UTF-8 kódolás BOM nélkül, LF sorvégekkel, záró soremeléssel. A korlát 64 különböző tétel és 24 KiB.

A fejlécet követő sorokban négy mező van, tabulátorral elválasztva.

| Mező | Tartalom |
|---|---|
| Kérő típusa | `SMALL` vagy `LIGHT` |
| Azonosító | A negyedik mező pontos UTF-8 bájtsorozatának SHA-256 lenyomata, 64 kisbetűs hexadecimális karakter |
| Közzététel | `-` helyi kereséshez, vagy a nyilvános továbbközlésre jóváhagyott JPEG SHA-256 lenyomata |
| Keresés | `Előadó - Számcím`, mindkét rész legfeljebb 80 bájt. Nincs vezérlőkarakter, URL vagy elérési út. |

Egy azonosítóhoz egy sor tartozik. A két készülékcsalád ugyanazt az eredményt használhatja. A lista szerkesztője csak nyilvános, megosztásra szánt címeket vesz fel. Nincs benne készülékazonosító, hálózati adat, jelszó, hozzáférési kulcs, időbélyeg vagy lejátszási napló.

A BIG az egyező képet a saját SD-kártyáján ellenőrzi. Az eredmény helye `SD/ARTWORK/RESULTS/V1/<azonosító>.jpg`. A kép 250 × 250 képpontos baseline JPEG, legfeljebb 32 KiB. A közzétevő előzetesen ellenőrzi a forrást és a terjesztési engedélyt. A lenyomat önmagában nem igazol felhasználási jogot. A közzétételhez külön engedélyezett író szükséges. Meglévő eredményt nem ír felül.

A fogadó a kép méretét, formátumát és lenyomatát ellenőrzi. A teljesített vagy visszavont sorokat a jegyzék karbantartója távolítja el. A mérési naplók és a helyi gyorsítótárak nem részei ennek a könyvtárnak.
