# Придонесување — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · **Македонски** · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Верзија: 0.2.1 · Последно ажурирање: 2026-11-20

1. Направете fork на ова складиште.
2. Копирајте го `data/dictionaries/example.json` во `data/dictionaries/` и уредете го.
3. Извршете `python scripts/validate.py`.
4. Отворете pull request — придонесите со податоци не бараат програмирање.

## Правила

- Еден запис = една датотека.
- Секогаш наведете извор.
- Придонесувајте само материјал што законски смеете да го споделите (без копиран текст заштитен со авторски права).
- Бидете љубезни: видете го Кодексот на однесување.

## Додавање зборови и снимки

1. Отворете ја страницата (`index.html`, или https://glosar.chiuta.ro) и одете на јазичето „Додај“: изберете јазик, напишете го зборот и неговото значење на барем еден јазик, изберете дел од говорот и додајте го дијалектот и правописниот систем ако ги знаете.
2. Секогаш наведете го изворот: книга или веб-страница (со нејзината адреса), или говорникот од кого сте го слушнале зборот. Означете запис како `sourced` само кога сте го препишале од објавен извор, а `reviewed` само кога го потврдил говорник различен од вас и го дал своето име.
3. Пишувајте само што знаете или можете да цитирате; никогаш не пополнувајте празнина по сеќавање за јазик што не го зборувате. Не репродуцирајте речник заштитен со авторски права (поединечни зборови со нивниот извор се во ред; долги списоци и дефиниции не се), и снимајте само луѓе што се согласиле.
4. По избор снимете го зборот (видете `docs/recording-guide.md`): Opus во Ogg или WebM, најмногу 50 KB.
5. Притиснете „Преземи сè“ и испратете `glosar-contribution.json` во issue или pull request; одржувач извршува `python scripts/import_bundle.py glosar-contribution.json` и потоа `python scripts/validate.py`.
6. Ако претпочитате датотеки, копирајте го `data/dictionaries/example.json` во `data/dictionaries/<lang>-<headword>.json` (одредницата без дијакритици: `ruq-tinti.json`; втор запис со иста одредница добива `-2`), уредете го и извршете `python scripts/validate.py`.
7. Говорниците најмногу можат да помогнат со прегледување на почетните записи и снимање на броевите: отворете issue со id на записот (`rup-tsintsi`) и вашата поправка. Детали во `docs/contributor-guide.md`.
