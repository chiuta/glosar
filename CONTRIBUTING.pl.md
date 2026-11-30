# Współtworzenie — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · **Polski** · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 2026-11-20

1. Zrób fork tego repozytorium.
2. Skopiuj `data/dictionaries/example.json` do `data/dictionaries/` i edytuj go.
3. Uruchom `python scripts/validate.py`.
4. Otwórz pull request — wkład w dane nie wymaga programowania.

## Zasady

- Jeden wpis = jeden plik.
- Zawsze podawaj źródło.
- Wnoś tylko materiał, którym wolno Ci legalnie się dzielić (żadnego kopiowanego tekstu chronionego prawem autorskim).
- Bądź uprzejmy: zob. Kodeks postępowania.

## Dodawanie słów i nagrań

1. Otwórz stronę (`index.html` lub https://glosar.chiuta.ro) i przejdź do karty „Dodaj": wybierz język, wpisz słowo i jego znaczenie w co najmniej jednym języku, wybierz część mowy i dodaj dialekt oraz system ortograficzny, jeśli je znasz.
2. Zawsze podawaj źródło: książkę lub stronę WWW (z jej adresem) albo osobę mówiącą, od której usłyszałeś słowo. Oznacz wpis jako `sourced` tylko wtedy, gdy skopiowałeś go z opublikowanego źródła, a jako `reviewed` tylko wtedy, gdy potwierdziła go inna niż Ty osoba mówiąca i podała swoje imię i nazwisko.
3. Pisz tylko to, co wiesz lub możesz zacytować; nigdy nie wypełniaj luki z pamięci w języku, którym nie mówisz. Nie powielaj słownika chronionego prawem autorskim (pojedyncze słowa ze źródłem są w porządku; długie listy i definicje nie), i nagrywaj tylko osoby, które się zgodziły.
4. Opcjonalnie nagraj słowo (zob. `docs/recording-guide.md`): Opus w Ogg lub WebM, najwyżej 50 KB.
5. Naciśnij „Pobierz wszystko" i wyślij `glosar-contribution.json` w zgłoszeniu lub pull requeście; opiekun uruchamia `python scripts/import_bundle.py glosar-contribution.json`, a następnie `python scripts/validate.py`.
6. Jeśli wolisz pliki, skopiuj `data/dictionaries/example.json` do `data/dictionaries/<lang>-<headword>.json` (hasło bez znaków diakrytycznych: `ruq-tinti.json`; drugi wpis z tym samym hasłem dostaje `-2`), edytuj go i uruchom `python scripts/validate.py`.
7. Osoby mówiące mogą pomóc najbardziej, przeglądając wpisy startowe i nagrywając liczebniki: otwórz zgłoszenie z identyfikatorem wpisu (`rup-tsintsi`) i swoją poprawką. Szczegóły w `docs/contributor-guide.md`.
