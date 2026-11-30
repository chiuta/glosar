# Մասնակցություն — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · **Հայերեն** · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Տարբերակ. 0.2.1 · Վերջին թարմացում. 2026-11-20

1. Fork արեք այս պահոցը։
2. Պատճենեք `data/dictionaries/example.json`-ը `data/dictionaries/`-ի մեջ և խմբագրեք այն։
3. Գործարկեք `python scripts/validate.py`։
4. Բացեք pull request. տվյալների ներդրումները ծրագրավորում չեն պահանջում։

## Կանոններ

- Մեկ գրառում = մեկ ֆայլ։
- Միշտ նշեք աղբյուր։
- Ներդրեք միայն այն նյութը, որը կարող եք օրինական կերպով կիսել (առանց պատճենված հեղինակային իրավունքով պաշտպանված տեքստի)։
- Եղեք բարի. տես Վարքագծի կանոնագիրքը։

## Բառերի և ձայնագրությունների ավելացում

1. Բացեք էջը (`index.html` կամ https://glosar.chiuta.ro) և գնացեք «Ավելացնել» ներդիր. ընտրեք լեզուն, գրեք բառը և նրա իմաստը առնվազն մեկ լեզվով, ընտրեք խոսքի մասը և ավելացրեք բարբառը և ուղղագրական համակարգը, եթե գիտեք։
2. Միշտ նշեք աղբյուրը. գիրք կամ վեբ էջ (հասցեով), կամ խոսողը, որից լսել եք բառը։ Գրառումը նշեք `sourced` միայն եթե այն պատճենել եք հրապարակված աղբյուրից, և `reviewed` միայն եթե ձեզնից բացի մեկ այլ խոսող այն հաստատել է և տվել իր անունը։
3. Գրեք միայն այն, ինչ գիտեք կամ կարող եք մեջբերել. երբեք բացը մի լրացրեք հիշողությունից այն լեզվի համար, որով չեք խոսում։ Մի վերարտադրեք հեղինակային իրավունքով պաշտպանված բառարան (առանձին բառերը իրենց աղբյուրով թույլատրելի են. երկար ցանկերը և սահմանումները՝ ոչ), և ձայնագրեք միայն համաձայնած մարդկանց։
4. Ըստ ցանկության ձայնագրեք բառը (տես `docs/recording-guide.md`). Opus՝ Ogg կամ WebM-ում, առավելագույնը 50 ԿԲ։
5. Սեղմեք «Ներբեռնել ամեն ինչ» և ուղարկեք `glosar-contribution.json`-ը issue-ով կամ pull request-ով. պահպանողը գործարկում է `python scripts/import_bundle.py glosar-contribution.json` և ապա `python scripts/validate.py`։
6. Եթե նախընտրում եք ֆայլեր, պատճենեք `data/dictionaries/example.json`-ը `data/dictionaries/<lang>-<headword>.json`-ի մեջ (գլխաբառը առանց դիակրիտիկների՝ `ruq-tinti.json`. նույն գլխաբառով երկրորդ գրառումը ստանում է `-2`), խմբագրեք այն և գործարկեք `python scripts/validate.py`։
7. Խոսողները կարող են ամենից շատ օգնել՝ վերանայելով մեկնարկային գրառումները և ձայնագրելով թվականները. բացեք issue՝ գրառման id-ով (`rup-tsintsi`) և ձեր ուղղմամբ։ Մանրամասները՝ `docs/contributor-guide.md`-ում։
