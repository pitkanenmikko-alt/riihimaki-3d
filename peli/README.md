# Riihimäki – Lasikaupunki (peli, vaihe 0)

Kolmannen persoonan peli realistisessa Riihimäessä. Pohjana GitHub Pages -kartta (`web_kartta_pages/`), jota peli **lukee mutta ei muuta**.

## Ajo paikallisesti

```
cd "Riihimäki 3D"
python -m http.server 8765 --bind 127.0.0.1
```
Avaa http://localhost:8765/web_peli/ (projektin juuri pitää olla palvelimen juuri, koska karttadata haetaan `../web_kartta_pages/`).
Muu datakansio: `?data=<polku>/`. Hahmon voi valita: `?hahmo=Female_Adult_04`. Sijainti linkissä: `#p60.73437,24.77901`.

## Ohjaus
WASD / nuolet liiku · Shift juokse · vedä hiirellä katso · rulla kameran etäisyys · E juttele · 1–8 valmiit fraasit · C vaihda hahmoa.

## Rakenne
| Tiedosto | Mitä |
|---|---|
| `index.html` | peli (kartan koodi + pelaaja, maanpinta, törmäykset, alias-hahmot, fraasit) |
| `collision/c_i_j.json` | MTK-rakennusten pohjat 1 km lohkoittain (dm) – `python scripts/peli_build.py` |
| `people/` | Rocketbox-hahmot (MIT) ja animaatiot walk/run/idle/talk/wave – animaatiot: `RB_OUT=web_peli/people RB_RUN=1 blender -b --python scripts/rb_build.py -- anims` |
| `characters.json` | alias-hahmot geokoodattuina – `python scripts/peli_hahmot.py` (lähde `hahmot/hahmot.json`, muuten `hahmot/hahmopohja.json`) |
| `fraasit.json` | pelaajan valmiit fraasit (tunnus + teksti); hahmojen `vastaukset` viittaavat tunnuksiin |
| `audio/` | repliikkien äänitiedostot |

## Tekniikka
- Maanpinta: korkeus haetaan ladattujen maastopalojen kolmioista (lähipala ennen aluepalaa), 8 m ruudukkohaku.
- Törmäykset: 2D-ympyrä (r 0,32 m) vs. rakennuspohjat, 20 m ruudukko; kamera ei mene seinän sisään.
- Lataus: kartan omat palat pelaajan ympäriltä (lähipalat < 950 m, tarkka ilmakuva < 300/700 m). Mitattu 13.12.2026:
  **13 Mt ennen liikkeelle pääsyä** (0,7 s paikallisesti), ~25 Mt kun koko ympäristö on ladattu (+ three.js CDN:stä ~1,3 Mt).
  Geometria on jo kvantisoitu (KHR_mesh_quantization) ja tekstuurit WebP:nä, joten Meshopt/KTX2-pakkausta ei tarvittu 100 Mt:n tavoitteeseen.
- Alias-hahmot näkyvät vain `milloin`-aikataulun mukaan (pelin kello = Suomen aika, ×10/×60 nopeuttaa).

## Lisenssit
MML (Maastotietokanta, korkeusmalli, laser 5 p, osoitteet) CC BY 4.0 – maininta lähdepaneelissa, joka näkyy aloituksessa ja Lähteet-napista.
Laserrasterijohdannaisia ei julkaista alle 2 m pikselillä (peli ei tee uusia rastereita). Kaupungin ilmakuva 2025 vain ei-kaupalliseen käyttöön – peli on ilmainen.
Rocketbox-hahmot MIT (`people/LICENSE-rocketbox.md`).

## Moninpeli (vaihe 1)
Palvelin kansiossa `server/` (ks. server/README.md). Paikallinen testi: `python server/local_server.py` ja peli kahdessa selainikkunassa (esim. http://localhost:8765/web_peli/ ja http://127.0.0.1:8765/web_peli/). Pelaaja valitsee nimimerkin, muut näkyvät hahmoina nimen kanssa ja fraasit (1–8) näkyvät heille puhekuplina. Ilman palvelinta peli on yksinpeli. Palvelimen osoite: `<meta name="riihi-mp">` tai `?mp=wss://…/ws`.

## Kadut (koko pelialue 8 x 8 km, 16.12.2026)
Ajojärjestys: `scripts/peli_digiroad.py` (Digiroad WFS → data/digiroad/), `scripts/peli_kadut.py` (pinnat ja kalusteet → `kadut/k_i_j.json`, 200 m palat, noin 25 s), `scripts/peli_sillat.py` (siltakansien korkeudet laserkeilauksesta; aja AINA peli_kadut.py:n jälkeen). OSM: `data/peli_osm_kaupunki.json` (Overpass).
- OSM antaa linjat, suojatiet, saarekkeet ja kalusteet; Digiroad täydentää leveyden, päällysteen, valaistuksen ja nopeus-, väistämis-, stop- ja etuajomerkit. Suurin osa katuvaloista on sijoitettu likimääräisesti (32 m välein).
- Pinnat leikataan pelin maaston kolmioihin (12,5 m verkko, lävistäjä 00-11), joten ne myötäilevät maastoa. Selain lataa alle 300 m päässä olevat palat, poistaa yli 450 m päässä olevat.
- 69 siltaa: maastotaso prio 4, `groundAt(x, y, 0, 4, korkeus)`; sillan yli ja ali voi kulkea, bussit ajavat kannella (`deckAt`). Pilareita ei ole.
- Tunneleita ja alikulkuja ei mallinneta (väylä puuttuu tunnelin kohdalta).
- Materiaaleilla on oma `customProgramCacheKey`, muuten three jakaa saman varjostimen.
- Palautus keskustan versioon: `data/peli_kadut_keskusta_varmuus/` → `web_peli/kadut/`, `data/peli_index_ennen_koko_kaupunkia.html` → `web_peli/index.html`, skripti `scripts/peli_kadut_keskusta_vanha.py`. Laserpylväät vain keskustasta (`scripts/peli_pylvaat.py`).
- Tekstuurit `tex/` (Poly Haven CC0). Valaistus: auringon varjot pelaajan ympärillä, iltaisin 8 lähintä katuvaloa oikeina valoina.
