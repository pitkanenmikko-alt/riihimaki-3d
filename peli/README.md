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
