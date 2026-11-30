# Подходящи първи задачи

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · **Български** · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Нека говорители на арумънски прегледат 11-те начални записа (`rup-*`), да ги поправят и да зададат `status: reviewed` с `reviewed_by`
- [ ] Нека говорители на мегленорумънски прегледат по същия начин 10-те начални записа (`ruq-*`)
- [ ] Нека говорители на ромски прегледат 22-та начални записа (`rom-*`) и добавят `dialect` на всяка форма (източниците не го дават)
- [ ] Добавете първите записи на истрорумънски (`ruo`) от публикуван източник, с уеб адреса му (никога по памет)
- [ ] Добавете друг малцинствен или застрашен език в `data/languages.json` (код по ISO 639-3, диалекти, правописни системи) с първи списък от думи от цитиран източник
- [ ] Разширете основния списък до 100 понятия в `data/concepts.json` и добавете имената на понятията на френски, италиански, испански, португалски, немски и унгарски (съществуват само на английски и румънски)
- [ ] Запишете десетте числителни на всеки език с приложението (Opus, под 50 KB) и изпратете файла с принос (само говорители)
- [ ] Нека носители на езика прегледат текстовете на интерфейса в `src/i18n.mjs` (френски, италиански, испански, португалски, немски, унгарски); те са написани с помощта на ИИ асистент
- [ ] Добавете филтър по диалект и филтър по правописна система в раздела за търсене, с тестове
- [ ] Накарайте записването да работи в Safari: записвайте WAV в страницата и го кодирайте в Opus с JavaScript (без мрежа, най-много 50 KB), или документирайте команда `ffmpeg` в `docs/recording-guide.md`

Създайте ги всички в GitHub с `scripts/create_issues.sh` (изисква `gh` CLI).
