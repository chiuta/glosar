# Прінос — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · **Русиньскый язык** · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версія: 0.2.1 · Остатня актуалізація: 2026-11-20

1. Зробте fork того репозиторію.
2. Скопіруйте `data/dictionaries/example.json` до `data/dictionaries/` і єго едітуйте.
3. Пустіть `python scripts/validate.py`.
4. Отворте pull request — прінос даных не потребує кодованя.

## Правила

- Єден запис = єдна датотека.
- Все наведьте жрідло.
- Присперавайте лем матеріал, котры можете правно ділити (ніч скопірованого текст под авторскым правом).
- Будьте добры: видзте Кодекс поведіня.

## Додаваня слов і записів

1. Отворте сторінку (`index.html`, або https://glosar.chiuta.ro) і ідте на картку „Додати“: выберте язык, напишіте слово і єго значіня найменше у єднім языку, выберте часть мовы і додайте діалект і правописну сістему, кідь іх знате.
2. Все наведьте жрідло: книжку або веб-сторінку (з єй адресов), або ґоворячого, од котрого сте слово чули. Запис означте `sourced` лем кідь сте го скопіровали з выданого жрідла, а `reviewed` лем кідь го потвердзел ґоворячій окрем вас і подал своє мено.
3. Пишіте лем тото, што знате або можете цітовати; николи не выплньайте пропуск зо споминок про язык, котрым не ґоворите. Не репродукуйте словник під авторскым правом (єдны слова зо жрідлом су у порядку; долгы списки і дефініції не су), і записуйте лем людей, котры ся згодзели.
4. Опционално слово запишіте (видзте `docs/recording-guide.md`): Opus у Ogg або WebM, найвеце 50 KB.
5. Клікніте „Download everything“ і пошліте `glosar-contribution.json` у issue або pull request; зуправитель пущі `python scripts/import_bundle.py glosar-contribution.json` а потім `python scripts/validate.py`.
6. Кідь воліте датотекы, скопіруйте `data/dictionaries/example.json` до `data/dictionaries/<lang>-<headword>.json` (заглавне слово без діакрітік: `ruq-tinti.json`; другый запис зо тым самым заглавным словом достане `-2`), єго едітуйте і пустіть `python scripts/validate.py`.
7. Ґоворячі найвеце помогнуть, кідь переглядне початочны записы і запишуть чіслівникы: отворте issue з id запису (`rup-tsintsi`) і вашов справов. Детайлы у `docs/contributor-guide.md`.
