# GLOSAR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 22.11.2026

🌐 https://glosar.chiuta.ro

> Słowniki offline języków mniejszościowych i zagrożonych, tworzone przez ich użytkowników.

Trade-free (bez komercyjnych powiązań): bez śledzenia, bez reklam, bez kont, działa offline.

## Stan

Alfa, nadaje się do użytku: pojedynczy plik `index.html` to słownik offline języka arumuńskiego, meglenorumuńskiego i romskiego (istrorumuński jest zadeklarowany, ale nie ma jeszcze haseł). Wyszukuje bez względu na znaki diakrytyczne, pokazuje, których z 50 podstawowych słów brakuje, pozwala dodawać słowa ze źródłem i nagraniem, eksportuje do TSV i Anki oraz tworzy plik wkładu, który `scripts/import_bundle.py` zamienia w pliki danych. 43 hasła startowe pochodzą z cytowanych stron publicznych i nie zostały sprawdzone przez użytkowników języków.

## Co robi

- Wyszukiwanie po słowie, wariancie lub znaczeniu (w dowolnym z ośmiu języków interfejsu), z pominięciem znaków diakrytycznych: wpisanie `tinti` znajduje `ținți`. Filtry według języka, wiarygodności (szkic, ze źródłem, zweryfikowane) i nagrań; każdy wynik pokazuje część mowy, dialekt, system pisowni, źródło i licencję oraz odtwarza nagranie.
- Pokrycie: tabela 50 podstawowych pojęć (liczby, rodzina, ciało, przyroda, cechy) pokazuje dla każdego języka, które słowa istnieją, a których brakuje; kliknięcie luki otwiera formularz dodawania z już wypełnionym pojęciem.
- Dodawanie: formularz, który sprawdza każde pole, ostrzega przed duplikatami, dodaje wiele słów z wklejonej listy oraz nagrywa lub wczytuje wymowę (Opus w Ogg lub WebM, najwyżej 50 KB); to, co dodasz, zostaje w przeglądarce, dopóki tego nie pobierzesz.
- Eksport: wszystko lub tylko własne wpisy jako TSV (otwiera się w arkuszu kalkulacyjnym) albo jako plik Anki (język, wiarygodność i pojęcie jako tagi) oraz plik wkładu, wraz z nagraniami, który możesz wysłać projektowi.
- Dane: jeden plik JSON na wpis w `data/dictionaries/`, indeks języków `data/languages.json` (kody ISO 639-3, dialekty, systemy pisowni) i lista `data/concepts.json`; interfejs w ośmiu językach, motyw ciemny i jasny, obsługa klawiatury, działa od szerokości 360 px; bez sieci, bez śledzenia.
- Można zainstalować jako aplikację; po pierwszej wizycie dostępny offline, gdy jest serwowany przez HTTPS (service worker przechowuje stronę; nic więcej nie jest zapisywane ani wysyłane). Otwarty z pobranego pliku działa tak samo, bez instalacji.

## Jak to działa

- `schema.json`, `languages.schema.json` i `concepts.schema.json` opisują dane; `scripts/validate.py` sprawdza każdy plik według nich oraz według reguł, których schemat nie wyrazi: nazwa pliku, odwołania do języków, dialektów, systemów pisowni i pojęć, adres internetowy dla `sourced` i recenzent dla `reviewed`, duplikaty oraz pliki audio (Opus w Ogg lub WebM, najwyżej 50 KB).
- `src/engine.mjs` to silnik (bez ekranu, bez sieci): reguła ujednolicania znaków używana do wyszukiwania i nazw plików, walidacja, ranking wyników, duplikaty, pokrycie, eksport TSV i Anki, plik wkładu oraz parser wklejanych list. `scripts/validate.py` i `scripts/import_bundle.py` stosują tę samą regułę ujednolicania; testy porównują obie wersje.
- `src/ui.js`, `src/i18n.mjs` i `src/app.css` to interfejs; `node scripts/build.mjs` buduje pojedynczy `index.html` z osadzonymi danymi i nagraniami z `audio/` (`--check` sprawdza, czy się zgadza).
- `npm test` uruchamia testy silnika, danych, skryptów Pythona, budowania i tekstów interfejsu; testy przeglądarkowe znajdują się w hubie. Rozwój wymaga Node.js 24 lub nowszego oraz Pythona 3 z `jsonschema`; sama strona potrzebuje tylko przeglądarki znającej ES2017.
- `manifest.webmanifest`, `sw.js` i ikony są tworzone przez `node scripts/build.mjs` za pomocą wspólnego zestawu (`pwa` w `src/app.json`); `--check` je również sprawdza, a `npm test` weryfikuje, czy manifest, wersja service workera i CSP zgadzają się ze stroną.

## Ograniczenia i czego nie robi

- Wbudowane listy to materiał startowy: liczebniki i kilka słów, każde wskazane do opublikowanego źródła (Wikipedia, Wikisłownik, słownik Angloromani na kratylos.org) i oznaczone jako „sourced”. Żaden użytkownik języka jeszcze ich nie sprawdził.
- Arumuński, meglenorumuński i romski mają tylko garstkę słów, istrorumuński żadnych. Podstawowa lista 50 pojęć jest dalece niepokryta (zob. zakładka „Coverage”).
- Systemy pisowni różnią się między źródłami i między użytkownikami: wpisy zapisują użyty system, a inne pisownie podają jako warianty. Wyszukiwanie pomija znaki diakrytyczne („tinti” znajduje „ținți”), ale nie wie, że dwie pisownie to to samo słowo, chyba że wskazuje to wariant.
- Nagrywanie wymaga przeglądarki nagrywającej w Opus (Chrome, Edge, Firefox). Safari nagrywa w innym formacie: użyj zamiast tego pliku Opus. Nagrania są ograniczone do 50 KB.
- To, co dodasz, jest przechowywane tylko w tej przeglądarce (localStorage, około 5 MB). Regularnie pobieraj swoje wkłady; wyczyszczenie danych przeglądarki je usuwa.
- Tłumaczenia interfejsu wykonano z pomocą asystenta AI i czekają na weryfikację przez native speakerów; nazwy pojęć istnieją tylko po angielsku i rumuńsku.

## Wnieś wkład w 5 minut

1. Zrób fork tego repozytorium.
2. Skopiuj `data/dictionaries/example.json` do `data/dictionaries/` i edytuj go.
3. Uruchom `python scripts/validate.py`.
4. Otwórz pull request — wkład w dane nie wymaga programowania.
5. Programowanie nie jest potrzebne: dodaj słowa na stronie (zakładka „Add”), pobierz plik wkładu i wyślij go w zgłoszeniu (issue) lub pull requeście; opiekun importuje go przez `python scripts/import_bundle.py` (zob. `docs/contributor-guide.md`).

## Dobre pierwsze zadania

Gotowe zadania znajdziesz w `ISSUES_GOOD_FIRST.md`.

## Licencja

Kod: MIT. Wniesione dane: podaj ich źródło; są wydane na tej samej licencji, chyba że plik stanowi inaczej.

## Wsparcie

Jeśli ten projekt jest przydatny, możesz [postawić mi kawę](https://buymeacoffee.com/echo.of.the.strings).

## Współtwórcy

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dopisz się przez `@all-contributors please add @you for data` w swoim pull requeście.
