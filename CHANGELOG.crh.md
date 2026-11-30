# Deñişiklikler jurnalı

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · **Qırımtatarca** · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: brauzer saqlavnı bloklağanda yaki saqlav olmağanda (`localStorage`/`sessionStorage` hata ata yaki yoq), saife endi toqtamaq yerine vaqtlıq hafıza içi saqlav ile başlay; malümat saife qapatılğanda saqlanmay.
- fff-kit 1.8.1: kiçik idare elementlerini 44 px'ge büyütken qılavuz endi saife bedeniniñ ve ata elementniñ kenişligini de ölçey, şuña köre töşmeler sırası ekrandan çıqa almay (büyütüv grupnı pek keñ yapacaq olsa, grupa tiyilmey).

## [0.2.0] - 2026-11-17

### Added
- `src/engine.mjs` içinde motor: diakritiklerge diqqat etmeden sıralamalı qıdıruv, yazılarnıñ doğrulaması, tekrarlar, esas cedveliniñ qaplanuvı, TSV ve Anki ihracı, iştirak dosyesi ve yapıştırılğan cedvellerniñ ayrıştırıcısı.
- Cedvel programmaları içün TSV ihracı: `=`, `+`, `-` yaki `@` ile başlağan hücre aldına apostrof ala, şuña köre Excel yaki LibreOffice onı formula olaraq çalıştırmay (aqiqaten `-` ile başlağan söz içün şuña köre apostrof körüne); Anki dosyesi HTML'ni qaçıra.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` içinde interfeys: qıdıruv, qaplanuv, qoşuv (yazuv yaki yüklev ile), ihraç ve qılavuz; sekiz til, qara ve yaruq temalar, klaviatura, 360 px kenişlikten çalışa; qoşqanıñız brauzerde qala.
- Malümat: til indeksi `data/languages.json` (arumın, megleno-romen, istro-romen, romani, ISO 639-3 lehçeleri ve imla sistemaları ile), 50 esas añlayışnıñ cedveli `data/concepts.json` ve 43 başlanğıç yazı, er biri çeşme ile (Wikipedia, Wiktionary, Angloromani lüğatı); er çeşme içün lisenziya saası.
- `scripts/validate.py`: er dosyeni şemasına ve şemanıñ añlata almağan qaidelerine qarşı tekşere (dosye adı, bağlantılar, `sourced` ve `reviewed`, tekrarlar, en çoq 50 KB Opus ses); `scripts/import_bundle.py` iştirak dosyesini eç bir şeyni üstüne yazmadan malümat dosyelerine çevire.
- `docs/contributor-guide.md` ve `docs/recording-guide.md` (romence de): kodlamadan söz ve yazılar nasıl qoşulır.
- Sınavlar: `npm test` (motor, malümat, Python skriptleri, qurma ve interfeys metinleri) ve hub'daki brauzer sınavları (sekiz til, erişilebilirlik, düşmancıl saqlanğan vaziyet, ithal ve ihraç, kiçik ekranlar).
- `src/` ve `scripts/build.mjs`: yalğız `index.html` endi çeşmelerden, malümat ve yazılar ic qoyulıp qurula, ve `--check` onı tekşere.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz tilge tercime etildi.
- İngiliz, romen, fransız, italyan, ispan, portugal, alman ve macar tillerinde README: hal ve planlaştırılğan çevre bölükleri (`ISSUES_GOOD_FIRST.md`'den alınğan).
- Quralabile (PWA): `manifest.webmanifest`, `sw.js` ve ortaq qıt (`fff-kit/pwa`) tarafından yaratılğan işaretler; saife HTTPS üzerinden ilk ziyaretten soñra ofline çalışa.
### Changed
- Workflow Ubuntu 26.04'te Node.js 26 ile çalışa ve sınavlarnı, qurma tekşerüvini ve malümat doğrulamasını da çalıştıra.
- `schema.json` namälüm saalarnı reddete; `lang` — adiy ISO 639-3 kodı (lehçeler `dialect` içine kele) ve `numeral` yañı söz türü.
- README endi planlaştırılğan çevreni sanalamay: saifeniñ neni yapqanını ve daa neni yapmağanını tasvirley.

## [0.1.0] - 2026-11-13

### Added
- İptidaiy iskelet: qurulış, malümat şeması yaki ilk nümuneler, sekiz tilde iştirak qılavuzları.
