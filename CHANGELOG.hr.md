# Dnevnik promjena

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · **Hrvatski** · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kada preglednik blokira pohranu ili je nema (`localStorage`/`sessionStorage` bacaju iznimku ili nedostaju), stranica sada počinje s privremenom pohranom u memoriji umjesto da stane; podaci se ne čuvaju nakon zatvaranja stranice.
- fff-kit 1.8.1: vodič koji povećava male kontrole na 44 px sada mjeri i širinu tijela stranice i roditelja, pa red gumba više ne može iskliznuti sa zaslona (skupina se ne dira kada bi povećanje bilo preširoko).

## [0.2.0] - 2026-11-17

### Added
- Pogon u `src/engine.mjs`: pretraga bez obzira na dijakritike s rangiranjem, provjera unosa, duplikati, pokrivenost osnovnog popisa, izvoz TSV i Anki, datoteka doprinosa i parser za zalijepljene popise.
- Izvoz TSV za proračunske tablice: ćelija koja počinje s `=`, `+`, `-` ili `@` dobiva apostrof ispred, kako je Excel ili LibreOffice ne bi izvršio kao formulu (riječ koja doista počinje s `-` stoga prikazuje apostrof); datoteka Anki escapira HTML.
- Sučelje u `src/ui.js`, `src/i18n.mjs` i `src/app.css`: pretraga, pokrivenost, dodavanje (sa snimanjem ili učitavanjem), izvoz i vodič; osam jezika, tamna i svijetla tema, tipkovnica, radi od širine 360 px; ono što dodate ostaje u pregledniku.
- Podaci: indeks jezika `data/languages.json` (aromunski, meglenorumunjski, istrorumunjski, romski, s ISO 639-3 dijalektima i pravopisnim sustavima), popis od 50 osnovnih pojmova `data/concepts.json` i 43 početna unosa, svaki s izvorom (Wikipedija, Wikirječnik, rječnik Angloromani); polje licence za svaki izvor.
- `scripts/validate.py`: provjerava svaku datoteku prema njezinoj shemi i pravilima koja shema ne može izraziti (naziv datoteke, reference, `sourced` i `reviewed`, duplikati, Opus zvuk od najviše 50 KB); `scripts/import_bundle.py` pretvara datoteku doprinosa u podatkovne datoteke bez prepisivanja ičega.
- `docs/contributor-guide.md` i `docs/recording-guide.md` (također na rumunjskom): kako dodavati riječi i snimke bez programiranja.
- Testovi: `npm test` (pogon, podaci, Python skripte, izgradnja i tekstovi sučelja) i testovi preglednika u hubu (osam jezika, pristupačnost, zlonamjerno pohranjeno stanje, uvoz i izvoz, mali zasloni).
- `src/` i `scripts/build.mjs`: jedinstveni `index.html` sada se gradi iz izvora, s ugrađenim podacima i snimkama, a `--check` ga provjerava.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT prevedeni na svih osam jezika.
- README na engleskom, rumunjskom, francuskom, talijanskom, španjolskom, portugalskom, njemačkom i mađarskom: odjeljci o statusu i planiranom opsegu (izvedeni iz `ISSUES_GOOD_FIRST.md`).
- Instalabilno (PWA): `manifest.webmanifest`, `sw.js` i ikone koje generira zajednički komplet (`fff-kit/pwa`); stranica radi izvan mreže nakon prvog posjeta preko HTTPS-a.

### Changed
- Tijek rada radi na Ubuntu 26.04 s Node.js 26 i također pokreće testove, provjeru izgradnje i provjeru podataka.
- `schema.json` odbija nepoznata polja; `lang` je goli ISO 639-3 kôd (dijalekti idu u `dialect`), a `numeral` je novi dio govora.
- README više ne navodi planirani opseg: opisuje što stranica radi, a što još ne radi.

## [0.1.0] - 2026-11-13

### Added
- Početni kostur: struktura, shema podataka ili prvi primjeri, vodiči za doprinos na osam jezika.
