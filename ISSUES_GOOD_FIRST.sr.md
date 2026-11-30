# Добри први задаци

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · **Српски** · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Нека говорници аромунског прегледају 11 почетних уноса (`rup-*`), исправе их и поставе `status: reviewed` са `reviewed_by`
- [ ] Нека говорници мегленорумунског на исти начин прегледају 10 почетних уноса (`ruq-*`)
- [ ] Нека говорници ромског прегледају 22 почетна уноса (`rom-*`) и додају `dialect` сваког облика (извори га не наводе)
- [ ] Додати прве истрорумунске (`ruo`) уносе из објављеног извора, са његовом веб адресом (никада из сећања)
- [ ] Додати још један мањински или угрожени језик у `data/languages.json` (ISO 639-3 код, дијалекти, правописни системи) са првом листом речи из цитираног извора
- [ ] Проширити основну листу на 100 појмова у `data/concepts.json` и додати називе појмова на француском, италијанском, шпанском, португалском, немачком и мађарском (постоје само на енглеском и румунском)
- [ ] Снимити десет бројева сваког језика помоћу апликације (Opus, испод 50 KB) и послати датотеку доприноса (само говорници)
- [ ] Нека изворни говорници прегледају текстове интерфејса у `src/i18n.mjs` (француски, италијански, шпански, португалски, немачки, мађарски); писани су уз помоћ AI асистента
- [ ] Додати филтер дијалекта и филтер правописног система на картицу претраге, са тестовима
- [ ] Омогућити снимање у Safari-ју: снимати WAV на страници и кодирати га у Opus у JavaScript-у (без мреже, највише 50 KB), или документовати `ffmpeg` команду у `docs/recording-guide.md`

Направите их све на GitHub-у помоћу `scripts/create_issues.sh` (потребан је `gh` CLI).
