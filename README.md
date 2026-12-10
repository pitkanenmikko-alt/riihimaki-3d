# Riihimäki 3D – kartta

Selaimessa toimiva 3D-kartta Riihimäen keskustasta ja ympäristöstä (8 × 8 km). Kartassa on rakennukset LoD2-kattoineen, julkisivut ja ikkunat, maasto, junat ja bussit aikataulujen mukaan sekä kaupungin ilmakuva.

Avaa: https://pitkanenmikko-alt.github.io/riihimaki-3d/

## Ilmakuvan tarkkuus

| Taso | Tarkkuus | Missä |
|---|---|---|
| f_ | noin 4 m | kaukonäkymä, koko alue |
| n_ | noin 1 m | lähinäkymä, koko alue |
| m_ | noin 25 cm | lähellä maata, koko alue (250 m lohkot) |
| h_ | noin 12 cm | lähellä maata, taajama: 485 lohkoa à 250 m, joissa vähintään 3 rakennusta |

Tarkat lohkot ladataan vain, kun kamera on niiden lähellä.

## Puut

Kartassa on noin 426 000 yksittäistä 3D-puuta ja 268 000 pensasta tai pensasaidan osaa. Niiden paikka, korkeus ja latvuksen leveys on tunnistettu MML:n laserkeilausaineistosta. Puulajien osuudet (mänty, kuusi, lehtipuu) tulevat Metsäkeskuksen avoimen metsävaratiedon 16 m hilasta. Ilmakuvan väri ja latvuksen muoto ratkaisevat, mikä ruudun puista on mitäkin lajia. Puut näytetään kameran lähellä, ja ne voi piilottaa Puut-painikkeella.

Vuodenaika seuraa kartan kelloa:
- **Talvi:** lehtipuut ja pensaat ovat paljaita, ja havupuissa on lunta. Lumen määrää säädetään lämpötilan mukaan.
- **Kevät:** lehtipuut ovat vaaleanvihreitä.
- **Kesä:** lehtipuut ovat vihreitä.
- **Syksy:** ruska.

Nurmissa, pelloilla ja niityillä on lähinäkymässä hento ruohokuviointi.

## Lähteet ja käyttöehdot

- Sisältää Maanmittauslaitoksen Maastotietokannan, korkeusmallin 2 m, ortokuvan ja laserkeilausaineiston 5 p (2023) aineistoa, CC BY 4.0. Repossa ei ole raakalaserdataa, ainoastaan siitä johdetut rakennus- ja kattomallit.
- Ilmakuva © Riihimäen kaupunki 2025. Kaupunki on antanut luvan käyttää ilmakuvaa tässä ei-kaupallisessa, julkisesti jaettavassa 3D-kartassa lähdemaininnalla. **Ilmakuvaa ei saa käyttää kaupallisesti**, eikä sitä saa irrottaa muuhun käyttöön ilman kaupungin lupaa.
- Julkisivut ja kerrosluvut: Ryhti-rakennustiedot, Suomen ympäristökeskus (Syke), CC BY 4.0.
- LoD2-katot on laskettu avoimella 3DBAG roofer -työkalulla.
- Junat: Digitraffic / Fintraffic, CC BY 4.0. Pysäkit: Fintraffic PETI GTFS. Bussit: R-liikenteen aikataulut 2026–2027, reitit johdettu tieverkosta (likimääräiset). Junien reaaliaikaiset myöhästymiset: Digitraffic.
- Sää: Ilmatieteen laitos, avoin data, CC BY 4.0.
- Puulajit: Suomen metsäkeskus, avoin metsävaratieto (hila), CC BY 4.0.

Koko kartta on ei-kaupallinen harrasteprojekti.
