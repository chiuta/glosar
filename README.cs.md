# GLOSAR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verze: 0.2.1 · Naposledy aktualizováno: 22. 11. 2026

🌐 https://glosar.chiuta.ro

> Offline slovníky menšinových a ohrožených jazyků, vytvářené jejich mluvčími.

Bez obchodních vazeb (trade-free): žádné sledování, žádné reklamy, žádné účty, funguje offline.

## Stav

Alfa, použitelné: jediný soubor `index.html` je offline slovník aromunštiny, megleno-rumunštiny a romštiny (istro-rumunština je uvedena, ale zatím nemá žádná hesla). Vyhledává bez ohledu na diakritiku, ukazuje, která z 50 základních slov chybí, umožňuje přidávat slova se zdrojem a nahrávkou, exportuje do TSV a Anki a vytváří soubor s příspěvky, který `scripts/import_bundle.py` převede na datové soubory. 43 úvodních hesel pochází z citovaných veřejných stránek a mluvčí je dosud nezkontrolovali.

## Co umí

- Vyhledávání podle slova, varianty nebo významu (v kterémkoli z osmi jazyků rozhraní) bez ohledu na diakritiku: zadáte `tinti` a najde se `ținți`. Filtry podle jazyka, spolehlivosti (koncept, se zdrojem, zkontrolováno) a nahrávek; každý výsledek ukazuje slovní druh, dialekt, pravopisný systém, zdroj a licenci a přehraje nahrávku.
- Pokrytí: tabulka 50 základních pojmů (čísla, rodina, tělo, příroda, vlastnosti) ukazuje u každého jazyka, která slova existují a která chybí; kliknutím na mezeru se otevře formulář pro přidání s již vyplněným pojmem.
- Přidávání: formulář, který kontroluje každé pole, upozorňuje na duplicity, přidává mnoho slov z vloženého seznamu a nahrává nebo načítá výslovnost (Opus v Ogg nebo WebM, nejvýše 50 KB); co přidáte, zůstane v prohlížeči, dokud to nestáhnete.
- Export: vše nebo jen vaše vlastní položky jako TSV (otevře se v tabulkovém procesoru) nebo jako soubor Anki (jazyk, spolehlivost a pojem jako štítky) a soubor s příspěvky, včetně nahrávek, který můžete poslat projektu.
- Data: jeden soubor JSON na heslo v `data/dictionaries/`, rejstřík jazyků `data/languages.json` (kódy ISO 639-3, dialekty, pravopisné systémy) a seznam `data/concepts.json`; rozhraní v osmi jazycích, tmavý a světlý motiv, klávesnice, funguje od šířky 360 px; žádná síť, žádné sledování.
- Instalovatelné jako aplikace a po první návštěvě dostupné offline, je-li servírováno přes HTTPS (service worker uchovává stránku; nic dalšího se neukládá ani neodesílá). Otevřené ze staženého souboru funguje stejně, bez instalace.

## Jak to funguje

- `schema.json`, `languages.schema.json` a `concepts.schema.json` popisují data; `scripts/validate.py` kontroluje každý soubor podle nich i podle pravidel, která schéma vyjádřit nedokáže: název souboru, odkazy na jazyky, dialekty, pravopisné systémy a pojmy, webovou adresu u `sourced` a recenzenta u `reviewed`, duplicity a zvukové soubory (Opus v Ogg nebo WebM, nejvýše 50 KB).
- `src/engine.mjs` je jádro (bez obrazovky, bez sítě): pravidlo sjednocování znaků používané pro vyhledávání i pro názvy souborů, validace, řazení výsledků, duplicity, pokrytí, export TSV a Anki, soubor s příspěvky a parser vložených seznamů. `scripts/validate.py` a `scripts/import_bundle.py` používají stejné pravidlo sjednocování; testy obě verze porovnávají.
- `src/ui.js`, `src/i18n.mjs` a `src/app.css` tvoří rozhraní; `node scripts/build.mjs` sestaví jediný `index.html` s vloženými daty a nahrávkami z `audio/` (`--check` ověří, zda odpovídá).
- `npm test` spouští testy jádra, dat, skriptů v Pythonu, sestavení a textů rozhraní; testy v prohlížeči jsou v centru (hub). Vývoj vyžaduje Node.js 24 nebo novější a Python 3 s `jsonschema`; samotná stránka potřebuje jen prohlížeč znalý ES2017.
- `manifest.webmanifest`, `sw.js` a ikony vytváří `node scripts/build.mjs` prostřednictvím sdílené sady (`pwa` v `src/app.json`); `--check` ověřuje i je a `npm test` kontroluje, že manifest, verze service workeru a CSP odpovídají stránce.

## Omezení a co to neumí

- Vestavěné seznamy jsou úvodní materiál: číslovky a několik slov, každé doložené zveřejněným zdrojem (Wikipedie, Wikislovník, slovník Angloromani na kratylos.org) a označené jako „sourced“. Žádný mluvčí je zatím nezkontroloval.
- Aromunština, megleno-rumunština a romština mají jen hrstku slov, istro-rumunština zatím žádné. Základní seznam 50 pojmů není zdaleka pokryt (viz záložka „Coverage“).
- Pravopisné systémy se liší mezi zdroji i mezi mluvčími: položky uvádějí použitý systém a jiné zápisy vedou jako varianty. Vyhledávání ignoruje diakritiku („tinti“ najde „ținți“), ale neví, že dva zápisy jsou totéž slovo, pokud to neuvádí varianta.
- Nahrávání vyžaduje prohlížeč, který zaznamenává Opus (Chrome, Edge, Firefox). Safari nahrává v jiném formátu: použijte místo toho soubor Opus. Nahrávky jsou omezeny na 50 KB.
- To, co přidáte, se uchovává jen v tomto prohlížeči (localStorage, asi 5 MB). Své příspěvky pravidelně stahujte; vymazání dat prohlížeče je smaže.
- Překlady rozhraní vznikly s pomocí AI asistenta a čekají na kontrolu rodilými mluvčími; názvy pojmů existují jen v angličtině a rumunštině.

## Přispějte za 5 minut

1. Vytvořte fork tohoto repozitáře.
2. Zkopírujte `data/dictionaries/example.json` do `data/dictionaries/` a upravte jej.
3. Spusťte `python scripts/validate.py`.
4. Otevřete pull request — datové příspěvky nevyžadují programování.
5. Programovat nemusíte: přidejte slova na stránce (záložka „Add“), stáhněte si soubor s příspěvky a pošlete jej v issue nebo pull requestu; správce jej naimportuje pomocí `python scripts/import_bundle.py` (viz `docs/contributor-guide.md`).

## Dobré první úkoly

Hotové úkoly najdete v `ISSUES_GOOD_FIRST.md`.

## Licence

Kód: MIT. Přispěná data: uveďte jejich zdroj; jsou zveřejněna pod toutéž licencí, pokud soubor neuvádí jinak.

## Podpora

Pokud je tento projekt užitečný, můžete mi [koupit kávu](https://buymeacoffee.com/echo.of.the.strings).

## Přispěvatelé

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Přidejte se pomocí `@all-contributors please add @you for data` ve svém pull requestu.
