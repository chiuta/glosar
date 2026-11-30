# GLOSAR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versia: 0.2.1 · Angluno neve kerdipe: 22 novembre 2026

🌐 https://glosar.chiuta.ro

> Lavutarya (dictionaries) bi internetosko vash e čhibya e cikne themengere thaj vash e čhibya save si ando risko te našavên, kerde le lengre vorbitorençar.

Trade-free: bi dikhibaske pala tute, bi reklame, bi akaunturya, kerel buti bi internetosko.

## Phandipe

Alfa, ka šaj te kamlolpe: o ekh `index.html` si lavutari bi internetosko vash e armâna, e megleno-romana thaj e romani čhib (e istro-romana si phendi, ama ni ekh lav ni si late hari). Rodel bi te dikhel e diakritikurya, sikavel save diniti 50 lava naj, mukhel te thoves lava le sursa thaj le zvukosa, anel kaj TSV thaj Anki thaj kerel jekh lil le kontributiako save o `scripts/import_bundle.py` kerel lil le datenge. E 43 lava le the ankalde si katar publike pagini cituime thaj mek ni dikhle len vorbitorya.

## So kerel

- Rodipe pala lav, varianta vaj zuralipe (ande vareso katar e oxto čhibya e interfejsoski), bi te dikhel e diakritikurya: te ramosares `tinti`, arakhel `ținți`. Filtrya pala čhib, pala patyivalipe (skica, le sursasa, dikhlo) thaj pala zvukurya; sako rezultato sikavel kotor le vorbako, dialekto, sistema le ramosaripeski, sursa thaj licenca thaj bajrol o zvuko.
- Pokrivipe: jekh tabela e 50 bazice idejengiri (numere, familia, trupo, natura, calitati) sikavel vash sako čhib save lava si thaj save naj; te kerdes klik pe e šunya putrel o formulari le thoviba le idejasa pherdi.
- Thoviba: jekh formulari save dikhel sako them, delpe duma pala duplikatura, thovel but lava katar jekh lista ličardi thaj zapisinel vaj ičarel jekh phenipe (Opus ando Ogg vaj WebM, maj but 50 KB); so thoves ačhol ando browseri dži kaj ičares les tele.
- Anipe avri: sa vaj faro e tire lava sar TSV (putrel ande tabela) vaj sar lil Anki (čhib, patyivalipe thaj ideja sar tagurya) thaj jekh lil le kontributiako, le zvukurençar, save šaj bičhales le proekteske.
- Datya: jekh JSON lil vash sako lav ando `data/dictionaries/`, o indekso le čhibyengo `data/languages.json` (kodurya ISO 639-3, dialektya, sistemurya le ramosaripeske) thaj e lista `data/concepts.json`; interfejso ande oxto čhibya, kalo thaj parno tema, tastatura, kerel buti katar 360 px phabi; bi interneto, bi dikhibaske.
- Šaj te instalines sar aplikacia thaj si bi internetosko palal e properi ginďi te si dino pe HTTPS (jekh service worker ptrazel e pagina; nič aver na ačhol thaj na bičhalpe). Putardo katar jekh lil ičardo tele, kerel buti seringa, bi instalibaske.

## Sar kerel buti

- `schema.json`, `languages.schema.json` thaj `concepts.schema.json` ramon e datya; o `scripts/validate.py` dikhel sako lil pala lende thaj pala e regule save jekh schema na šaj te phenel: o anav le lilesko, o phandipe kaj čhibya, dialektya, sistemurya le ramosaripeske thaj idei, jekh web adresa vash `sourced` thaj jekh dikhutno vash `reviewed`, duplikatura thaj e audio lila (Opus ando Ogg vaj WebM, maj but 50 KB).
- `src/engine.mjs` si o motoro (bi ekrano, bi interneto): e regula le ekhetanipeski le literenge so xasnaldyol vash o rodipe thaj vash e anava le lilengre, o dikhipe, e rangiripe le rezultatengo, duplikatura, pokrivipe, TSV thaj Anki anipe avri, o lil le kontributiako thaj o analizatoro vash e listi ličarde. O `scripts/validate.py` thaj o `scripts/import_bundle.py` xasnaren e ista regula le ekhetanipeski; e testurya dikhen le duen.
- `src/ui.js`, `src/i18n.mjs` thaj `src/app.css` si e interfejso; `node scripts/build.mjs` kerel o ekh `index.html` le datençar thaj le zvukurençar katar `audio/` ande leste (`--check` dikhel te si ekh).
- `npm test` bičhavel e testurya le motorosko, le datengo, le skriptengo Python, le kerdipeske thaj le lilengo le interfejsoske; e testurya le browseriske si ando hub. Vash e bajripe trubul Node.js 24 vaj maj neve thaj Python 3 le `jsonschema`-sa; e pagina korkori trubul numa jekh browseri save džanel ES2017.
- `manifest.webmanifest`, `sw.js` thaj e ikonurya si kerde katar `node scripts/build.mjs` prekal o ekhetano kit (`pwa` ando `src/app.json`); `--check` dikhel len the, thaj `npm test` dikhel kaj o manifesto, e versia le service worker-eski thaj o CSP si sar e pagina.

## Limitya thaj so na kerel

- E lista so si ande leste si pherdo materialo vash te cinavel: numere thaj thode lava, sako ledino pale jekh publikuime sursa (Wikipedia, Wiktionary, o lavutari le anglo-romenge ando kratylos.org) thaj thodo sar “le sursasa”. Ni jekh vorbitori mek na dikhlas len.
- E armâna, e megleno-romana thaj e romani si numa thode lava sakones, e istro-romana mek ni jekh. E bazica lista le 50 idejengiri si dur katar te avel pherdi (dikh e kartica “Pokrivipe”).
- E sistemurya le ramosaripeske si alavde maškar e sursi thaj maškar e vorbitorya: e lava sikaven e sistema so xasnardyas thaj thovel e avere ramosaripen sar varianturya. O rodipe na dikhel e diakritikurya (“tinti” arakhel “ținți”) ama na džanel kaj duj ramosaripen si o ista lav, te na phenel les jekh variants.
- Vash te zapisines trubul tut jekh browseri save zapisinel Opus (Chrome, Edge, Firefox). O Safari zapisinel ande aver format: xasnaren jekh Opus lil. E zvukurya si limitime ki 50 KB.
- So thoves ačhol numa ande akava browseri (localStorage, nashti 5 MB). Ičar tele regulat ćire kontributie; te šines e datya le browseriske, našavenpe.
- E bajripe le interfejsoske kerde le jekhe AI-ya sikavneskere thaj užaren te dikhen len e vorbitorya; e anava le idejengere si numa ando anglikano thaj romanikano.

## Kontribuisar ande 5 minute

1. Kerdes fork le repozitoriyaske.
2. Kopiyisar `data/dictionaries/example.json` ando `data/dictionaries/` thaj ćhin les.
3. Vazdes `python scripts/validate.py`.
4. Putres jekh pull request — e datengere kontribucie ni trubun programisaripe.
5. Ni trubul programisaripe: thov lava ande pagina (kartica “Thoviba”), ičar tele ćiro lil le kontributiako thaj bičhal les ando issue vaj ando pull request; jekh maintainer anel les le `python scripts/import_bundle.py`-sa (dikh `docs/contributor-guide.md`).

## Lačhe angluni buti

Dikh `ISSUES_GOOD_FIRST.md` vash kerde buti.

## Licenca

Kodo: MIT. E kontribuime datya: phen lengri sursa; si dine tela e ista licenca te na phenel aver o lil.

## Zor

Te si akava proekto kamlo tuke, šaj [te cines manđe jekh kafa](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuitorya

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Thov tut korkoro ramosardyol `@all-contributors please add @you for data` ande ćiro pull request.
