R430 – nev szerint azonositott SD-kiegeszites
Masold a System mappat az SD gyokerebe, a meglevo zenek es ARTWORK torlese nelkul.
A BOOT tovabbra is a firmware-ben van; az SD nem feltetele az indulashoz.

Idojarasi fotok (eredeti 320x240, baseline JPEG):
/System/images/weather/SUN.JPG – napsutes
/System/images/weather/CLOUD.JPG – felho
/System/images/weather/RAIN.JPG – eso
/System/images/weather/SNOW.JPG – ho
/System/images/weather/FROST.JPG – fagy
/System/config/assets.bin + assets.json – nev, meret, CRC es SHA256
A megjelenito minden System-kepet a jegyzekkel es CRC-vel ellenoriz.
DEFAULT_COVER.img: a korabbi nagy altalanos kep archivalt RGB565 peldanya.
A LIGHT valodi borito hianyaban a meglevo kis VU-helyettesitest hasznalja.
Meglevo egyedi belso fotokat ez a csomag nem torol es nem koltoztet vakon.

Frekvenciak:
A Service jobb felso PROGRAMOK gombja nyitja a valasztot. A valasztas utan kulon Inditas kell.
10 belso alapprofil SD nelkul is elerheto. A 362 tetelebol allo SD-katalogushoz catalog.bin kell.
A catalog_research_v2.json minden eredeti profilt es forrasadatot megoriz; a reference_only.json 20 kulon referencia.
342 audio-jelolt a 192kHz/48kHz digitalis teszthatarnal; 20 csak referencia. Mas DAC/BT mintavetelnel tovabbi profilok elutasithatok.
A binauralis jel ket kulon sztereo csatornat igenyel; nem orvosi program.
A katalogus csak allo hangnal, ervenyes SD-olvasasi foglalassal olvashato; nem toltodik be egeszben a RAM-ba.
Sajat profilok es zenek frissiteskor nem torlodnek. Ez nem SD-javito vagy formazo csomag.

Ellenorzes: a mellekelt manifest teljes helyi fajlhash-lista, nem keszulekes mukodesigazolas.
