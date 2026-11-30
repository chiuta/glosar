# İştirak — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · **Qırımtatarca** · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versiya: 0.2.1 · Soñki yañılanuv: 2026-11-20

1. Bu depositoriyni fork et.
2. `data/dictionaries/example.json`'nı `data/dictionaries/` içine köçür ve tüzet.
3. `python scripts/validate.py` çalıştır.
4. Pull request aç — malümat iştiraki kodlamağa muhtac degil.

## Qaideler

- Bir yazı = bir dosye.
- Daima bir çeşme keltir.
- Yalıñız qanunen paylaşqanıñıznı iştirak ettiriñiz (köçürilgen avtor aqqı bar metin yoq).
- Meraametli ol: Code of Conduct'ke baq.

## Söz ve yazılar qoşmaq

1. Saifeni aç (`index.html`, yaki https://glosar.chiuta.ro) ve “Add” sekmesine bar: tilni sayla, sözni ve onıñ manasını eñ azı bir tilde yaz, söz türünü sayla, ve bilseñ, lehçeni ve imla sistemasını qoş.
2. Daima çeşmeni köster: bir kitap yaki veb saife (adresi ile), yaki sözni eşitkeniñ konuşuvcı. Yazını yalıñız neşir etilgen çeşmeden köçürgeniñde `sourced` olaraq işaretle, ve `reviewed` olaraq yalıñız sen degil, bir konuşuvcı onı tasdıqlap adını bergende.
3. Yalıñız bilgeniñni yaki keltire bilgeniñni yaz; konuşmağan tilniñ boşluğını aslâ hatırdan toldurma. Avtor aqqı bar lüğatnı tekrarlama (çeşmesi ile ayrı sözler yarar; uzun cedveller ve tarifler yaramay), ve yalıñız razı olğan insanlarnı yazıp al.
4. Saylav olaraq sözni yazıp al (`docs/recording-guide.md`'ge baq): Ogg yaki WebM içinde Opus, en çoq 50 KB.
5. “Download everything”'ni bas ve `glosar-contribution.json`'nı issue yaki pull request ile yolla; saqlayıcı `python scripts/import_bundle.py glosar-contribution.json` ve soñra `python scripts/validate.py` çalıştıra.
6. Dosyelerni tercih etseñ, `data/dictionaries/example.json`'nı `data/dictionaries/<lang>-<headword>.json`'ğa köçür (başlıq sözü diakritiklersiz: `ruq-tinti.json`; aynı başlıq sözlü ikinci yazığa `-2` berile), tüzet ve `python scripts/validate.py` çalıştır.
7. Konuşuvcılar eñ çoq başlanğıç yazılarnı tekşerip sanlarnı yazıp alıp yardım ete bile: yazınıñ id'si (`rup-tsintsi`) ve tüzetmeñiz ile issue aç. Teferruatlar `docs/contributor-guide.md` içinde.
