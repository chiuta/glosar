# GLOSAR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 2026-11-22

🌐 https://glosar.chiuta.ro

> Nekonektitaj vortaroj de malplimultaj kaj endanĝerigitaj lingvoj, kreitaj de iliaj parolantoj.

Trade-free (sen komercaj ligoj): sen spurado, sen reklamoj, sen kontoj, funkcias nekonektite.

## Stato

Alfa, uzebla: la unusola dosiero `index.html` estas nekonektita vortaro de la aromana, la meglenorumana kaj la romaa (romani) lingvoj (la istrorumana estas deklarita, sed ankoraŭ ne havas ĉefvortojn). Ĝi serĉas sen atento al diakritaj signoj, montras kiuj el 50 bazaj vortoj mankas, lasas aldoni vortojn kun fonto kaj registraĵo, eksportas al TSV kaj Anki, kaj produktas kontribuan dosieron, kiun `scripts/import_bundle.py` transformas en datumdosierojn. La 43 komencaj ĉefvortoj venas el citataj publikaj paĝoj kaj ne estis kontrolitaj de parolantoj.

## Kion ĝi faras

- Serĉo laŭ vorto, variaĵo aŭ senco (en iu ajn el la ok interfacaj lingvoj), sen atento al diakritaj signoj: tajpi `tinti` trovas `ținți`. Filtriloj laŭ lingvo, fidindeco (malneto, kun fonto, kontrolita) kaj registraĵoj; ĉiu rezulto montras la vortklason, dialekton, skribsistemon, fonton kaj licencon, kaj ludas la registraĵon.
- Kovro: tabelo de 50 bazaj konceptoj (nombroj, familio, korpo, naturo, ecoj) montras por ĉiu lingvo kiuj vortoj ekzistas kaj kiuj mankas; klako sur breĉo malfermas la aldonan formularon kun jam plenigita koncepto.
- Aldono: formularo, kiu kontrolas ĉiun kampon, avertas pri duobloj, aldonas multajn vortojn el algluita listo, kaj registras aŭ alŝutas prononcon (Opus en Ogg aŭ WebM, maksimume 50 KB); kion vi aldonas, restas en la retumilo ĝis vi elŝutos ĝin.
- Eksporto: ĉio aŭ nur viaj propraj enskriboj kiel TSV (malfermiĝas en kalkultabelo) aŭ kiel Anki-dosiero (lingvo, fidindeco kaj koncepto kiel etikedoj), kaj kontribua dosiero, kun la registraĵoj, kiun vi povas sendi al la projekto.
- Datumoj: unu JSON-dosiero por enskribo en `data/dictionaries/`, la lingva indekso `data/languages.json` (ISO 639-3-kodoj, dialektoj, skribsistemoj) kaj la listo `data/concepts.json`; interfaco en ok lingvoj, malhela kaj hela etosoj, klavaro, funkcias ekde larĝo de 360 px; sen reto, sen spurado.
- Instaleblas kiel apo kaj disponeblas nekonektite post la unua vizito, kiam servata per HTTPS (servolaboristo (service worker) konservas la paĝon; nenio alia estas konservata aŭ sendata). Malfermita el elŝutita dosiero ĝi funkcias same, sen instalo.

## Kiel ĝi funkcias

- `schema.json`, `languages.schema.json` kaj `concepts.schema.json` priskribas la datumojn; `scripts/validate.py` kontrolas ĉiun dosieron laŭ ili kaj laŭ la reguloj, kiujn skemo ne povas esprimi: la dosiernomo, referencoj al lingvoj, dialektoj, skribsistemoj kaj konceptoj, retadreso por `sourced` kaj kontrolinto por `reviewed`, duoblaĵoj, kaj la sondosieroj (Opus en Ogg aŭ WebM, maksimume 50 KB).
- `src/engine.mjs` estas la motoro (sen ekrano, sen reto): la unuigregulo de signoj uzata por serĉado kaj por dosiernomoj, validigo, vicigo de rezultoj, duoblaĵoj, kovro, eksporto al TSV kaj Anki, la kontribua dosiero kaj la analizilo de algluitaj listoj. `scripts/validate.py` kaj `scripts/import_bundle.py` aplikas la saman unuigregulon; la testoj komparas la du.
- `src/ui.js`, `src/i18n.mjs` kaj `src/app.css` estas la interfaco; `node scripts/build.mjs` konstruas la unusolan `index.html` kun enigitaj datumoj kaj la registraĵoj el `audio/` (`--check` kontrolas ke ĝi kongruas).
- `npm test` plenumas la testojn de la motoro, la datumoj, la Python-skriptoj, la konstruo kaj la interfacaj tekstoj; la retumilaj testoj troviĝas en la nabo (hub). Evoluigo postulas Node.js 24 aŭ pli novan kaj Python 3 kun `jsonschema`; la paĝo mem bezonas nur retumilon, kiu konas ES2017.
- `manifest.webmanifest`, `sw.js` kaj la piktogramoj estas produktataj de `node scripts/build.mjs` per la komuna ilaro (`pwa` en `src/app.json`); `--check` kontrolas ankaŭ ilin, kaj `npm test` kontrolas ke la manifesto, la versio de la servolaboristo kaj la CSP kongruas kun la paĝo.

## Limoj kaj kion ĝi ne faras

- La enkonstruitaj listoj estas komenca materialo: numeraloj kaj kelkaj vortoj, ĉiu spurita al publikigita fonto (Vikipedio, Vikivortaro, la vortaro Angloromani ĉe kratylos.org) kaj markita “sourced”. Neniu parolanto ankoraŭ kontrolis ilin.
- La aromana, la meglenorumana kaj la romaa havas nur manplenon da vortoj, la istrorumana ankoraŭ nenion. La baza listo de 50 konceptoj estas malproksime de kovrita (vidu la langeton “Coverage”).
- Skribsistemoj diferencas inter fontoj kaj inter parolantoj: enskriboj registras la uzatan sistemon kaj listigas aliajn skribojn kiel variaĵojn. La serĉo ignoras diakritajn signojn (“tinti” trovas “ținți”), sed ne scias ke du skriboj estas la sama vorto, krom se variaĵo tion diras.
- Registrado bezonas retumilon, kiu registras Opus (Chrome, Edge, Firefox). Safari registras en alia formato: uzu anstataŭe Opus-dosieron. Registraĵoj estas limigitaj al 50 KB.
- Kion vi aldonas, estas konservata nur en ĉi tiu retumilo (localStorage, ĉirkaŭ 5 MB). Elŝutu viajn kontribuojn regule; forviŝo de la retumilaj datumoj forigas ilin.
- La tradukoj de la interfaco estis faritaj per AI-asistanto kaj atendas kontrolon de denaskaj parolantoj; nomoj de konceptoj ekzistas nur en la angla kaj la rumana.

## Kontribuu en 5 minutoj

1. Forku ĉi tiun deponejon.
2. Kopiu `data/dictionaries/example.json` en `data/dictionaries/` kaj redaktu ĝin.
3. Rulu `python scripts/validate.py`.
4. Malfermu tirpeton (pull request) — datumaj kontribuoj ne postulas programadon.
5. Programado ne necesas: aldonu vortojn en la paĝo (langeto “Add”), elŝutu vian kontribuan dosieron kaj sendu ĝin en problemraporto (issue) aŭ tirpeto; prizorganto importas ĝin per `python scripts/import_bundle.py` (vidu `docs/contributor-guide.md`).

## Bonaj unuaj taskoj

Vidu `ISSUES_GOOD_FIRST.md` por pretaj taskoj.

## Licenco

Kodo: MIT. Kontribuitaj datumoj: indiku ilian fonton; ili estas eldonitaj sub la sama licenco, krom se la dosiero diras alie.

## Subteno

Se ĉi tiu projekto utilas, vi povas [aĉeti al mi kafon](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuantoj

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Aldonu vin per `@all-contributors please add @you for data` en via tirpeto.
