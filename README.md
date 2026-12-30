# Tour de Krkonoše – silvestrovský kvíz

Statická webová aplikace (HTML + CSS + JS, bez buildu) pro rodinný kvíz na horské boudě. Vychází z Tour de Kunka, má stejné bodování i ovládání, navíc témata a zimní vzhled. Optimalizováno pro mobil.

Běží na https://matty-080.github.io/krkonose2026/

## Jak se hraje
1. **Nová hra** – vyber témata, nastav počet hráčů a zadej jména. Téma bez otázek nejde vybrat.
2. Každé téma začíná úvodní obrazovkou, pak jdou otázky A/B/C a nakonec tipovací otázka na číslo.
3. U každé otázky zaznamenej odpovědi všech hráčů → **Odhalit správnou odpověď** → **Pořadí** → **Další otázka**.

Možnosti A/B/C se při každé hře přeházejí. Pořadí, ve kterém hráči odpovídají, se losuje spravedlivě. Rozehraná hra zůstává uložená v prohlížeči.

## Bodování
- Otázka A/B/C: správná odpověď 1 bod.
- Tipovací otázka: nejblíž 3 body, druhý 2, třetí 1, ostatní nic. U méně než čtyř hráčů se žebříček zkrátí tak, aby poslední neměl nic. Stejně vzdálené tipy dostanou stejně bodů.

## Otázky
Témata: Příroda, Zvířata, Hory a boudy, Historie, Rekordy, Krakonošovy pohádky. V každém má být aspoň pět otázek, z toho aspoň jedna tipovací.

Otázky jsou v `questions-default.js`:
- A/B/C: `{ "text": "…", "options": ["A", "B", "C"], "correct": 0, "note": "…", "image": { … } }` (`correct` je index 0–2)
- Tip čísla: `{ "text": "…", "type": "number", "answer": 148, "unit": "metrů", "note": "…", "image": { … } }` (u jednotky `rok` se číslo píše bez mezery)
- Číslo ve vysvětlení vždy přirovnej k něčemu, co děti znají (patro domu, školní rok, rychlost auta).
- Obrázek: `{ "src": "images/….jpg", "alt": "popisek", "credit": "autor, licence" }`. Ukáže se po odhalení odpovědi spolu s vysvětlením.
- Obrázek přímo u otázky: stejný zápis pod klíčem `questionImage`. Popisek se hráčům nezobrazí, ale nesmí prozradit odpověď.

Aplikace vždy bere aktuální otázky z webu. Když téma upravíš ve **Správě otázek**, platí úprava jen v daném zařízení a má přednost před webem, dokud u tématu nezmáčkneš **Výchozí**. Přenos mezi zařízeními řeší Export a Import.

Správa otázek je chráněná stejným heslem jako Tour de Kunka. Je to jen ochrana před náhodným otevřením, otázky i odpovědi jsou ve veřejném repozitáři čitelné.

## Fotky
Zmenšené snímky z Wikimedia Commons a jedna vlastní kresba. Web je veřejný, proto přidávej jen fotky s volnou licencí a uveď autora.

| Soubor | Autor | Licence | Zdroj |
|---|---|---|---|
| `rosnatka.jpg` | DymphieH | CC BY 2.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Drosera_rotundifolia_-_Drents-Friese_Wold_1.jpg) |
| `vlajkovy-smrk.jpg` | lojjic | CC BY-SA 2.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Windswept_trees_in_Colorado.jpg) |
| `krakonosovy-vousy.jpg` | Jerzy Opioła | CC BY-SA 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Usnea_filipendula_T80_(4).JPG) |
| `labsky-vodopad.jpg` | autor neznámý | volné dílo | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Labsky_vodopad_1921.jpg) |
| `krkonosska-tundra.jpg` | Vojtěch Dostál | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%C3%9Apsk%C3%A9_ra%C5%A1elini%C5%A1t%C4%9B,_02.jpg) |
| `moruska.jpg` | Philipum | volné dílo | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hjortron.jpg) |
| `horec.jpg` | Robert Kropf, TheRunnerUp | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:2021-08-21_Br%C3%BCndlweg_Schwalbenwurz-Enzian4.jpg) |
| `snezka-zima.jpg` | Pudelek | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%C5%9Anie%C5%BCka_(Sn%C4%9B%C5%BEka,_Schneekoppe)_in_winter_2020,_Karkonosze_mountains_03.jpg) |
| `pancavsky-vodopad.jpg` | Keana | CC BY-SA 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Pan%C4%8Davsk%C3%BD_vodop%C3%A1d_na_Zlat%C3%A9m_n%C3%A1vr%C5%A1%C3%AD.JPG) |
| `jelen.jpg` | Heather Smithers | CC BY-SA 2.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bellowing_red_deer_stag_during_rut_in_Bushy_Park_(30185347447).jpg) |
| `krivka.jpg` | Mike Pennington | CC BY-SA 2.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Common_Crossbill_(Loxia_curvirostra),_Baltasound_-_geograph.org.uk_-_3812969.jpg) |
| `jezek.jpg` | Charlie From Bristol | CC BY 2.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Approaching_Hedgehog.jpg) |
| `tetrivek.jpg` | Carlo Maria Pensa | CC BY-SA 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:037-Gallo1.jpg) |
| `vlk.jpg` | Jukka Lämsä | CC BY 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:A_lone_wolf_with_ravens_and_crows_in_4K_HDR._08_(cropped).png) |
| `jezevec.jpg` | Mike Pennington | CC BY-SA 2.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Badger_(Meles_meles),_Strathglass_-_geograph.org.uk_-_2900197.jpg) |
| `zmije.jpg` | Benny Trapp | CC BY 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Benny_Trapp_Vipera_berus.jpg) |
| `kukacka.jpg` | Sonja.Braue | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Junger_Kuckuck_und_Teichrohrs%C3%A4nger.jpg) |
| `jeleni-zima.jpg` | Giles Laurent | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:051_Red_deer_during_mating_season_in_Riederalp_Photo_by_Giles_Laurent.jpg) |
| `paroh.jpg` | Stagiairemarketingsaintecroix | CC0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Des_cerfs.jpg) |
| `znacka-rokytnice.jpg` | ŠJů Derivative work MagentaGreen | CC BY-SA 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:N%C4%9Bm%C3%A1_zna%C4%8Dka_Rokytnice_(retouched).jpg) |
| `bernardyn.jpg` | Benduiker | CC BY-SA 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:OllieSilke.jpg) |
| `tycove-znaceni.jpg` | ŠJů | CC BY-SA 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Stezka_Labsk%C3%A1_bouda_-_Sn%C4%9B%C5%BEn%C3%A9_j%C3%A1my.jpg) |
| `zachranarsky-clun.jpg` | René Kieselmann rmk | CC BY-SA 2.0 de | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Akia_gesichert.jpg) |
| `kaple-snezka.jpg` | Piotrekok 1602 | CC BY-SA 3.0 pl | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Kaplica_p.w._%C5%9Bw._Wawrzy%C5%84ca_na_%C5%9Anie%C5%BCce.jpg) |
| `lucni-bouda.jpg` | Stanislav Dusík | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Krkono%C5%A1e,_Lu%C4%8Dn%C3%AD_bouda.jpg) |
| `nosic.jpg` | Eva pet | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tatransk%C3%BD_vysokohorsk%C3%BD_nosi%C4%8D.jpg) |
| `znacka-hrnecek.png` | Kamil Vladislav Muttich (výřez, upraveno) | volné dílo | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Muttichovky_1923.jpg) |
| `znacky-otazka.png` | Kamil Vladislav Muttich (výřez, upraveno) | volné dílo | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Muttichovky_1923.jpg) |
| `znacky-tabulka.jpg` | Kamil Vladislav Muttich (výřez, upraveno) | volné dílo | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Muttichovky_1923.jpg) |
| `snezka-eiffelovky.svg` | vlastní kresba | | |

## Nasazení
GitHub Pages z větve `main`, složka `/ (root)`. Při každém nasazení zvyš hodnotu `?v=…` v `index.html`, aby si telefon stáhl čerstvé soubory.

Náhled v rámečku telefonu nabízí `preview.html`.
