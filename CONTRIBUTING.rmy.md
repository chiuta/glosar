# Kontribucia — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · **Romani čhib** · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versia: 0.2.1 · Palutno paruvipe: 2026-11-20

1. Fork-in kaja repozitorie.
2. Kopiin `data/dictionaries/example.json` ande `data/dictionaries/` thaj paruv les.
3. Ćel `python scripts/validate.py`.
4. Putr jekh pull request — e kontribucie le datenge na kamen programiba.

## Rukha

- Jekh rindo = jekh fișieri.
- Sagda ćhin jekh sursa.
- Del numa material save šaj te des legalo (bi kopiime lilvara le autoreskere zakonenca).
- Av lašo: dikh o Code of Conduct.

## Te thos lava thaj ramome glasura

1. Putr e phurd (`index.html`, vaj https://glosar.chiuta.ro) thaj dža ke tab “Add”: alosar e čhib, ramo o lav thaj lesko ćaćipe ande jekh čhib sa tikno, alosar e kotor le ćhibako, thaj thov o dialekto thaj o ramipaskoro sistemo te džanes len.
2. Sagda de e sursa: jekh lil vaj jekh web phurd (lesko adresa), vaj o vorbitori katar save šundan o lav. Markin jekh rindo `sourced` numa kana kopiisardan les katar jekh publikime sursa, thaj `reviewed` numa kana jekh vorbitori avereso sar tu pačardja les thaj dija peskro anav.
3. Ramo numa so džanes vaj šaj te ćhines; ni kana na pherav jekh than katar o godi pala jekh čhib save na vorbines. Ma kopiin jekh lavustik le autoreskere zakonenca (korkore lava le sursasa si lašo; lungo listi thaj definicie na si), thaj ramo glasura numa katar manuša save mukhle.
4. Opcionalo ramo o lav ando glaso (dikh `docs/recording-guide.md`): Opus ande Ogg vaj WebM, dži ke 50 KB.
5. Ladž “Download everything” thaj bičhal `glosar-contribution.json` ande jekh issue vaj jekh pull request; jekh maintainer ćelel `python scripts/import_bundle.py glosar-contribution.json` thaj atunči `python scripts/validate.py`.
6. Te kames maj lašes fișierura, kopiin `data/dictionaries/example.json` ke `data/dictionaries/<lang>-<headword>.json` (o headword bi diakritice: `ruq-tinti.json`; jekh dujto rindo le isto headword lel `-2`), paruv les thaj ćel `python scripts/validate.py`.
7. E vorbitorura šaj te ažutin maj but te dikhen e angluna rindura thaj te ramon e numera: putr jekh issue le id le rinduresko (`rup-tsintsi`) thaj tiro ladžaripe. Detaliuri ande `docs/contributor-guide.md`.
