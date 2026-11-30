# Լավ առաջին խնդիրներ

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · **Հայերեն** · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Խնդրել արոմաներեն խոսողներին վերանայել 11 մեկնարկային գրառումները (`rup-*`), ուղղել դրանք և սահմանել `status: reviewed` `reviewed_by`-ով
- [ ] Խնդրել մեգլենոռումիներեն խոսողներին նույն կերպ վերանայել 10 մեկնարկային գրառումները (`ruq-*`)
- [ ] Խնդրել ռոմանի խոսողներին վերանայել 22 մեկնարկային գրառումները (`rom-*`) և ավելացնել յուրաքանչյուր ձևի `dialect`-ը (աղբյուրները այն չեն տալիս)
- [ ] Ավելացնել առաջին իստրոռումիներեն (`ruo`) գրառումները հրապարակված աղբյուրից՝ նրա վեբ հասցեով (երբեք հիշողությունից)
- [ ] `data/languages.json`-ում ավելացնել ևս մեկ փոքրամասնության կամ վտանգված լեզու (ISO 639-3 կոդ, բարբառներ, ուղղագրական համակարգեր)՝ մեջբերված աղբյուրից առաջին բառացանկով
- [ ] `data/concepts.json`-ում հիմնական ցանկը ընդլայնել մինչև 100 հասկացություն և ավելացնել հասկացությունների անունները ֆրանսերեն, իտալերեն, իսպաներեն, պորտուգալերեն, գերմաներեն և հունգարերեն (դրանք կան միայն անգլերեն և ռումիներեն)
- [ ] Հավելվածով ձայնագրել յուրաքանչյուր լեզվի տասը թվականները (Opus, 50 ԿԲ-ից պակաս) և ուղարկել ներդրման ֆայլը (միայն խոսողներ)
- [ ] Խնդրել բնիկ խոսողներին վերանայել `src/i18n.mjs`-ի ինտերֆեյսի տեքստերը (ֆրանսերեն, իտալերեն, իսպաներեն, պորտուգալերեն, գերմաներեն, հունգարերեն). դրանք գրվել են արհեստական բանականության օգնականով
- [ ] Որոնման ներդիրում ավելացնել բարբառի և ուղղագրական համակարգի զտիչ՝ թեստերով
- [ ] Ձայնագրումը աշխատեցնել Safari-ում. ձայնագրել WAV էջում և JavaScript-ով կոդավորել Opus-ի (առանց ցանցի, առավելագույնը 50 ԿԲ), կամ փաստաթղթավորել `ffmpeg` հրաման `docs/recording-guide.md`-ում

Ստեղծեք դրանք բոլորը GitHub-ում `scripts/create_issues.sh`-ով (պահանջում է `gh` CLI)։
