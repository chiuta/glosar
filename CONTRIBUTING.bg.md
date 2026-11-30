# Принос — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · **Български** · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версия: 0.2.1 · Последно обновяване: 2026-11-20

1. Направете fork на това хранилище.
2. Копирайте `data/dictionaries/example.json` в `data/dictionaries/` и го редактирайте.
3. Изпълнете `python scripts/validate.py`.
4. Отворете pull request — приносът на данни не изисква програмиране.

## Правила

- Един запис = един файл.
- Винаги цитирайте източник.
- Допринасяйте само материал, който можете законно да споделяте (без копиран текст, защитен с авторско право).
- Бъдете любезни: вижте Кодекса за поведение.

## Добавяне на думи и записи

1. Отворете страницата (`index.html`, или https://glosar.chiuta.ro) и преминете към раздела „Добавяне“: изберете езика, напишете думата и значението ѝ поне на един език, изберете частта на речта и добавете диалекта и правописната система, ако ги знаете.
2. Винаги посочвайте източника: книга или уеб страница (с адреса ѝ), или говорителят, от когото сте чули думата. Отбелязвайте запис като `sourced` само когато сте го копирали от публикуван източник, и като `reviewed` само когато друг говорител освен вас го е потвърдил и е дал името си.
3. Пишете само онова, което знаете или можете да цитирате; никога не запълвайте празнина по памет за език, който не говорите. Не възпроизвеждайте речник, защитен с авторско право (отделни думи с източника им са допустими; дълги списъци и определения не са), и записвайте само хора, които са се съгласили.
4. По желание запишете думата (вижте `docs/recording-guide.md`): Opus в Ogg или WebM, най-много 50 KB.
5. Натиснете „Изтегли всичко“ и изпратете `glosar-contribution.json` в issue или pull request; поддържащият изпълнява `python scripts/import_bundle.py glosar-contribution.json` и после `python scripts/validate.py`.
6. Ако предпочитате файлове, копирайте `data/dictionaries/example.json` в `data/dictionaries/<lang>-<headword>.json` (заглавната дума без диакритични знаци: `ruq-tinti.json`; втори запис със същата заглавна дума получава `-2`), редактирайте го и изпълнете `python scripts/validate.py`.
7. Говорителите могат да помогнат най-много, като прегледат началните записи и запишат числителните: отворете issue с идентификатора на записа (`rup-tsintsi`) и вашата корекция. Подробности в `docs/contributor-guide.md`.
