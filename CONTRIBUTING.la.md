# Contribuere — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · **Latina**

Versio: 0.2.1 · Ultima renovatio: 2026-11-20

1. Hoc repositorium fork.
2. `data/dictionaries/example.json` in `data/dictionaries/` copia et eum muta.
3. `python scripts/validate.py` curre.
4. Pull request aperi — contributiones datorum nullam programmationem requirunt.

## Regulae

- Una inscriptio = unus fasciculus.
- Semper fontem cita.
- Solum materiam confer quam licite communicare potes (nullus textus sub iure auctoris copiatus).
- Benignus esto: vide Codicem Conduct.

## Verba et recordationes addere

1. Paginam aperi (`index.html`, vel https://glosar.chiuta.ro) et ad tabulam “Add” vade: linguam elige, verbum et significationem eius in saltem una lingua scribe, partem orationis elige, et dialectum et systema orthographiae adde si noveris.
2. Semper fontem da: librum vel paginam interretialem (cum inscriptione eius), vel locutorem a quo verbum audivisti. Inscriptionem `sourced` signa solum cum ex fonte publicato copiasti, et `reviewed` solum cum locutor alius quam tu eam confirmavit et nomen suum dedit.
3. Solum scribe quae nosti vel citare potes; numquam lacunam ex memoria imple pro lingua quam non loqueris. Dictionarium sub iure auctoris ne reproducas (singula verba cum fonte licent; indices longi et definitiones non), et solum homines recordare qui consenserunt.
4. Optionaliter verbum recordare (vide `docs/recording-guide.md`): Opus in Ogg vel WebM, non plus 50 KB.
5. “Download everything” preme et `glosar-contribution.json` in issue vel pull request mitte; curator `python scripts/import_bundle.py glosar-contribution.json` et deinde `python scripts/validate.py` currit.
6. Si fasciculos mavis, `data/dictionaries/example.json` in `data/dictionaries/<lang>-<headword>.json` copia (caput sine diacriticis: `ruq-tinti.json`; secunda inscriptio cum eodem capite `-2` accipit), eum muta et `python scripts/validate.py` curre.
7. Locutores maxime iuvare possunt inscriptiones initiales recognoscendo et numeralia recordando: issue aperi cum id inscriptionis (`rup-tsintsi`) et correctione tua. Singula in `docs/contributor-guide.md`.
