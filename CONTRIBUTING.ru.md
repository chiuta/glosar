# Как внести вклад — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · **Русский** · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версия: 0.2.1 · Последнее обновление: 2026-11-20

1. Сделайте форк этого репозитория.
2. Скопируйте `data/dictionaries/example.json` в `data/dictionaries/` и отредактируйте его.
3. Выполните `python scripts/validate.py`.
4. Откройте запрос на слияние — вклад в данные не требует программирования.

## Правила

- Одна запись = один файл.
- Всегда указывайте источник.
- Вносите только тот материал, которым вы вправе делиться по закону (никакого скопированного текста, защищённого авторским правом).
- Будьте доброжелательны: см. Кодекс поведения.

## Добавление слов и записей

1. Откройте страницу (`index.html` или https://glosar.chiuta.ro) и перейдите на вкладку «Добавить»: выберите язык, напишите слово и его значение хотя бы на одном языке, выберите часть речи и добавьте диалект и систему орфографии, если вы их знаете.
2. Всегда указывайте источник: книгу или веб-страницу (с её адресом) либо носителя языка, от которого вы услышали слово. Помечайте запись как `sourced` только тогда, когда вы скопировали её из опубликованного источника, и как `reviewed` только тогда, когда носитель языка, не вы, подтвердил её и назвал своё имя.
3. Пишите только то, что вы знаете или можете подтвердить ссылкой; никогда не заполняйте пробел по памяти для языка, на котором вы не говорите. Не воспроизводите словарь, защищённый авторским правом (отдельные слова с источником допустимы; длинные списки и определения — нет), и записывайте только тех, кто согласился.
4. При желании запишите слово (см. `docs/recording-guide.md`): Opus в Ogg или WebM, не более 50 КБ.
5. Нажмите «Скачать всё» и отправьте `glosar-contribution.json` в задаче или запросе на слияние; сопровождающий выполняет `python scripts/import_bundle.py glosar-contribution.json`, а затем `python scripts/validate.py`.
6. Если вы предпочитаете файлы, скопируйте `data/dictionaries/example.json` в `data/dictionaries/<lang>-<headword>.json` (заглавное слово без диакритических знаков: `ruq-tinti.json`; вторая запись с тем же заглавным словом получает `-2`), отредактируйте его и выполните `python scripts/validate.py`.
7. Больше всего носители языка могут помочь, проверив стартовые записи и записав числительные: откройте задачу с идентификатором записи (`rup-tsintsi`) и вашим исправлением. Подробности в `docs/contributor-guide.md`.
