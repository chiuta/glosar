# Допринос — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · **Српски** · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Верзија: 0.2.1 · Последње ажурирање: 2026-11-20

1. Направите fork овог репозиторијума.
2. Копирајте `data/dictionaries/example.json` у `data/dictionaries/` и уредите га.
3. Покрените `python scripts/validate.py`.
4. Отворите pull request — доприноси подацима не захтевају програмирање.

## Правила

- Један унос = једна датотека.
- Увек наведите извор.
- Доприносите само материјалом који смете законито да делите (без копираног текста заштићеног ауторским правом).
- Будите љубазни: видети Кодекс понашања.

## Додавање речи и снимака

1. Отворите страницу (`index.html`, или https://glosar.chiuta.ro) и идите на картицу „Додај”: изаберите језик, упишите реч и њено значење на бар једном језику, изаберите врсту речи и додајте дијалект и правописни систем ако их знате.
2. Увек наведите извор: књигу или веб страницу (са њеном адресом), или говорника од кога сте чули реч. Унос означите као `sourced` само када сте га преписали из објављеног извора, а као `reviewed` само када га је потврдио говорник који нисте ви и навео своје име.
3. Пишите само оно што знате или можете да цитирате; никада не попуњавајте празнину из сећања за језик којим не говорите. Не репродукујте речник заштићен ауторским правом (појединачне речи са извором су у реду; дугачке листе и дефиниције нису), и снимајте само људе који су пристали.
4. По жељи снимите реч (видети `docs/recording-guide.md`): Opus у Ogg или WebM, највише 50 KB.
5. Притисните „Преузми све” и пошаљите `glosar-contribution.json` у issue или pull request; одржавалац покреће `python scripts/import_bundle.py glosar-contribution.json` а затим `python scripts/validate.py`.
6. Ако више волите датотеке, копирајте `data/dictionaries/example.json` у `data/dictionaries/<lang>-<headword>.json` (одредница без дијакритика: `ruq-tinti.json`; други унос са истом одредницом добија `-2`), уредите га и покрените `python scripts/validate.py`.
7. Говорници могу највише помоћи прегледом почетних уноса и снимањем бројева: отворите issue са идентификатором уноса (`rup-tsintsi`) и својом исправком. Детаљи у `docs/contributor-guide.md`.
