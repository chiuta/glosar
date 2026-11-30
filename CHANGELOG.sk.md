# Zoznam zmien

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · **Slovenčina** · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: keď prehliadač blokuje úložisko alebo ho nemá (`localStorage`/`sessionStorage` vyhadzujú chybu alebo chýbajú), stránka sa teraz spustí s dočasným úložiskom v pamäti namiesto zastavenia; dáta sa po zatvorení stránky neuchovajú.
- fff-kit 1.8.1: sprievodca, ktorý zväčšuje malé ovládacie prvky na 44 px, teraz meria aj šírku tela stránky a rodičovského prvku, takže rad tlačidiel už nemôže vybehnúť mimo obrazovky (skupina sa nechá nedotknutá, keď by zväčšenie spôsobilo príliš veľkú šírku).

## [0.2.0] - 2026-11-17

### Added
- Engine v `src/engine.mjs`: vyhľadávanie bez ohľadu na diakritiku s poradím, validácia záznamov, duplikáty, pokrytie základného zoznamu, export TSV a Anki, súbor príspevku a parser pre vložené zoznamy.
- Export TSV pre tabuľky: bunka začínajúca `=`, `+`, `-` alebo `@` dostane na začiatok apostrof, aby ju Excel alebo LibreOffice nespustil ako vzorec (slovo, ktoré skutočne začína `-`, preto zobrazí apostrof); súbor Anki escapuje HTML.
- Rozhranie v `src/ui.js`, `src/i18n.mjs` a `src/app.css`: vyhľadávanie, pokrytie, pridanie (s nahrávaním alebo nahratím súboru), export a sprievodca; osem jazykov, tmavé a svetlé témy, klávesnica, funguje od šírky 360 px; to, čo pridáte, zostáva v prehliadači.
- Dáta: register jazykov `data/languages.json` (aromunčina, meglenorumunčina, istrorumunčina, rómčina, s dialektmi ISO 639-3 a pravopisnými systémami), zoznam 50 základných pojmov `data/concepts.json` a 43 úvodných záznamov, každý so zdrojom (Wikipedia, Wiktionary, slovník Angloromani); pole licencie pre každý zdroj.
- `scripts/validate.py`: kontroluje každý súbor voči jeho schéme a pravidlám, ktoré schéma vyjadriť nevie (názov súboru, odkazy, `sourced` a `reviewed`, duplikáty, zvuk Opus najviac 50 KB); `scripts/import_bundle.py` mení súbor príspevku na dátové súbory bez prepisovania čohokoľvek.
- `docs/contributor-guide.md` a `docs/recording-guide.md` (aj v rumunčine): ako pridávať slová a nahrávky bez programovania.
- Testy: `npm test` (engine, dáta, skripty v Pythone, zostavenie a texty rozhrania) a testy v prehliadači v hube (osem jazykov, prístupnosť, nepriateľský uložený stav, import a export, malé obrazovky).
- `src/` a `scripts/build.mjs`: jediný `index.html` sa teraz zostavuje zo zdrojov, s vloženými dátami a nahrávkami, a `--check` ho overuje.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT preložené do všetkých ôsmich jazykov.
- README v angličtine, rumunčine, francúzštine, taliančine, španielčine, portugalčine, nemčine a maďarčine: sekcie o stave a plánovanom rozsahu (odvodené z `ISSUES_GOOD_FIRST.md`).
- Inštalovateľné (PWA): `manifest.webmanifest`, `sw.js` a ikony generované zdieľanou súpravou (`fff-kit/pwa`); stránka po prvej návšteve cez HTTPS funguje offline.

### Changed
- Workflow beží na Ubuntu 26.04 s Node.js 26 a spúšťa aj testy, kontrolu zostavenia a validáciu dát.
- `schema.json` odmieta neznáme polia; `lang` je holý kód ISO 639-3 (dialekty idú do `dialect`) a `numeral` je nový slovný druh.
- README už neuvádza plánovaný rozsah: opisuje, čo stránka robí a čo zatiaľ nerobí.

## [0.1.0] - 2026-11-13

### Added
- Úvodná kostra: štruktúra, dátová schéma alebo prvé príklady, príručky pre prispievateľov v ôsmich jazykoch.
