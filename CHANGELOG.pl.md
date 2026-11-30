# Dziennik zmian

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · **Polski** · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Zmieniono
- fff-kit 1.8.1: gdy przeglądarka blokuje pamięć lub jej nie ma (`localStorage`/`sessionStorage` zgłaszają błąd lub nie istnieją), strona startuje teraz z tymczasową pamięcią w RAM zamiast się zatrzymać; dane nie są zachowywane po zamknięciu strony.
- fff-kit 1.8.1: przewodnik powiększający małe kontrolki do 44 px mierzy teraz także szerokość treści strony i elementu nadrzędnego, więc rząd przycisków nie może już wyjść poza ekran (grupa pozostaje nietknięta, gdy powiększenie uczyniłoby ją zbyt szeroką).

## [0.2.0] - 2026-11-17

### Dodano
- Silnik w `src/engine.mjs`: wyszukiwanie bez względu na znaki diakrytyczne z rankingiem, walidacja wpisów, duplikaty, pokrycie listy podstawowej, eksport TSV i Anki, plik wkładu oraz parser wklejanych list.
- Eksport TSV do arkuszy kalkulacyjnych: komórka zaczynająca się od `=`, `+`, `-` lub `@` dostaje apostrof na początku, aby Excel lub LibreOffice nie uruchomił jej jako formuły (słowo, które naprawdę zaczyna się od `-`, pokazuje więc apostrof); plik Anki zabezpiecza HTML.
- Interfejs w `src/ui.js`, `src/i18n.mjs` i `src/app.css`: wyszukiwanie, pokrycie, dodawanie (z nagraniem lub przesłaniem), eksport i przewodnik; osiem języków, ciemny i jasny motyw, klawiatura, działa od szerokości 360 px; to, co dodasz, zostaje w przeglądarce.
- Dane: indeks języków `data/languages.json` (arumuński, megleno-rumuński, istro-rumuński, romski, z dialektami ISO 639-3 i systemami ortograficznymi), lista 50 podstawowych pojęć `data/concepts.json` i 43 wpisy startowe, każdy ze źródłem (Wikipedia, Wiktionary, słownik Angloromani); pole licencji dla każdego źródła.
- `scripts/validate.py`: sprawdza każdy plik względem jego schematu i reguł, których schemat nie wyrazi (nazwa pliku, odwołania, `sourced` i `reviewed`, duplikaty, dźwięk Opus do 50 KB); `scripts/import_bundle.py` zamienia plik wkładu na pliki danych, niczego nie nadpisując.
- `docs/contributor-guide.md` i `docs/recording-guide.md` (także po rumuńsku): jak dodawać słowa i nagrania bez programowania.
- Testy: `npm test` (silnik, dane, skrypty Python, budowanie i teksty interfejsu) oraz testy przeglądarkowe w hubie (osiem języków, dostępność, wrogi zapisany stan, import i eksport, małe ekrany).
- `src/` i `scripts/build.mjs`: pojedynczy `index.html` jest teraz budowany ze źródeł, z osadzonymi danymi i nagraniami, a `--check` go weryfikuje.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT przetłumaczone na wszystkie osiem języków.
- README po angielsku, rumuńsku, francusku, włosku, hiszpańsku, portugalsku, niemiecku i węgiersku: sekcje stanu i planowanego zakresu (wywiedzione z `ISSUES_GOOD_FIRST.md`).
- Możliwość instalacji (PWA): `manifest.webmanifest`, `sw.js` i ikony wygenerowane przez wspólny zestaw (`fff-kit/pwa`); strona działa offline po pierwszej wizycie przez HTTPS.

### Zmieniono
- Workflow działa na Ubuntu 26.04 z Node.js 26 i uruchamia także testy, sprawdzenie budowy i walidację danych.
- `schema.json` odrzuca nieznane pola; `lang` to czysty kod ISO 639-3 (dialekty trafiają do `dialect`), a `numeral` jest nową częścią mowy.
- README nie wymienia już planowanego zakresu: opisuje, co strona robi, a czego jeszcze nie robi.

## [0.1.0] - 2026-11-13

### Dodano
- Początkowy szkielet: struktura, schemat danych lub pierwsze przykłady, przewodniki dla współtwórców w ośmiu językach.
