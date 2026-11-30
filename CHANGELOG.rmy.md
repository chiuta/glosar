# Changelog

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · **Romani čhib** · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Paruvdo
- fff-kit 1.8.1: kana o browseri phandel vaj na si les than te thovel (`localStorage`/`sessionStorage` den greša vaj na si), e phurd akana startinel le jekh temporaro storage ande memorie ando than te ačhel; e data na ačhen pale sar phandes e phurd.
- fff-kit 1.8.1: o ghido save bariarel e tikne kontroluri dži ke 44 px akana ćhinel ni e phariba le phurdako body thaj le dadeskoro, aleske jekh rindo butonura maj na šaj te nikjalel avri katar o ekrano (e grupa na si parudi te o bariaripe ka kerel la but phari).

## [0.2.0] - 2026-11-17

### Thodo
- E motorka ande `src/engine.mjs`: rodipe bi te dikhel e diakritice le rangoske, validacia le rinduronge, duplicate-ura, e acoperire le bazutne listake, TSV thaj Anki export, o kontribucia fișieri thaj o parser pala e ćhidle listi.
- TSV export pala spreadsheet-ura: jekh cella save startinel le `=`, `+`, `-` vaj `@` lel jekh apostrof angla, aleske Excel vaj LibreOffice te na ćelel la sar jekh formula (jekh lav save ćaćes startinel le `-` aleske sikavel o apostrof); o Anki fișieri ćhivel avri o HTML.
- O interfaso ande `src/ui.js`, `src/i18n.mjs` thaj `src/app.css`: rodipe, acoperire, thovipe (le ramome glaso vaj upload), export thaj ghido; oxto čhiba, kale thaj parne themes, tastatura, kerel buti katar 360 px phari; so thos ačhel ando browseri.
- Data: o index le čhibengoro `data/languages.json` (Aromana, Megleno-Romana, Istro-Romana, Romani, le ISO 639-3 dialektura thaj le ramipaskere sistemura), e lista le 50 bazutne gindurenge `data/concepts.json` thaj 43 angluna rindura, sako jekh le sursasa (Wikipedia, Wiktionary, o Angloromani lavustik); jekh licenca than pala sako sursa.
- `scripts/validate.py`: dikhel sako fișieri pala lesko schema thaj e rukha save jekh schema na šaj te phenel (anav le fișierosko, referencie, `sourced` thaj `reviewed`, duplicate-ura, Opus audio dži ke 50 KB); `scripts/import_bundle.py` kerel katar jekh kontribucia fișieri data fișierura bi te ramol pale khanči.
- `docs/contributor-guide.md` thaj `docs/recording-guide.md` (ni ande Romanes): sar te thos lava thaj ramome glasura bi programiba.
- Testi: `npm test` (e motorka, e data, e Python script-ura, o build thaj e lilvara le interfasoske) thaj browser testi ando hub (oxto čhiba, accessibility, dušmano thovdo state, import thaj export, tikne ekrana).
- `src/` thaj `scripts/build.mjs`: o korkoro `index.html` akana kerelpe katar e sursi, le datenca thaj le ramome glasurenca andre, thaj `--check` dikhel les.
- ISSUES_GOOD_FIRST thaj CODE_OF_CONDUCT prevodime ande sa e oxto čhiba.
- README ande Angleziko, Romanes, Fransuzeste, Italianeste, Spanioleste, Portugaleste, Nemcike thaj Ungrike: e sekcie pala status thaj pala o planuimo scop (kerde katar `ISSUES_GOOD_FIRST.md`).
- Šaj te instalinelpe (PWA): `manifest.webmanifest`, `sw.js` thaj ikoni kerde katar o shared kit (`fff-kit/pwa`); e phurd kerel buti offline palo angluno dikhiben prin HTTPS.

### Paruvdo
- O workflow ćelel pe Ubuntu 26.04 le Node.js 26 thaj ćelel ni e testi, o build check thaj e validacia le datenge.
- `schema.json` na lel e na džanle ćhandura; `lang` si jekh sado ISO 639-3 kodo (e dialektura džan ande `dialect`) thaj `numeral` si jekh nevi kotor le ćhibako.
- O README maj na ginavel jekh planuimo scop: phenel so kerel e phurd thaj so na kerel dži akana.

## [0.1.0] - 2026-11-13

### Thodo
- Angluno skeleto: struktura, schema le datenge vaj e angluna misali, ghidura pala kontribucie ande oxto čhiba.
