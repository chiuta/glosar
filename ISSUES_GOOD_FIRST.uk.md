# Перші прості задачі

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · **Українська** · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Попросити носіїв арумунської переглянути 11 початкових записів (`rup-*`), виправити їх і встановити `status: reviewed` із `reviewed_by`
- [ ] Попросити носіїв мегленорумунської так само переглянути 10 початкових записів (`ruq-*`)
- [ ] Попросити носіїв ромської переглянути 22 початкові записи (`rom-*`) і додати `dialect` кожної форми (джерела його не вказують)
- [ ] Додати перші записи істрорумунської (`ruo`) з опублікованого джерела, з його вебадресою (ніколи з пам'яті)
- [ ] Додати до `data/languages.json` ще одну мову меншини або таку, що перебуває під загрозою (код ISO 639-3, діалекти, системи правопису) із першим списком слів із цитованого джерела
- [ ] Розширити базовий список до 100 понять у `data/concepts.json` і додати назви понять французькою, італійською, іспанською, португальською, німецькою та угорською (вони є лише англійською та румунською)
- [ ] Записати десять числівників кожної мови за допомогою застосунку (Opus, до 50 КБ) і надіслати файл внеску (лише для мовців)
- [ ] Попросити носіїв мови переглянути тексти інтерфейсу в `src/i18n.mjs` (французька, італійська, іспанська, португальська, німецька, угорська); їх було написано за допомогою ШІ-асистента
- [ ] Додати до вкладки пошуку фільтр діалекту та фільтр системи правопису, з тестами
- [ ] Зробити так, щоб запис працював у Safari: записувати WAV на сторінці й кодувати його в Opus у JavaScript (без мережі, щонайбільше 50 КБ) або задокументувати команду `ffmpeg` у `docs/recording-guide.md`

Створіть їх усі на GitHub за допомогою `scripts/create_issues.sh` (потрібен CLI `gh`).
