# Задачи для начинающих

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · **Русский** · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Попросить носителей арумынского проверить 11 стартовых записей (`rup-*`), исправить их и задать `status: reviewed` с `reviewed_by`
- [ ] Попросить носителей мегленорумынского таким же образом проверить 10 стартовых записей (`ruq-*`)
- [ ] Попросить носителей цыганского проверить 22 стартовые записи (`rom-*`) и добавить `dialect` для каждой формы (источники его не указывают)
- [ ] Добавить первые записи истрорумынского (`ruo`) из опубликованного источника с его веб-адресом (никогда по памяти)
- [ ] Добавить в `data/languages.json` ещё один язык меньшинства или язык, находящийся под угрозой исчезновения (код ISO 639-3, диалекты, системы орфографии) с первым списком слов из процитированного источника
- [ ] Расширить базовый список до 100 понятий в `data/concepts.json` и добавить названия понятий на французском, итальянском, испанском, португальском, немецком и венгерском (сейчас они есть только на английском и румынском)
- [ ] Записать десять числительных каждого языка с помощью приложения (Opus, менее 50 КБ) и отправить файл вклада (только носителям языка)
- [ ] Попросить носителей языка проверить тексты интерфейса в `src/i18n.mjs` (французский, итальянский, испанский, португальский, немецкий, венгерский); они написаны с помощью ИИ-ассистента
- [ ] Добавить на вкладку поиска фильтр по диалекту и фильтр по системе орфографии, с тестами
- [ ] Сделать так, чтобы запись работала в Safari: записывать WAV на странице и кодировать его в Opus на JavaScript (без сети, не более 50 КБ) либо описать команду `ffmpeg` в `docs/recording-guide.md`

Создайте их все на GitHub с помощью `scripts/create_issues.sh` (нужен `gh` CLI).
