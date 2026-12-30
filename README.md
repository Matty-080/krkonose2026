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
Cíl je 6 témat po 5 otázkách (4× A/B/C a 1× tip čísla): Příroda, Zvířata, Hory a boudy, Historie, Rekordy, Města.

Výchozí otázky jsou v `questions-default.js`:
- A/B/C: `{ "text": "…", "options": ["A", "B", "C"], "correct": 0, "note": "…" }` (`correct` je index 0–2)
- Tip čísla: `{ "text": "…", "type": "number", "answer": 15.7, "unit": "metru", "note": "…" }` (u jednotky `rok` se číslo píše bez mezery)

Nové výchozí otázky se do telefonu doplní samy při načtení. Otázku, kterou z výchozích odstraníš nebo přepíšeš, přidej začátkem textu do `RETIRED_QUESTION_PREFIXES`, jinak v telefonech zůstane i stará verze.

**Správa otázek** v aplikaci je chráněná stejným heslem jako Tour de Kunka. Je to jen ochrana před náhodným otevřením, otázky i odpovědi jsou ve veřejném repozitáři čitelné. Úpravy v aplikaci platí jen v daném zařízení, přenos řeší Export a Import.

## Nasazení
GitHub Pages z větve `main`, složka `/ (root)`. Při každém nasazení zvyš hodnotu `?v=…` v `index.html`, aby si telefon stáhl čerstvé soubory.

Náhled v rámečku telefonu nabízí `preview.html`.
