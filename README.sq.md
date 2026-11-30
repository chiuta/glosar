# GLOSAR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versioni: 0.2.1 · Përditësuar së fundi: 22.11.2026

🌐 https://glosar.chiuta.ro

> Fjalorë jashtë linje për gjuhët e pakicave dhe gjuhët në rrezik, të ndërtuar nga folësit e tyre.

Trade-free (pa lidhje tregtare): pa gjurmim, pa reklama, pa llogari, funksionon jashtë linje.

## Gjendja

Alfa, i përdorshëm: skedari i vetëm `index.html` është një fjalor jashtë linje për arumanishten, megleno-rumanishten dhe romanishten (istro-rumanishtja është deklaruar, por ende nuk ka hyrje). Kërkon pa marrë parasysh diakritikët, tregon cilat nga 50 fjalët bazë mungojnë, të lejon të shtosh fjalë me burim dhe regjistrim, eksporton në TSV dhe Anki dhe prodhon një skedar kontributi që `scripts/import_bundle.py` e kthen në skedarë të dhënash. 43 hyrjet fillestare vijnë nga faqe publike të cituara dhe nuk janë shqyrtuar nga folësit.

## Çfarë bën

- Kërkim sipas fjalës, variantit ose kuptimit (në cilëndo nga tetë gjuhët e ndërfaqes), duke shpërfillur diakritikët: shkrimi i `tinti` gjen `ținți`. Filtra sipas gjuhës, besueshmërisë (draft, me burim, i shqyrtuar) dhe regjistrimeve; çdo rezultat tregon pjesën e ligjëratës, dialektin, sistemin e drejtshkrimit, burimin dhe licencën, dhe luan regjistrimin.
- Mbulimi: një tabelë me 50 koncepte bazë (numra, familja, trupi, natyra, cilësitë) tregon për çdo gjuhë cilat fjalë ekzistojnë dhe cilat mungojnë; një klikim mbi një boshllëk hap formularin e shtimit me konceptin e plotësuar tashmë.
- Shtimi: një formular që kontrollon çdo fushë, paralajmëron për dublikatat, shton shumë fjalë nga një listë e ngjitur dhe regjistron ose ngarkon një shqiptim (Opus në Ogg ose WebM, deri në 50 KB); ajo që shton mbetet në shfletues derisa ta shkarkosh.
- Eksportimi: gjithçka ose vetëm hyrjet e tua si TSV (hapet në një fletëllogaritëse) ose si skedar Anki (gjuha, besueshmëria dhe koncepti si etiketa), si dhe një skedar kontributi, me regjistrimet brenda, që mund t'ia dërgosh projektit.
- Të dhënat: një skedar JSON për hyrje në `data/dictionaries/`, treguesi i gjuhëve `data/languages.json` (kodet ISO 639-3, dialektet, sistemet e drejtshkrimit) dhe lista `data/concepts.json`; ndërfaqe në tetë gjuhë, tema e errët dhe e çelët, tastierë, funksionon nga gjerësia 360 px; pa rrjet, pa gjurmim.
- Instalohet si aplikacion dhe është i disponueshëm jashtë linje pas vizitës së parë kur shërbehet me HTTPS (një service worker e ruan faqen; asgjë tjetër nuk ruhet apo dërgohet). Kur hapet nga një skedar i shkarkuar funksionon njësoj, pa instalim.

## Si funksionon

- `schema.json`, `languages.schema.json` dhe `concepts.schema.json` përshkruajnë të dhënat; `scripts/validate.py` kontrollon çdo skedar sipas tyre dhe sipas rregullave që një skemë nuk mund t'i shprehë: emrin e skedarit, referencat te gjuhët, dialektet, sistemet e drejtshkrimit dhe konceptet, një adresë web për `sourced` dhe një shqyrtues për `reviewed`, dublikatat dhe skedarët audio (Opus në Ogg ose WebM, deri në 50 KB).
- `src/engine.mjs` është motori (pa ekran, pa rrjet): rregulli i njësimit të shkronjave që përdoret për kërkim dhe për emrat e skedarëve, validimi, renditja e rezultateve, dublikatat, mbulimi, eksportimi TSV dhe Anki, skedari i kontributit dhe analizuesi i listave të ngjitura. `scripts/validate.py` dhe `scripts/import_bundle.py` zbatojnë të njëjtin rregull njësimi; testet i krahasojnë të dyja.
- `src/ui.js`, `src/i18n.mjs` dhe `src/app.css` janë ndërfaqja; `node scripts/build.mjs` ndërton `index.html` e vetme me të dhënat dhe regjistrimet nga `audio/` të ngulitura (`--check` verifikon që përputhet).
- `npm test` ekzekuton testet e motorit, të dhënave, skripteve Python, ndërtimit dhe teksteve të ndërfaqes; testet e shfletuesit ndodhen në qendër (hub). Zhvillimi kërkon Node.js 24 ose më të ri dhe Python 3 me `jsonschema`; vetë faqja kërkon vetëm një shfletues që njeh ES2017.
- `manifest.webmanifest`, `sw.js` dhe ikonat prodhohen nga `node scripts/build.mjs` përmes kitit të përbashkët (`pwa` te `src/app.json`); `--check` i verifikon edhe ato, dhe `npm test` kontrollon që manifesti, versioni i service worker-it dhe CSP të përputhen me faqen.

## Kufijtë dhe çfarë nuk bën

- Listat e integruara janë material fillestar: numërorët dhe disa fjalë, secila e gjurmuar te një burim i botuar (Wikipedia, Wiktionary, fjalori Angloromani në kratylos.org) dhe e shënuar “sourced”. Asnjë folës nuk i ka shqyrtuar ende.
- Arumanishtja, megleno-rumanishtja dhe romanishtja kanë vetëm një grusht fjalësh secila, istro-rumanishtja ende asnjë. Lista bazë me 50 koncepte është larg së qeni e mbuluar (shih skedën “Coverage”).
- Sistemet e drejtshkrimit ndryshojnë mes burimeve dhe mes folësve: hyrjet regjistrojnë sistemin e përdorur dhe i rendisin shkrimet e tjera si variante. Kërkimi shpërfill diakritikët (“tinti” gjen “ținți”), por nuk di që dy shkrime janë e njëjta fjalë, përveç nëse një variant e thotë këtë.
- Regjistrimi kërkon një shfletues që regjistron Opus (Chrome, Edge, Firefox). Safari regjistron në një format tjetër: përdor në vend të tij një skedar Opus. Regjistrimet kufizohen në 50 KB.
- Ajo që shton ruhet vetëm në këtë shfletues (localStorage, rreth 5 MB). Shkarko kontributet e tua rregullisht; pastrimi i të dhënave të shfletuesit i fshin ato.
- Përkthimet e ndërfaqes janë bërë me një asistent AI dhe presin shqyrtimin nga folës amtarë; emrat e koncepteve ekzistojnë vetëm në anglisht dhe rumanisht.

## Kontribuo në 5 minuta

1. Bëj fork të këtij depoje.
2. Kopjo `data/dictionaries/example.json` te `data/dictionaries/` dhe redakto atë.
3. Ekzekuto `python scripts/validate.py`.
4. Hap një pull request — kontributet me të dhëna nuk kërkojnë programim.
5. Nuk nevojitet programim: shto fjalë në faqe (skeda “Add”), shkarko skedarin e kontributit dhe dërgoje në një issue ose një pull request; një mirëmbajtës e importon me `python scripts/import_bundle.py` (shih `docs/contributor-guide.md`).

## Detyra të mira për fillim

Shih `ISSUES_GOOD_FIRST.md` për detyra të gatshme.

## Licenca

Kodi: MIT. Të dhënat e kontribuara: tregoni burimin e tyre; ato lëshohen nën të njëjtën licencë, përveç nëse skedari thotë ndryshe.

## Mbështetje

Nëse ky projekt të vlen, mund të [më blesh një kafe](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuesit

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Shtoje veten me `@all-contributors please add @you for data` në pull request-in tënd.
