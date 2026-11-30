# Prispievanie — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · **Slovenčina** · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzia: 0.2.1 · Naposledy aktualizované: 2026-11-20

1. Forknite tento repozitár.
2. Skopírujte `data/dictionaries/example.json` do `data/dictionaries/` a upravte ho.
3. Spustite `python scripts/validate.py`.
4. Otvorte pull request — dátové príspevky nevyžadujú programovanie.

## Pravidlá

- Jeden záznam = jeden súbor.
- Vždy uveďte zdroj.
- Prispievajte iba materiálom, ktorý môžete legálne zdieľať (žiadny skopírovaný text chránený autorským právom).
- Buďte láskaví: pozri Kódex správania.

## Pridávanie slov a nahrávok

1. Otvorte stránku (`index.html`, alebo https://glosar.chiuta.ro) a prejdite na kartu „Add“: vyberte jazyk, napíšte slovo a jeho význam aspoň v jednom jazyku, zvoľte slovný druh a pridajte dialekt a pravopisný systém, ak ich poznáte.
2. Vždy uveďte zdroj: knihu alebo webovú stránku (s adresou), alebo hovoriaceho, od ktorého ste slovo počuli. Záznam označte `sourced` iba vtedy, keď ste ho skopírovali z publikovaného zdroja, a `reviewed` iba vtedy, keď ho potvrdil iný hovoriaci než vy a uviedol svoje meno.
3. Píšte iba to, čo viete alebo môžete citovať; nikdy nedopĺňajte medzeru z pamäti pre jazyk, ktorým nehovoríte. Nereprodukujte slovník chránený autorským právom (jednotlivé slová s ich zdrojom sú v poriadku; dlhé zoznamy a definície nie) a nahrávajte iba ľudí, ktorí súhlasili.
4. Voliteľne slovo nahrajte (pozri `docs/recording-guide.md`): Opus v Ogg alebo WebM, najviac 50 KB.
5. Stlačte „Download everything“ a pošlite `glosar-contribution.json` v issue alebo pull requeste; správca spustí `python scripts/import_bundle.py glosar-contribution.json` a potom `python scripts/validate.py`.
6. Ak uprednostňujete súbory, skopírujte `data/dictionaries/example.json` do `data/dictionaries/<lang>-<headword>.json` (heslo bez diakritiky: `ruq-tinti.json`; druhý záznam s rovnakým heslom dostane `-2`), upravte ho a spustite `python scripts/validate.py`.
7. Hovoriaci najviac pomôžu kontrolou úvodných záznamov a nahrávaním číslovok: otvorte issue s id záznamu (`rup-tsintsi`) a svojou opravou. Podrobnosti v `docs/contributor-guide.md`.
