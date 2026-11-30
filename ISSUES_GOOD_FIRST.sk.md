# Dobré prvé úlohy

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · **Slovenčina** · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Nechať hovoriacich aromunsky skontrolovať 11 úvodných záznamov (`rup-*`), opraviť ich a nastaviť `status: reviewed` s `reviewed_by`
- [ ] Nechať hovoriacich meglenorumunsky skontrolovať 10 úvodných záznamov (`ruq-*`) rovnakým spôsobom
- [ ] Nechať hovoriacich rómsky skontrolovať 22 úvodných záznamov (`rom-*`) a pridať `dialect` každého tvaru (zdroje ho neuvádzajú)
- [ ] Pridať prvé istrorumunské (`ruo`) záznamy z publikovaného zdroja, s jeho webovou adresou (nikdy z pamäti)
- [ ] Pridať ďalší menšinový alebo ohrozený jazyk do `data/languages.json` (kód ISO 639-3, dialekty, pravopisné systémy) s prvým zoznamom slov z citovaného zdroja
- [ ] Rozšíriť základný zoznam na 100 pojmov v `data/concepts.json` a pridať názvy pojmov vo francúzštine, taliančine, španielčine, portugalčine, nemčine a maďarčine (existujú iba v angličtine a rumunčine)
- [ ] Nahrať desať číslovok každého jazyka v aplikácii (Opus, pod 50 KB) a poslať súbor príspevku (iba hovoriaci)
- [ ] Nechať rodených hovoriacich skontrolovať texty rozhrania v `src/i18n.mjs` (francúzština, taliančina, španielčina, portugalčina, nemčina, maďarčina); boli napísané s pomocou AI asistenta
- [ ] Pridať do karty vyhľadávania filter dialektu a filter pravopisného systému, s testmi
- [ ] Zabezpečiť, aby nahrávanie fungovalo v Safari: nahrať WAV na stránke a zakódovať ho do Opus v JavaScripte (bez siete, najviac 50 KB), alebo zdokumentovať príkaz `ffmpeg` v `docs/recording-guide.md`

Vytvorte ich všetky na GitHub pomocou `scripts/create_issues.sh` (vyžaduje CLI `gh`).
