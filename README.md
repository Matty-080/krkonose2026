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
Témata: Příroda, Zvířata, Hory a boudy, Historie, Rekordy, Krakonošovy pohádky. V každém má být aspoň pět otázek, z toho jedna tipovací.

Otázky jsou v `questions-default.js`:
- A/B/C: `{ "text": "…", "options": ["A", "B", "C"], "correct": 0, "note": "…", "image": { … } }` (`correct` je index 0–2)
- Tip čísla: `{ "text": "…", "type": "number", "answer": 148, "unit": "metrů", "note": "…", "image": { … } }` (u jednotky `rok` se číslo píše bez mezery)
- Číslo ve vysvětlení vždy přirovnej k něčemu, co děti znají (patro domu, školní rok, rychlost auta).
- Obrázek: `{ "src": "images/….jpg", "alt": "popisek", "credit": "autor, licence" }`. Ukáže se po odhalení odpovědi spolu s vysvětlením.

Aplikace vždy bere aktuální otázky z webu. Když téma upravíš ve **Správě otázek**, platí úprava jen v daném zařízení a má přednost před webem, dokud u tématu nezmáčkneš **Výchozí**. Přenos mezi zařízeními řeší Export a Import.

Správa otázek je chráněná stejným heslem jako Tour de Kunka. Je to jen ochrana před náhodným otevřením, otázky i odpovědi jsou ve veřejném repozitáři čitelné.

## Fotky
Zmenšené snímky z Wikimedia Commons. Web je veřejný, proto přidávej jen fotky s volnou licencí a uveď autora.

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

## Nasazení
GitHub Pages z větve `main`, složka `/ (root)`. Při každém nasazení zvyš hodnotu `?v=…` v `index.html`, aby si telefon stáhl čerstvé soubory.

Náhled v rámečku telefonu nabízí `preview.html`.
