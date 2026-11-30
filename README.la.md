# GLOSAR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

Editio: 0.2.1 · Ultimo renovatum: 2026-11-22

🌐 https://glosar.chiuta.ro

> Lexica sine nexu ad rete pro linguis minoritatum et periclitantibus, ab ipsis locutoribus condita.

Trade-free (sine nexibus mercatoriis): sine vestigatione, sine publicitate, sine rationibus, sine nexu ad rete operatur.

## Status

Alpha, usui aptum: unicum fasciculum `index.html` est lexicon sine nexu ad rete linguae Aromanicae, Megleno-Romanicae et Romanicae (Romani) (lingua Istro-Romanica declarata est, sed adhuc lemmata non habet). Quaerit sine respectu signorum diacriticorum, ostendit quae ex quinquaginta verbis fundamentalibus desint, sinit verba addi cum fonte et sono recepto, in formas TSV et Anki exportat, et fasciculum collationis conficit quem `scripts/import_bundle.py` in fasciculos datorum vertit. Quadraginta tria lemmata initialia ex paginis publicis citatis veniunt neque a locutoribus recognita sunt.

## Quid faciat

- Quaestio per verbum, variantem vel significationem (in quavis ex octo linguis interfaciei), signis diacriticis neglectis: scribendo `tinti` invenitur `ținți`. Filtra per linguam, fidem (adumbratum, cum fonte, recognitum) et sonos receptos; omnis eventus partem orationis, dialectum, rationem orthographicam, fontem et licentiam ostendit et sonum recepti reddit.
- Amplitudo: tabula quinquaginta notionum fundamentalium (numeri, familia, corpus, natura, qualitates) pro unaquaque lingua ostendit quae verba exstent et quae desint; pressio in lacunam formam addendi aperit, notione iam completa.
- Additio: forma quae omnem campum examinat, de duplicatis monet, multa verba ex indice insito addit, et pronuntiationem recipit vel imponit (Opus in Ogg vel WebM, ad summum 50 KB); quod addis in navigatro manet donec id deponas.
- Exportatio: omnia vel solum tua lemmata ut TSV (in tabula calculatoria aperitur) vel ut fasciculum Anki (lingua, fides et notio ut notae), et fasciculum collationis, sonis receptis inclusis, quem ad inceptum mittere potes.
- Data: unus fasciculus JSON pro lemmate in `data/dictionaries/`, index linguarum `data/languages.json` (codices ISO 639-3, dialecti, rationes orthographicae) et index `data/concepts.json`; interfacies octo linguis, themata obscurum et lucidum, tabulatum clavium, operatur ab latitudine 360 px; sine rete, sine vestigatione.
- Ut applicatio installari potest et post primam visitationem sine nexu ad rete praesto est cum per HTTPS praebetur (service worker paginam servat; nihil aliud servatur aut mittitur). Ex fasciculo deposito apertum eodem modo operatur, sine installatione.

## Quomodo operetur

- `schema.json`, `languages.schema.json` et `concepts.schema.json` data describunt; `scripts/validate.py` omnem fasciculum secundum ea examinat et secundum regulas quas schema exprimere non potest: nomen fasciculi, relationes ad linguas, dialectos, rationes orthographicas et notiones, inscriptionem interretialem pro `sourced` et recognitorem pro `reviewed`, duplicata, et fasciculos sonoros (Opus in Ogg vel WebM, ad summum 50 KB).
- `src/engine.mjs` est machina (sine tabula, sine rete): regula litterarum aequandarum quae ad quaerendum et ad nomina fasciculorum adhibetur, validatio, ordo eventuum, duplicata, amplitudo, exportatio TSV et Anki, fasciculus collationis et analysator indicum insitorum. `scripts/validate.py` et `scripts/import_bundle.py` eandem regulam aequandi adhibent; probationes utrumque comparant.
- `src/ui.js`, `src/i18n.mjs` et `src/app.css` sunt interfacies; `node scripts/build.mjs` unicum `index.html` construit cum datis et sonis ex `audio/` insertis (`--check` verificat ut congruat).
- `npm test` probationes machinae, datorum, scriptorum Python, constructionis et textuum interfaciei exsequitur; probationes navigatri in centro (hub) sunt. Evolutio Node.js 24 vel recentius et Python 3 cum `jsonschema` requirit; ipsa pagina tantum navigatrum requirit quod ES2017 intellegat.
- `manifest.webmanifest`, `sw.js` et icones a `node scripts/build.mjs` per instrumentum commune creantur (`pwa` in `src/app.json`); `--check` ea quoque verificat, et `npm test` examinat ut manifestum, versio service worker et CSP cum pagina congruant.

## Fines et quae non faciat

- Indices insiti materia initialis sunt: numeralia et pauca verba, quodque ad fontem editum relatum (Vicipaedia, Victionarium, lexicon Angloromani apud kratylos.org) et “sourced” notatum. Nullus locutor ea adhuc recognovit.
- Aromanica, Megleno-Romanica et Romanica (Romani) paucissima verba habent, Istro-Romanica nulla adhuc. Index fundamentalis quinquaginta notionum longe abest ab eo ut impleatur (vide tabulam “Coverage”).
- Rationes orthographicae inter fontes et inter locutores differunt: lemmata rationem adhibitam notant et alias scripturas ut varia enumerant. Quaestio signa diacritica neglegit (“tinti” invenit “ținți”), sed nescit duas scripturas idem verbum esse, nisi varians id dicit.
- Receptio soni navigatrum requirit quod Opus recipiat (Chrome, Edge, Firefox). Safari alio formato recipit: pro eo fasciculo Opus utere. Soni recepti ad 50 KB limitantur.
- Quod addis in hoc solo navigatro servatur (localStorage, circiter 5 MB). Collationes tuas regulariter depone; data navigatri delere eas delet.
- Interfaciei versiones adiumento adiutoris AI factae sunt et recognitionem a locutoribus nativis exspectant; nomina notionum tantum Anglice et Romanice exstant.

## Confer intra 5 minuta

1. Furcam (fork) huius repositorii fac.
2. Exscribe `data/dictionaries/example.json` in `data/dictionaries/` et eum recense.
3. Exsequere `python scripts/validate.py`.
4. Aperi pull request — collationes datorum programmationem non requirunt.
5. Programmatio non opus est: verba in pagina adde (tabula “Add”), fasciculum collationis depone et in issue vel pull request mitte; curator eum per `python scripts/import_bundle.py` importat (vide `docs/contributor-guide.md`).

## Bona prima munera

Vide `ISSUES_GOOD_FIRST.md` pro muneribus paratis.

## Licentia

Codex: MIT. Data collata: fontem eorum indica; sub eadem licentia eduntur, nisi fasciculus aliter dicit.

## Auxilium

Si hoc inceptum utile est, potes mihi [capulum emere](https://buymeacoffee.com/echo.of.the.strings).

## Collaboratores

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Te ipsum adde per `@all-contributors please add @you for data` in pull request tuo.
