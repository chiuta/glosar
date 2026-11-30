# Добри први задачи

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · **Македонски** · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Нека аромански говорници ги прегледаат 11-те почетни записи (`rup-*`), да ги поправат и да поставуваат `status: reviewed` со `reviewed_by`
- [ ] Нека мегленорумунски говорници ги прегледаат 10-те почетни записи (`ruq-*`) на ист начин
- [ ] Нека ромски говорници ги прегледаат 22-те почетни записи (`rom-*`) и да го додадат `dialect` на секоја форма (изворите не го даваат)
- [ ] Додајте ги првите истрорумунски (`ruo`) записи од објавен извор, со неговата веб-адреса (никогаш по сеќавање)
- [ ] Додајте уште еден малцински или загрозен јазик во `data/languages.json` (ISO 639-3 код, дијалекти, правописни системи) со прв список зборови од цитиран извор
- [ ] Проширете го основниот список на 100 поими во `data/concepts.json` и додајте ги имињата на поимите на француски, италијански, шпански, португалски, германски и унгарски (постојат само на англиски и романски)
- [ ] Снимете ги десетте броеви на секој јазик со апликацијата (Opus, под 50 KB) и испратете ја датотеката за придонес (само говорници)
- [ ] Нека мајчини говорници ги прегледаат текстовите на интерфејсот во `src/i18n.mjs` (француски, италијански, шпански, португалски, германски, унгарски); напишани се со AI-асистент
- [ ] Додајте филтер по дијалект и филтер по правописен систем во јазичето за пребарување, со тестови
- [ ] Направете снимањето да работи во Safari: снимајте WAV во страницата и кодирајте го во Opus во JavaScript (без мрежа, најмногу 50 KB), или документирајте команда `ffmpeg` во `docs/recording-guide.md`

Создајте ги сите на GitHub со `scripts/create_issues.sh` (потребен е `gh` CLI).
