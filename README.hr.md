# GLOSAR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzija: 0.2.1 · Posljednje ažuriranje: 22. studenoga 2026.

🌐 https://glosar.chiuta.ro

> Izvanmrežni rječnici manjinskih i ugroženih jezika koje izrađuju njihovi govornici.

Bez trgovine (trade-free): bez praćenja, bez oglasa, bez računa, radi izvan mreže.

## Stanje

Alfa, upotrebljiva: jedina datoteka `index.html` izvanmrežni je rječnik arumunjskog, meglenorumunjskog i romskog jezika (istrorumunjski je najavljen, ali još nema nijednu natuknicu). Pretražuje bez obzira na dijakritičke znakove, pokazuje koje od 50 osnovnih riječi nedostaju, omogućuje dodavanje riječi s izvorom i snimkom, izvozi u TSV i Anki te stvara datoteku doprinosa koju `scripts/import_bundle.py` pretvara u podatkovne datoteke. 43 početne natuknice potječu s citiranih javnih stranica i govornici ih nisu pregledali.

## Što radi

- Pretraživanje po riječi, inačici ili značenju (na bilo kojem od osam jezika sučelja), bez obzira na dijakritičke znakove: upisivanjem `tinti` pronalazi se `ținți`. Filtri po jeziku, pouzdanosti (nacrt, s izvorom, pregledano) i snimkama; svaki rezultat prikazuje vrstu riječi, dijalekt, pravopisni sustav, izvor i licenciju te reproducira snimku.
- Pokrivenost: tablica od 50 osnovnih pojmova (brojevi, obitelj, tijelo, priroda, svojstva) za svaki jezik pokazuje koje riječi postoje, a koje nedostaju; klik na prazninu otvara obrazac za dodavanje s već ispunjenim pojmom.
- Dodavanje: obrazac koji provjerava svako polje, upozorava na duplikate, dodaje mnogo riječi iz zalijepljenog popisa te snima ili učitava izgovor (Opus u Oggu ili WebM-u, najviše 50 KB); ono što dodate ostaje u pregledniku dok ga ne preuzmete.
- Izvoz: sve ili samo vaše vlastite natuknice kao TSV (otvara se u proračunskoj tablici) ili kao datoteka Anki (jezik, pouzdanost i pojam kao oznake) te datoteka doprinosa, uključujući snimke, koju možete poslati projektu.
- Podaci: jedna datoteka JSON po natuknici u `data/dictionaries/`, kazalo jezika `data/languages.json` (kodovi ISO 639-3, dijalekti, pravopisni sustavi) i popis `data/concepts.json`; sučelje na osam jezika, tamna i svijetla tema, tipkovnica, radi od širine 360 px; bez mreže, bez praćenja.
- Može se instalirati kao aplikacija i dostupan je izvan mreže nakon prvog posjeta kada se poslužuje preko HTTPS-a (service worker čuva stranicu; ništa drugo se ne pohranjuje niti šalje). Otvoren iz preuzete datoteke radi jednako, bez instalacije.

## Kako radi

- `schema.json`, `languages.schema.json` i `concepts.schema.json` opisuju podatke; `scripts/validate.py` provjerava svaku datoteku prema njima i prema pravilima koja shema ne može izraziti: naziv datoteke, upućivanja na jezike, dijalekte, pravopisne sustave i pojmove, web-adresa za `sourced` i recenzent za `reviewed`, duplikati i audiodatoteke (Opus u Oggu ili WebM-u, najviše 50 KB).
- `src/engine.mjs` je jezgra (bez zaslona, bez mreže): pravilo svođenja koje se koristi za pretraživanje i nazive datoteka, provjera valjanosti, rangiranje rezultata, duplikati, pokrivenost, izvoz u TSV i Anki, datoteka doprinosa i analizator zalijepljenih popisa. `scripts/validate.py` i `scripts/import_bundle.py` primjenjuju isto pravilo svođenja; testovi ih uspoređuju.
- `src/ui.js`, `src/i18n.mjs` i `src/app.css` su sučelje; `node scripts/build.mjs` gradi jedinstveni `index.html` s ugrađenim podacima i snimkama iz `audio/` (`--check` provjerava podudara li se).
- `npm test` pokreće testove jezgre, podataka, Python skripti, gradnje i tekstova sučelja; testovi preglednika nalaze se u hub-u. Za razvoj su potrebni Node.js 24 ili noviji i Python 3 s `jsonschema`; sama stranica zahtijeva samo preglednik koji poznaje ES2017.
- `manifest.webmanifest`, `sw.js` i ikone proizvodi `node scripts/build.mjs` putem zajedničkog kompleta (`pwa` u `src/app.json`); `--check` i njih provjerava, a `npm test` provjerava podudaraju li se manifest, verzija service workera i CSP sa stranicom.

## Ograničenja i što ne radi

- Ugrađeni popisi početni su materijal: brojevi i nekoliko riječi, svaka s tragom do objavljenog izvora (Wikipedija, Wikirječnik, rječnik angloroma na kratylos.org) i označena kao „s izvorom”. Nijedan ih govornik još nije pregledao.
- Arumunjski, meglenorumunjski i romski imaju samo šaku riječi svaki, istrorumunjski još nijednu. Osnovni popis od 50 pojmova daleko je od pokrivenog (pogledajte karticu „Pokrivenost”).
- Pravopisni sustavi razlikuju se među izvorima i među govornicima: natuknice bilježe upotrijebljeni sustav, a ostale pravopise navode kao inačice. Pretraživanje zanemaruje dijakritičke znakove („tinti” pronalazi „ținți”), ali ne zna da su dva pravopisa ista riječ ako to ne navodi neka inačica.
- Snimanje zahtijeva preglednik koji snima Opus (Chrome, Edge, Firefox). Safari snima u drugom formatu: umjesto toga upotrijebite datoteku Opus. Snimke su ograničene na 50 KB.
- Ono što dodate pohranjuje se samo u ovom pregledniku (localStorage, oko 5 MB). Redovito preuzimajte svoje doprinose; brisanje podataka preglednika briše ih.
- Prijevodi sučelja izrađeni su uz pomoć AI asistenta i čekaju provjeru izvornih govornika; nazivi pojmova postoje samo na engleskom i rumunjskom.

## Doprinesite za 5 minuta

1. Napravite fork ovog repozitorija.
2. Kopirajte `data/dictionaries/example.json` u `data/dictionaries/` i uredite ga.
3. Pokrenite `python scripts/validate.py`.
4. Otvorite pull request — doprinosi podataka ne zahtijevaju programiranje.
5. Programiranje nije potrebno: dodajte riječi na stranici (kartica „Dodaj”), preuzmite svoju datoteku doprinosa i pošaljite je u issue ili pull requestu; održavatelj je uvozi pomoću `python scripts/import_bundle.py` (vidi `docs/contributor-guide.md`).

## Dobri prvi zadaci

Gotove zadatke potražite u `ISSUES_GOOD_FIRST.md`.

## Licencija

Kod: MIT. Doprinesjeni podaci: navedite njihov izvor; objavljuju se pod istom licencijom, osim ako datoteka ne kaže drukčije.

## Podrška

Ako vam je ovaj projekt koristan, možete [mi kupiti kavu](https://buymeacoffee.com/echo.of.the.strings).

## Suradnici

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodajte se tako da u svoj pull request napišete `@all-contributors please add @you for data`.
