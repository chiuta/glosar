# Dobri prvi zadaci

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · **Hrvatski** · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Neka govornici aromunskog pregledaju 11 početnih unosa (`rup-*`), isprave ih i postave `status: reviewed` s `reviewed_by`
- [ ] Neka govornici meglenorumunjskog na isti način pregledaju 10 početnih unosa (`ruq-*`)
- [ ] Neka govornici romskog pregledaju 22 početna unosa (`rom-*`) i dodaju `dialect` svakog oblika (izvori ga ne navode)
- [ ] Dodati prve unose istrorumunjskog (`ruo`) iz objavljenog izvora, s njegovom web-adresom (nikada po sjećanju)
- [ ] Dodati još jedan manjinski ili ugroženi jezik u `data/languages.json` (ISO 639-3 kôd, dijalekti, pravopisni sustavi) s prvim popisom riječi iz navedenog izvora
- [ ] Proširiti osnovni popis na 100 pojmova u `data/concepts.json` i dodati nazive pojmova na francuskom, talijanskom, španjolskom, portugalskom, njemačkom i mađarskom (postoje samo na engleskom i rumunjskom)
- [ ] Snimiti deset brojeva svakog jezika pomoću aplikacije (Opus, ispod 50 KB) i poslati datoteku doprinosa (samo govornici)
- [ ] Neka izvorni govornici pregledaju tekstove sučelja u `src/i18n.mjs` (francuski, talijanski, španjolski, portugalski, njemački, mađarski); napisani su uz AI asistenta
- [ ] Dodati filtar dijalekta i filtar pravopisnog sustava na karticu pretrage, s testovima
- [ ] Omogućiti snimanje u Safariju: snimati WAV na stranici i kodirati ga u Opus u JavaScriptu (bez mreže, najviše 50 KB) ili dokumentirati naredbu `ffmpeg` u `docs/recording-guide.md`

Sve ih stvorite na GitHubu pomoću `scripts/create_issues.sh` (treba CLI `gh`).
