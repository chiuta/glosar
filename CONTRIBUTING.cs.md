# Jak přispívat — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · **Čeština** · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verze: 0.2.1 · Naposledy aktualizováno: 2026-11-20

1. Forkněte tento repozitář.
2. Zkopírujte `data/dictionaries/example.json` do `data/dictionaries/` a upravte ho.
3. Spusťte `python scripts/validate.py`.
4. Otevřete pull request — datové příspěvky nevyžadují programování.

## Pravidla

- Jeden záznam = jeden soubor.
- Vždy uveďte zdroj.
- Přispívejte jen materiálem, který smíte legálně sdílet (žádný zkopírovaný text chráněný autorským právem).
- Buďte laskaví: viz Kodex chování.

## Přidávání slov a nahrávek

1. Otevřete stránku (`index.html`, nebo https://glosar.chiuta.ro) a přejděte na kartu „Přidat“: vyberte jazyk, napište slovo a jeho význam alespoň v jednom jazyce, zvolte slovní druh a přidejte dialekt a pravopisný systém, pokud je znáte.
2. Vždy uveďte zdroj: knihu nebo webovou stránku (s adresou), nebo mluvčího, od kterého jste slovo slyšeli. Záznam označte `sourced` jen tehdy, když jste ho zkopírovali z publikovaného zdroje, a `reviewed` jen tehdy, když ho potvrdil jiný mluvčí než vy a uvedl své jméno.
3. Pište jen to, co víte nebo můžete doložit; nikdy nedoplňujte mezeru z paměti u jazyka, kterým nemluvíte. Nereprodukujte slovník chráněný autorským právem (jednotlivá slova s uvedením zdroje jsou v pořádku; dlouhé seznamy a definice ne) a nahrávejte jen lidi, kteří souhlasili.
4. Volitelně slovo nahrajte (viz `docs/recording-guide.md`): Opus v Ogg nebo WebM, nejvýše 50 KB.
5. Stiskněte „Stáhnout vše“ a pošlete `glosar-contribution.json` v issue nebo pull requestu; správce spustí `python scripts/import_bundle.py glosar-contribution.json` a poté `python scripts/validate.py`.
6. Pokud dáváte přednost souborům, zkopírujte `data/dictionaries/example.json` do `data/dictionaries/<lang>-<headword>.json` (heslo bez diakritiky: `ruq-tinti.json`; druhý záznam se stejným heslem dostane `-2`), upravte ho a spusťte `python scripts/validate.py`.
7. Mluvčí nejvíc pomohou kontrolou úvodních záznamů a nahráním číslovek: otevřete issue s id záznamu (`rup-tsintsi`) a svou opravou. Podrobnosti v `docs/contributor-guide.md`.
