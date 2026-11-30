# Seznam změn

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · **Čeština** · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: když prohlížeč úložiště blokuje nebo nemá (`localStorage`/`sessionStorage` vyvolají chybu nebo chybí), stránka se nyní spustí s dočasným úložištěm v paměti místo zastavení; data se po zavření stránky neuchovají.
- fff-kit 1.8.1: pomůcka, která zvětšuje malé ovládací prvky na 44 px, nyní měří také šířku těla stránky a rodiče, takže řada tlačítek už nemůže přesáhnout obrazovku (skupina se nechá beze změny, pokud by zvětšení způsobilo, že by byla příliš široká).

## [0.2.0] - 2026-11-17

### Added
- Engine v `src/engine.mjs`: vyhledávání bez ohledu na diakritiku s řazením, validace záznamů, duplicity, pokrytí základního seznamu, export do TSV a Anki, soubor příspěvku a parser pro vložené seznamy.
- Export TSV pro tabulky: buňka začínající `=`, `+`, `-` nebo `@` dostane na začátek apostrof, aby ji Excel nebo LibreOffice nespustil jako vzorec (slovo, které skutečně začíná `-`, proto ukazuje apostrof); soubor Anki escapuje HTML.
- Rozhraní v `src/ui.js`, `src/i18n.mjs` a `src/app.css`: vyhledávání, pokrytí, přidávání (s nahráváním nebo nahráním souboru), export a průvodce; osm jazyků, tmavý i světlý motiv, klávesnice, funguje od šířky 360 px; co přidáte, zůstává v prohlížeči.
- Data: index jazyků `data/languages.json` (arumunština, meglenorumunština, istrorumunština, romština, s dialekty a pravopisnými systémy podle ISO 639-3), seznam 50 základních pojmů `data/concepts.json` a 43 úvodních záznamů, každý se zdrojem (Wikipedie, Wikislovník, slovník Angloromani); pole licence pro každý zdroj.
- `scripts/validate.py`: kontroluje každý soubor podle schématu a pravidel, která schéma nevyjádří (název souboru, odkazy, `sourced` a `reviewed`, duplicity, zvuk Opus nejvýše 50 KB); `scripts/import_bundle.py` převede soubor příspěvku na datové soubory, aniž by cokoli přepsal.
- `docs/contributor-guide.md` a `docs/recording-guide.md` (také v rumunštině): jak přidávat slova a nahrávky bez programování.
- Testy: `npm test` (engine, data, skripty v Pythonu, sestavení a texty rozhraní) a testy v prohlížeči v hubu (osm jazyků, přístupnost, nepřátelský uložený stav, import a export, malé obrazovky).
- `src/` a `scripts/build.mjs`: jediný `index.html` se nyní sestavuje ze zdrojů, s vloženými daty a nahrávkami, a `--check` ho ověřuje.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT přeloženy do všech osmi jazyků.
- README v angličtině, rumunštině, francouzštině, italštině, španělštině, portugalštině, němčině a maďarštině: sekce o stavu a plánovaném rozsahu (odvozené z `ISSUES_GOOD_FIRST.md`).
- Instalovatelné (PWA): `manifest.webmanifest`, `sw.js` a ikony generované sdílenou sadou (`fff-kit/pwa`); stránka po první návštěvě přes HTTPS funguje offline.

### Changed
- Workflow běží na Ubuntu 26.04 s Node.js 26 a spouští také testy, kontrolu sestavení a validaci dat.
- `schema.json` odmítá neznámá pole; `lang` je holý kód ISO 639-3 (dialekty patří do `dialect`) a `numeral` je nový slovní druh.
- README už neuvádí plánovaný rozsah: popisuje, co stránka dělá a co zatím nedělá.

## [0.1.0] - 2026-11-13

### Added
- Úvodní kostra: struktura, datové schéma nebo první příklady, příručky pro přispěvatele v osmi jazycích.
