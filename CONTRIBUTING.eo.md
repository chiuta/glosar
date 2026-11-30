# Kontribui — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · **Esperanto** · [Latina](CONTRIBUTING.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 2026-11-20

1. Forku ĉi tiun deponejon.
2. Kopiu `data/dictionaries/example.json` en `data/dictionaries/` kaj redaktu ĝin.
3. Ruligu `python scripts/validate.py`.
4. Malfermu tirpeton (pull request) — datumaj kontribuoj ne bezonas programadon.

## Reguloj

- Unu ero = unu dosiero.
- Ĉiam citu fonton.
- Kontribuu nur materialon, kiun vi laŭleĝe rajtas kunhavigi (neniu kopiita kopirajtigita teksto).
- Estu afabla: vidu la Konduto-Kodon.

## Aldono de vortoj kaj registraĵoj

1. Malfermu la paĝon (`index.html`, aŭ https://glosar.chiuta.ro) kaj iru al la langeto “Add”: elektu la lingvon, skribu la vorton kaj ĝian signifon en almenaŭ unu lingvo, elektu la vortspecon kaj aldonu la dialekton kaj la literuman sistemon, se vi konas ilin.
2. Ĉiam donu la fonton: libron aŭ retpaĝon (kun ĝia adreso), aŭ la parolanton, de kiu vi aŭdis la vorton. Markku eron `sourced` nur kiam vi kopiis ĝin el publikigita fonto, kaj `reviewed` nur kiam alia parolanto ol vi konfirmis ĝin kaj donis sian nomon.
3. Skribu nur tion, kion vi scias aŭ povas citi; neniam plenigu mankon el memoro por lingvo, kiun vi ne parolas. Ne reproduktu kopirajtigitan vortaron (unuopaj vortoj kun ilia fonto estas bonaj; longaj listoj kaj difinoj ne), kaj registru nur homojn, kiuj konsentis.
4. Laŭvole registru la vorton (vidu `docs/recording-guide.md`): Opus en Ogg aŭ WebM, maksimume 50 KB.
5. Premu “Download everything” kaj sendu `glosar-contribution.json` en problemo (issue) aŭ tirpeto; prizorganto ruligas `python scripts/import_bundle.py glosar-contribution.json` kaj poste `python scripts/validate.py`.
6. Se vi preferas dosierojn, kopiu `data/dictionaries/example.json` al `data/dictionaries/<lang>-<headword>.json` (la ĉefvorto sen diakritaj signoj: `ruq-tinti.json`; dua ero kun la sama ĉefvorto ricevas `-2`), redaktu ĝin kaj ruligu `python scripts/validate.py`.
7. Parolantoj plej multe helpas per revizio de la komencaj eroj kaj registrado de la numeraloj: malfermu problemon kun la ero-identigilo (`rup-tsintsi`) kaj vian korekton. Detaloj en `docs/contributor-guide.md`.
