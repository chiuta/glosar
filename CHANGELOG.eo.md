# Ŝanĝaro

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · **Esperanto** · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kiam la retumilo blokas aŭ mankas konservejon (`localStorage`/`sessionStorage` ĵetas eraron aŭ mankas), la paĝo nun startas per provizora konservejo en memoro anstataŭ halti; datumoj ne restas post la fermo de la paĝo.
- fff-kit 1.8.1: la gvidilo, kiu pligrandigas malgrandajn kontrolojn al 44 px, nun mezuras ankaŭ la larĝon de la paĝa korpo kaj de la gepatro, tiel ke vico de butonoj ne plu povas elflui el la ekrano (la grupo restas netuŝita, kiam pligrandigo igus ĝin tro larĝa).

## [0.2.0] - 2026-11-17

### Added
- La motoro en `src/engine.mjs`: serĉo sen konsidero de diakritaj signoj kun rangado, validigo de eroj, duoblaĵoj, kovro de la baza listo, eksporto TSV kaj Anki, la kontribua dosiero kaj la analizilo por algluitaj listoj.
- Eksporto TSV por kalkultabeloj: ĉelo, kiu komenciĝas per `=`, `+`, `-` aŭ `@`, ricevas apostrofon antaŭe, por ke Excel aŭ LibreOffice ne ruligu ĝin kiel formulon (vorto, kiu vere komenciĝas per `-`, do montras la apostrofon); la dosiero Anki eskapas HTML.
- La interfaco en `src/ui.js`, `src/i18n.mjs` kaj `src/app.css`: serĉo, kovro, aldono (kun registrado aŭ alŝuto), eksporto kaj gvidilo; ok lingvoj, malhelaj kaj helaj temoj, klavaro, funkcias ekde larĝo 360 px; kion vi aldonas, restas en la retumilo.
- Datumoj: la lingva indekso `data/languages.json` (arumana, meglenorumana, istrorumana, romaa, kun dialektoj de ISO 639-3 kaj literumaj sistemoj), la listo de 50 bazaj konceptoj `data/concepts.json` kaj 43 komencaj eroj, ĉiu kun fonto (Vikipedio, Vikivortaro, la vortaro Angloromani); licenca kampo por ĉiu fonto.
- `scripts/validate.py`: kontrolas ĉiun dosieron kontraŭ ĝia skemo kaj la regulojn, kiujn skemo ne povas esprimi (dosiernomo, referencoj, `sourced` kaj `reviewed`, duoblaĵoj, Opus-sono de maksimume 50 KB); `scripts/import_bundle.py` konvertas kontribuan dosieron en datumdosierojn sen surskribi ion.
- `docs/contributor-guide.md` kaj `docs/recording-guide.md` (ankaŭ en la rumana): kiel aldoni vortojn kaj registraĵojn sen programado.
- Testoj: `npm test` (la motoro, la datumoj, la Python-skriptoj, la konstruo kaj la interfacaj tekstoj) kaj retumilaj testoj en la hub (ok lingvoj, alirebleco, malamika konservita stato, importo kaj eksporto, malgrandaj ekranoj).
- `src/` kaj `scripts/build.mjs`: la unuopa `index.html` nun estas konstruita el la fontoj, kun enigitaj datumoj kaj registraĵoj, kaj `--check` kontrolas ĝin.
- ISSUES_GOOD_FIRST kaj CODE_OF_CONDUCT tradukitaj en ĉiujn ok lingvojn.
- README en la angla, rumana, franca, itala, hispana, portugala, germana kaj hungara: sekcioj pri stato kaj planita amplekso (derivitaj el `ISSUES_GOOD_FIRST.md`).
- Instalebla (PWA): `manifest.webmanifest`, `sw.js` kaj piktogramoj generitaj de la komuna ilaro (`fff-kit/pwa`); la paĝo funkcias senrete post la unua vizito per HTTPS.

### Changed
- La laborfluo funkcias sur Ubuntu 26.04 kun Node.js 26 kaj ankaŭ ruligas la testojn, la konstrukontrolon kaj la datuman validigon.
- `schema.json` rifuzas nekonatajn kampojn; `lang` estas nuda kodo ISO 639-3 (dialektoj iras en `dialect`) kaj `numeral` estas nova vortspeco.
- La README ne plu listigas planitan amplekson: ĝi priskribas, kion la paĝo faras kaj kion ĝi ankoraŭ ne faras.

## [0.1.0] - 2026-11-13

### Added
- Komenca skeleto: strukturo, datuma skemo aŭ unuaj ekzemploj, kontribuaj gvidiloj en ok lingvoj.
