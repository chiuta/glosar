# Good first issues

**English** · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Have Aromanian speakers review the 11 starter entries (`rup-*`), correct them and set `status: reviewed` with `reviewed_by`
- [ ] Have Megleno-Romanian speakers review the 10 starter entries (`ruq-*`) in the same way
- [ ] Have Romani speakers review the 22 starter entries (`rom-*`) and add the `dialect` of each form (the sources do not give it)
- [ ] Add the first Istro-Romanian (`ruo`) entries from a published source, with its web address (never from memory)
- [ ] Add another minority or endangered language to `data/languages.json` (ISO 639-3 code, dialects, spelling systems) with a first word list from a cited source
- [ ] Extend the basic list to 100 concepts in `data/concepts.json` and add the concept names in French, Italian, Spanish, Portuguese, German and Hungarian (they exist only in English and Romanian)
- [ ] Record the ten numerals of each language with the app (Opus, under 50 KB) and send the contribution file (speakers only)
- [ ] Have native speakers review the interface texts in `src/i18n.mjs` (French, Italian, Spanish, Portuguese, German, Hungarian); they were written with an AI assistant
- [ ] Add a dialect filter and a spelling-system filter to the search tab, with tests
- [ ] Make recording work in Safari: record WAV in the page and encode it to Opus in JavaScript (no network, at most 50 KB), or document an `ffmpeg` command in `docs/recording-guide.md`

Create them all on GitHub with `scripts/create_issues.sh` (needs the `gh` CLI).
