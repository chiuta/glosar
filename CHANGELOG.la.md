# Acta mutationum

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · **Latina**

Forma: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: cum navigatrum repositorium impedit vel non habet (`localStorage`/`sessionStorage` errorem iaciunt vel desunt), pagina nunc cum repositorio temporario in memoria incipit pro eo quod sisteretur; data post paginam clausam non servantur.
- fff-kit 1.8.1: ductus qui parva instrumenta regendi ad 44 px amplificat nunc etiam latitudinem corporis paginae et parentis metitur, ita ut series pulsatorum e screen excurrere iam non possit (grex intactus relinquitur cum amplificatio eum nimis latum faceret).

## [0.2.0] - 2026-11-17

### Added
- Motor in `src/engine.mjs`: quaestio sine respectu diacriticorum cum ordinatione, validatio inscriptionum, duplicata, operimentum indicis fundamentalis, exportatio TSV et Anki, fasciculus contributionis et parser pro indicibus inserto.
- Exportatio TSV pro tabulis calculi: cella quae incipit cum `=`, `+`, `-` vel `@` apostrophum ante se accipit, ut Excel vel LibreOffice eam ut formulam non currat (verbum quod vere cum `-` incipit igitur apostrophum ostendit); fasciculus Anki HTML effugit.
- Interfacies in `src/ui.js`, `src/i18n.mjs` et `src/app.css`: quaestio, operimentum, additio (cum recordatione vel depositione), exportatio et ductus; octo linguae, themata obscura et clara, tabulatum, ab latitudine 360 px operatur; quae addis in navigatro manent.
- Data: index linguarum `data/languages.json` (Aromanica, Megleno-Romanica, Istro-Romanica, Romani, cum dialectis ISO 639-3 et systematibus orthographiae), index 50 notionum fundamentalium `data/concepts.json` et 43 inscriptiones initiales, quaeque cum fonte (Wikipedia, Wiktionary, dictionarium Angloromani); campus licentiae pro quoque fonte.
- `scripts/validate.py`: quemque fasciculum contra schema suum et regulas quas schema exprimere non potest inspicit (nomen fasciculi, referentiae, `sourced` et `reviewed`, duplicata, audio Opus non maius 50 KB); `scripts/import_bundle.py` fasciculum contributionis in fasciculos datorum vertit nihil supra scribens.
- `docs/contributor-guide.md` et `docs/recording-guide.md` (etiam Romanice): quomodo verba et recordationes sine programmatione addantur.
- Probationes: `npm test` (motor, data, scripta Python, aedificatio et textus interfaciei) et probationes navigatri in hub (octo linguae, accessibilitas, status servatus hostilis, importatio et exportatio, parvi screen).
- `src/` et `scripts/build.mjs`: unicum `index.html` nunc ex fontibus aedificatur, cum datis et recordationibus insertis, et `--check` id verificat.
- ISSUES_GOOD_FIRST et CODE_OF_CONDUCT in omnes octo linguas translata.
- README Anglice, Romanice, Gallice, Italice, Hispanice, Lusitane, Theodisce et Hungarice: sectiones de statu et ambitu disposito (ex `ISSUES_GOOD_FIRST.md` derivatae).
- Installabile (PWA): `manifest.webmanifest`, `sw.js` et icones a kit communi generatae (`fff-kit/pwa`); pagina post primam visitationem per HTTPS offline operatur.

### Changed
- Fluxus operis in Ubuntu 26.04 cum Node.js 26 currit et etiam probationes, inspectionem aedificationis et validationem datorum currit.
- `schema.json` campos ignotos recusat; `lang` est codex ISO 639-3 nudus (dialecti in `dialect` eunt) et `numeral` est nova pars orationis.
- README non iam ambitum dispositum enumerat: describit quid pagina faciat et quid nondum faciat.

## [0.1.0] - 2026-11-13

### Added
- Schema initiale: structura, schema datorum vel primae exempla, ductus contributionis in octo linguis.
