# Участь у проєкті — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · **Українська** · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версія: 0.2.1 · Останнє оновлення: 2026-11-20

1. Зробіть форк цього репозиторію.
2. Скопіюйте `data/dictionaries/example.json` до `data/dictionaries/` і відредагуйте його.
3. Запустіть `python scripts/validate.py`.
4. Відкрийте pull request — внески даних не потребують програмування.

## Правила

- Один запис = один файл.
- Завжди вказуйте джерело.
- Вносьте лише матеріал, яким ви можете законно ділитися (без скопійованого тексту, захищеного авторським правом).
- Будьте привітні: див. Кодекс поведінки.

## Додавання слів і записів

1. Відкрийте сторінку (`index.html` або https://glosar.chiuta.ro) і перейдіть на вкладку «Додати»: оберіть мову, напишіть слово та його значення щонайменше однією мовою, виберіть частину мови й додайте діалект і систему правопису, якщо знаєте їх.
2. Завжди вказуйте джерело: книгу чи вебсторінку (з її адресою) або мовця, від якого ви почули слово. Позначайте запис як `sourced` лише тоді, коли ви скопіювали його з опублікованого джерела, і як `reviewed` лише тоді, коли його підтвердив інший мовець, ніж ви, і назвав своє ім'я.
3. Пишіть лише те, що знаєте або можете процитувати; ніколи не заповнюйте прогалину з пам'яті для мови, якою ви не розмовляєте. Не відтворюйте словник, захищений авторським правом (окремі слова з їхнім джерелом можна; довгі списки й визначення ні), і записуйте лише людей, які на це погодилися.
4. За бажанням запишіть слово (див. `docs/recording-guide.md`): Opus в Ogg або WebM, щонайбільше 50 КБ.
5. Натисніть «Завантажити все» і надішліть `glosar-contribution.json` у задачі або pull request; супровідник запускає `python scripts/import_bundle.py glosar-contribution.json`, а потім `python scripts/validate.py`.
6. Якщо ви віддаєте перевагу файлам, скопіюйте `data/dictionaries/example.json` до `data/dictionaries/<lang>-<headword>.json` (заголовне слово без діакритичних знаків: `ruq-tinti.json`; другий запис з тим самим заголовним словом отримує `-2`), відредагуйте його й запустіть `python scripts/validate.py`.
7. Найбільше допомогти мовці можуть, переглянувши початкові записи й записавши числівники: відкрийте задачу з ідентифікатором запису (`rup-tsintsi`) і вашим виправленням. Подробиці в `docs/contributor-guide.md`.
