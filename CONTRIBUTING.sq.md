# Kontribut — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · **Shqip** · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versioni: 0.2.1 · Përditësuar së fundi: 2026-11-20

1. Bëni fork të këtij depoje.
2. Kopjoni `data/dictionaries/example.json` te `data/dictionaries/` dhe redaktojeni.
3. Ekzekutoni `python scripts/validate.py`.
4. Hapni një pull request — kontributet e të dhënave nuk kërkojnë programim.

## Rregullat

- Një hyrje = një skedar.
- Citoni gjithmonë një burim.
- Kontribuoni vetëm material që mund ta ndani ligjërisht (pa tekst të kopjuar me të drejta autori).
- Jini të sjellshëm: shihni Kodin e Sjelljes.

## Shtimi i fjalëve dhe regjistrimeve

1. Hapni faqen (`index.html`, ose https://glosar.chiuta.ro) dhe shkoni te skeda “Shto”: zgjidhni gjuhën, shkruani fjalën dhe kuptimin e saj në të paktën një gjuhë, zgjidhni pjesën e ligjëratës, dhe shtoni dialektin dhe sistemin e drejtshkrimit nëse i dini.
2. Jepni gjithmonë burimin: një libër ose faqe web (me adresën e saj), ose folësin nga i cili e dëgjuat fjalën. Shënojeni një hyrje `sourced` vetëm kur e keni kopjuar nga një burim i botuar, dhe `reviewed` vetëm kur një folës tjetër nga ju e ka konfirmuar dhe ka dhënë emrin e tij.
3. Shkruani vetëm çfarë dini ose mund të citoni; mos e plotësoni kurrë një boshllëk nga kujtesa për një gjuhë që nuk e flisni. Mos riprodhoni një fjalor me të drejta autori (fjalë të vetme me burimin e tyre lejohen; lista të gjata dhe përkufizime jo), dhe regjistroni vetëm njerëz që kanë pranuar.
4. Opsionalisht regjistroni fjalën (shih `docs/recording-guide.md`): Opus në Ogg ose WebM, më së shumti 50 KB.
5. Shtypni “Shkarko gjithçka” dhe dërgoni `glosar-contribution.json` në një issue ose pull request; një mirëmbajtës ekzekuton `python scripts/import_bundle.py glosar-contribution.json` dhe pastaj `python scripts/validate.py`.
6. Nëse preferoni skedarë, kopjoni `data/dictionaries/example.json` te `data/dictionaries/<lang>-<headword>.json` (fjala kryesore pa diakritikë: `ruq-tinti.json`; një hyrje e dytë me të njëjtën fjalë kryesore merr `-2`), redaktojeni dhe ekzekutoni `python scripts/validate.py`.
7. Folësit mund të ndihmojnë më shumë duke rishikuar hyrjet fillestare dhe duke regjistruar numëratorët: hapni një issue me identifikuesin e hyrjes (`rup-tsintsi`) dhe korrigjimin tuaj. Detaje te `docs/contributor-guide.md`.
