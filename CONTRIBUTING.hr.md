# Doprinos — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · **Hrvatski** · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzija: 0.2.1 · Zadnje ažuriranje: 2026-11-20

1. Forkajte ovaj repozitorij.
2. Kopirajte `data/dictionaries/example.json` u `data/dictionaries/` i uredite ga.
3. Pokrenite `python scripts/validate.py`.
4. Otvorite pull request — doprinosi podacima ne zahtijevaju programiranje.

## Pravila

- Jedan unos = jedna datoteka.
- Uvijek navedite izvor.
- Doprinosite samo građom koju smijete zakonito dijeliti (bez kopiranog teksta zaštićenog autorskim pravom).
- Budite ljubazni: vidi Kodeks ponašanja.

## Dodavanje riječi i snimaka

1. Otvorite stranicu (`index.html` ili https://glosar.chiuta.ro) i idite na karticu „Add”: odaberite jezik, napišite riječ i njezino značenje na barem jednom jeziku, odaberite dio govora te dodajte dijalekt i pravopisni sustav ako ih znate.
2. Uvijek navedite izvor: knjigu ili web-stranicu (s adresom) ili govornika od kojeg ste čuli riječ. Unos označite kao `sourced` samo kada ste ga prepisali iz objavljenog izvora, a kao `reviewed` samo kada ga je potvrdio govornik koji niste vi i naveo svoje ime.
3. Pišite samo ono što znate ili možete navesti; nikada ne popunjavajte prazninu po sjećanju za jezik kojim ne govorite. Ne reproducirajte rječnik zaštićen autorskim pravom (pojedinačne riječi s izvorom su u redu; dugi popisi i definicije nisu) i snimajte samo osobe koje su pristale.
4. Neobavezno snimite riječ (vidi `docs/recording-guide.md`): Opus u Oggu ili WebM-u, najviše 50 KB.
5. Pritisnite „Download everything” i pošaljite `glosar-contribution.json` u issueu ili pull requestu; održavatelj pokreće `python scripts/import_bundle.py glosar-contribution.json`, a zatim `python scripts/validate.py`.
6. Ako više volite datoteke, kopirajte `data/dictionaries/example.json` u `data/dictionaries/<lang>-<headword>.json` (natuknica bez dijakritika: `ruq-tinti.json`; drugi unos s istom natuknicom dobiva `-2`), uredite ga i pokrenite `python scripts/validate.py`.
7. Govornici najviše mogu pomoći pregledom početnih unosa i snimanjem brojeva: otvorite issue s id-om unosa (`rup-tsintsi`) i svojim ispravkom. Pojedinosti u `docs/contributor-guide.md`.
