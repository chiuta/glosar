# GLOSAR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzia: 0.2.1 · Posledná aktualizácia: 22. novembra 2026

🌐 https://glosar.chiuta.ro

> Offline slovníky menšinových a ohrozených jazykov, ktoré vytvárajú ich hovoriaci.

Bez obchodovania (trade-free): bez sledovania, bez reklám, bez účtov, funguje offline.

## Stav

Alfa, použiteľná: jediný súbor `index.html` je offline slovník aromunčiny, meglenorumunčiny a rómčiny (istrorumunčina je deklarovaná, ale zatiaľ nemá žiadne heslá). Vyhľadáva bez ohľadu na diakritiku, ukazuje, ktoré z 50 základných slov chýbajú, umožňuje pridávať slová so zdrojom a nahrávkou, exportuje do TSV a Anki a vytvára súbor príspevku, ktorý `scripts/import_bundle.py` premení na dátové súbory. 43 úvodných hesiel pochádza z citovaných verejných stránok a hovoriaci ich neskontrolovali.

## Čo robí

- Vyhľadávanie podľa slova, variantu alebo významu (v ktoromkoľvek z ôsmich jazykov rozhrania) bez ohľadu na diakritiku: po zadaní `tinti` nájde `ținți`. Filtre podľa jazyka, spoľahlivosti (koncept, so zdrojom, skontrolované) a nahrávok; každý výsledok zobrazuje slovný druh, nárečie, pravopisný systém, zdroj a licenciu a prehráva nahrávku.
- Pokrytie: tabuľka 50 základných pojmov (čísla, rodina, telo, príroda, vlastnosti) ukazuje pre každý jazyk, ktoré slová existujú a ktoré chýbajú; kliknutie na medzeru otvorí formulár na pridanie s už vyplneným pojmom.
- Pridávanie: formulár, ktorý kontroluje každé pole, upozorňuje na duplikáty, pridáva veľa slov zo vloženého zoznamu a nahráva alebo odovzdáva výslovnosť (Opus v Ogg alebo WebM, najviac 50 KB); to, čo pridáte, zostáva v prehliadači, kým si to nestiahnete.
- Export: všetko alebo len vaše vlastné heslá ako TSV (otvorí sa v tabuľkovom procesore) alebo ako súbor Anki (jazyk, spoľahlivosť a pojem ako štítky) a súbor príspevku vrátane nahrávok, ktorý môžete poslať projektu.
- Dáta: jeden súbor JSON na heslo v `data/dictionaries/`, register jazykov `data/languages.json` (kódy ISO 639-3, nárečia, pravopisné systémy) a zoznam `data/concepts.json`; rozhranie v ôsmich jazykoch, tmavá a svetlá téma, klávesnica, funguje od šírky 360 px; bez siete, bez sledovania.
- Dá sa nainštalovať ako aplikácia a po prvej návšteve je dostupná offline, ak sa poskytuje cez HTTPS (service worker uchováva stránku; nič iné sa neukladá ani neodosiela). Otvorená zo stiahnutého súboru funguje rovnako, bez inštalácie.

## Ako to funguje

- `schema.json`, `languages.schema.json` a `concepts.schema.json` opisujú dáta; `scripts/validate.py` kontroluje každý súbor podľa nich a podľa pravidiel, ktoré schéma nedokáže vyjadriť: názov súboru, odkazy na jazyky, nárečia, pravopisné systémy a pojmy, webová adresa pre `sourced` a recenzent pre `reviewed`, duplikáty a zvukové súbory (Opus v Ogg alebo WebM, najviac 50 KB).
- `src/engine.mjs` je jadro (bez obrazovky, bez siete): pravidlo zjednotenia používané na vyhľadávanie a názvy súborov, validácia, zoradenie výsledkov, duplikáty, pokrytie, export do TSV a Anki, súbor príspevku a analyzátor vložených zoznamov. `scripts/validate.py` a `scripts/import_bundle.py` uplatňujú rovnaké pravidlo zjednotenia; testy tieto dve implementácie porovnávajú.
- `src/ui.js`, `src/i18n.mjs` a `src/app.css` sú rozhranie; `node scripts/build.mjs` zostaví jediný `index.html` so vloženými dátami a nahrávkami z `audio/` (`--check` overí, že sa zhoduje).
- `npm test` spúšťa testy jadra, dát, skriptov Pythonu, zostavenia a textov rozhrania; testy prehliadača sú v hub. Na vývoj je potrebný Node.js 24 alebo novší a Python 3 s `jsonschema`; samotná stránka vyžaduje iba prehliadač, ktorý pozná ES2017.
- `manifest.webmanifest`, `sw.js` a ikony vytvára `node scripts/build.mjs` prostredníctvom spoločnej súpravy (`pwa` v `src/app.json`); `--check` ich tiež overuje a `npm test` kontroluje, že manifest, verzia service worker a CSP zodpovedajú stránke.

## Obmedzenia a čo nerobí

- Zabudované zoznamy sú východiskový materiál: číslovky a niekoľko slov, každé s odkazom na zverejnený zdroj (Wikipédia, Wikislovník, slovník angloromčiny na kratylos.org) a označené ako „so zdrojom“. Žiadny hovoriaci ich zatiaľ nekontroloval.
- Aromunčina, meglenorumunčina a rómčina majú len hŕstku slov, istrorumunčina zatiaľ žiadne. Základný zoznam 50 pojmov je ďaleko od pokrytia (pozrite kartu „Pokrytie“).
- Pravopisné systémy sa líšia medzi zdrojmi aj medzi hovoriacimi: heslá zaznamenávajú použitý systém a ďalšie pravopisy uvádzajú ako varianty. Vyhľadávanie ignoruje diakritiku („tinti“ nájde „ținți“), ale nevie, že dva pravopisy sú to isté slovo, ak to nehovorí variant.
- Nahrávanie vyžaduje prehliadač, ktorý nahráva Opus (Chrome, Edge, Firefox). Safari nahráva v inom formáte: použite namiesto toho súbor Opus. Nahrávky sú obmedzené na 50 KB.
- To, čo pridáte, sa uchováva iba v tomto prehliadači (localStorage, približne 5 MB). Svoje príspevky pravidelne sťahujte; vymazanie údajov prehliadača ich odstráni.
- Preklady rozhrania vznikli s pomocou AI asistenta a čakajú na kontrolu rodenými hovoriacimi; názvy pojmov existujú len v angličtine a rumunčine.

## Prispejte za 5 minút

1. Vytvorte fork tohto repozitára.
2. Skopírujte `data/dictionaries/example.json` do `data/dictionaries/` a upravte ho.
3. Spustite `python scripts/validate.py`.
4. Otvorte pull request — príspevky dát nevyžadujú programovanie.
5. Programovanie nie je potrebné: pridajte slová na stránke (karta „Pridať“), stiahnite si svoj súbor príspevku a pošlite ho v issue alebo pull requeste; správca ho importuje pomocou `python scripts/import_bundle.py` (pozrite `docs/contributor-guide.md`).

## Dobré prvé úlohy

Hotové úlohy nájdete v `ISSUES_GOOD_FIRST.md`.

## Licencia

Kód: MIT. Prispeté dáta: uveďte ich zdroj; vydávajú sa pod rovnakou licenciou, pokiaľ súbor nehovorí inak.

## Podpora

Ak je tento projekt užitočný, môžete [ma pozvať na kávu](https://buymeacoffee.com/echo.of.the.strings).

## Prispievatelia

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pridajte sa napísaním `@all-contributors please add @you for data` do svojho pull requestu.
