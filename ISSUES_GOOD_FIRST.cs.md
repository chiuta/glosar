# Úlohy vhodné pro začátek

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · **Čeština** · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Nechat mluvčí arumunštiny zkontrolovat 11 úvodních záznamů (`rup-*`), opravit je a nastavit `status: reviewed` s `reviewed_by`
- [ ] Nechat mluvčí meglenorumunštiny zkontrolovat stejným způsobem 10 úvodních záznamů (`ruq-*`)
- [ ] Nechat mluvčí romštiny zkontrolovat 22 úvodních záznamů (`rom-*`) a doplnit `dialect` každého tvaru (zdroje ho neuvádějí)
- [ ] Přidat první záznamy istrorumunštiny (`ruo`) z publikovaného zdroje, s jeho webovou adresou (nikdy z paměti)
- [ ] Přidat do `data/languages.json` další menšinový nebo ohrožený jazyk (kód ISO 639-3, dialekty, pravopisné systémy) s prvním seznamem slov z citovaného zdroje
- [ ] Rozšířit základní seznam na 100 pojmů v `data/concepts.json` a doplnit názvy pojmů ve francouzštině, italštině, španělštině, portugalštině, němčině a maďarštině (existují jen v angličtině a rumunštině)
- [ ] Nahrát deset číslovek každého jazyka pomocí aplikace (Opus, pod 50 KB) a poslat soubor příspěvku (jen mluvčí)
- [ ] Nechat rodilé mluvčí zkontrolovat texty rozhraní v `src/i18n.mjs` (francouzština, italština, španělština, portugalština, němčina, maďarština); byly napsány s pomocí AI asistenta
- [ ] Přidat na kartu vyhledávání filtr dialektu a filtr pravopisného systému, s testy
- [ ] Zprovoznit nahrávání v Safari: nahrávat WAV na stránce a zakódovat ho do Opus v JavaScriptu (bez sítě, nejvýše 50 KB), nebo zdokumentovat příkaz `ffmpeg` v `docs/recording-guide.md`

Všechny je vytvoříte na GitHubu pomocí `scripts/create_issues.sh` (vyžaduje CLI `gh`).
