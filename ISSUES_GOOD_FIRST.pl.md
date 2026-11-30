# Dobre pierwsze zadania

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · **Polski** · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Poprosić osoby mówiące po arumuńsku o przejrzenie 11 wpisów startowych (`rup-*`), poprawienie ich i ustawienie `status: reviewed` z `reviewed_by`
- [ ] Poprosić osoby mówiące po megleno-rumuńsku o przejrzenie 10 wpisów startowych (`ruq-*`) w ten sam sposób
- [ ] Poprosić osoby mówiące po romsku o przejrzenie 22 wpisów startowych (`rom-*`) i dodanie `dialect` każdej formy (źródła go nie podają)
- [ ] Dodać pierwsze wpisy istro-rumuńskie (`ruo`) z opublikowanego źródła, z jego adresem WWW (nigdy z pamięci)
- [ ] Dodać do `data/languages.json` kolejny język mniejszościowy lub zagrożony (kod ISO 639-3, dialekty, systemy ortograficzne) z pierwszą listą słów z cytowanego źródła
- [ ] Rozszerzyć listę podstawową do 100 pojęć w `data/concepts.json` i dodać nazwy pojęć po francusku, włosku, hiszpańsku, portugalsku, niemiecku i węgiersku (istnieją tylko po angielsku i rumuńsku)
- [ ] Nagrać za pomocą aplikacji dziesięć liczebników każdego języka (Opus, poniżej 50 KB) i wysłać plik wkładu (tylko osoby mówiące)
- [ ] Poprosić rodzimych użytkowników języka o przejrzenie tekstów interfejsu w `src/i18n.mjs` (francuski, włoski, hiszpański, portugalski, niemiecki, węgierski); napisano je z asystentem AI
- [ ] Dodać do karty wyszukiwania filtr dialektu i filtr systemu ortograficznego, z testami
- [ ] Sprawić, by nagrywanie działało w Safari: nagrywać WAV na stronie i kodować do Opus w JavaScript (bez sieci, najwyżej 50 KB) albo udokumentować polecenie `ffmpeg` w `docs/recording-guide.md`

Utwórz je wszystkie na GitHubie za pomocą `scripts/create_issues.sh` (wymaga CLI `gh`).
