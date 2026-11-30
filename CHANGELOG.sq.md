# Ditari i ndryshimeve

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · **Shqip** · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formati: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kur shfletuesi bllokon ose nuk ka ruajtje (`localStorage`/`sessionStorage` hedhin gabim ose mungojnë), faqja tani niset me ruajtje të përkohshme në memorie në vend që të ndalojë; të dhënat nuk mbahen pasi faqja mbyllet.
- fff-kit 1.8.1: udhëzuesi që zmadhon kontrollet e vogla në 44 px tani mat edhe gjerësinë e trupit të faqes dhe të prindit, kështu që një rresht butonash nuk mund të dalë më jashtë ekranit (grupi lihet i paprekur kur zmadhimi do ta bënte shumë të gjerë).

## [0.2.0] - 2026-11-17

### Added
- Motori te `src/engine.mjs`: kërkim pa marrë parasysh diakritikët me renditje, validim i hyrjeve, dublikate, mbulim i listës bazë, eksport TSV dhe Anki, skedari i kontributit dhe analizuesi për lista të ngjitura.
- Eksport TSV për fletë llogaritjeje: një qelizë që fillon me `=`, `+`, `-` ose `@` merr një apostrof përpara, që Excel ose LibreOffice të mos e ekzekutojë si formulë (një fjalë që fillon vërtet me `-` prandaj shfaq apostrofin); skedari Anki i shpëton HTML-së.
- Ndërfaqja te `src/ui.js`, `src/i18n.mjs` dhe `src/app.css`: kërkim, mbulim, shtim (me regjistrim ose ngarkim), eksport dhe udhëzues; tetë gjuhë, tema të errët dhe të çelët, tastierë, funksionon nga 360 px gjerësi; çfarë shtoni mbetet në shfletues.
- Të dhëna: indeksi i gjuhëve `data/languages.json` (arumanishte, meglenorumanishte, istrorumanishte, romani, me dialekte ISO 639-3 dhe sisteme drejtshkrimi), lista e 50 koncepteve bazë `data/concepts.json` dhe 43 hyrje fillestare, secila me një burim (Wikipedia, Wiktionary, fjalori Angloromani); një fushë licence për çdo burim.
- `scripts/validate.py`: kontrollon çdo skedar kundrejt skemës dhe rregullave që një skemë nuk i shpreh (emri i skedarit, referencat, `sourced` dhe `reviewed`, dublikatet, audio Opus më së shumti 50 KB); `scripts/import_bundle.py` e kthen një skedar kontributi në skedarë të dhënash pa mbishkruar asgjë.
- `docs/contributor-guide.md` dhe `docs/recording-guide.md` (edhe në rumanisht): si të shtohen fjalë dhe regjistrime pa programim.
- Teste: `npm test` (motori, të dhënat, skriptet Python, ndërtimi dhe tekstet e ndërfaqes) dhe teste shfletuesi në hub (tetë gjuhë, qasshmëri, gjendje e ruajtur armiqësore, import dhe eksport, ekrane të vegjël).
- `src/` dhe `scripts/build.mjs`: `index.html` i vetëm tani ndërtohet nga burimet, me të dhënat dhe regjistrimet të ngulitura, dhe `--check` e verifikon.
- ISSUES_GOOD_FIRST dhe CODE_OF_CONDUCT u përkthyen në të tetë gjuhët.
- README në anglisht, rumanisht, frëngjisht, italisht, spanjisht, portugalisht, gjermanisht dhe hungarisht: seksionet e gjendjes dhe të shtrirjes së planifikuar (nga `ISSUES_GOOD_FIRST.md`).
- I instalueshëm (PWA): `manifest.webmanifest`, `sw.js` dhe ikona të gjeneruara nga kiti i përbashkët (`fff-kit/pwa`); faqja funksionon jashtë linje pas vizitës së parë mbi HTTPS.

### Changed
- Workflow-ja ekzekutohet në Ubuntu 26.04 me Node.js 26 dhe ekzekuton edhe testet, kontrollin e ndërtimit dhe validimin e të dhënave.
- `schema.json` refuzon fusha të panjohura; `lang` është kod i zhveshur ISO 639-3 (dialektet shkojnë te `dialect`) dhe `numeral` është pjesë e re e ligjëratës.
- README nuk liston më shtrirje të planifikuar: përshkruan çfarë bën faqja dhe çfarë nuk bën ende.

## [0.1.0] - 2026-11-13

### Added
- Skeleti fillestar: struktura, skema e të dhënave ose shembujt e parë, udhëzues kontributi në tetë gjuhë.
