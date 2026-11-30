# GLOSAR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versiya: 0.2.1 · Soñki yañartma: 2026 senesi noyabr 22

🌐 https://glosar.chiuta.ro

> Azlıq ve yoq olmaq tehlükesindeki tiller içün, olarnıñ laf etkenleri tarafından azırlanğan oflayn lugatlar.

Trade-free (ticaretsiz): közetüv yoq, reklama yoq, hesap yoq, oflayn çalışa.

## Vaziyet

Alfa, qullanuvğa yarar: yalñız `index.html` fayılı aromın, meglen-romın ve roman tilleri içün oflayn lugattır (istro-romın tili ilân etilgen, amma daha bir maddesi yoq). Diakritik işaretlerini saymadan qıdıra, 50 esas sözden angileriniñ eksik olğanını kösterir, menba ve ses yazısı ile söz ilâve etmege imkân bere, TSV ve Anki formatına çıqara ve `scripts/import_bundle.py` tarafından malümat fayıllarına çevrilgen bir iştirak fayılını azırlay. 43 başlanğıç maddesi menba körsetilgen açıq saifelerden alınğan ve laf etkenler tarafından teşkerilmegen.

## Ne yapa

- Söz, variant yaki mana boyunca (sekiz interfeys tilinden herhangisinde) diakritik işaretlerini saymadan qıdırmaq: `tinti` yazsañız, `ținți` tapıla. Til, ışançlılıq (taslaq, menbalı, teşkerilgen) ve ses yazıları boyunca süzgüçler; er bir netice söz türünü, şiveni, yazuv sistemasını, menbanı ve lisenziyanı kösterir ve ses yazısını oynata.
- Qaplav: 50 esas añlayıştan (sayılar, aile, beden, tabiat, sıfatlar) ibaret cedvel er bir til içün angi sözler barlığını ve angilerinin yoqlığını kösterir; boşluqqa basuv añlayış evelden toldurılğan hâlde ilâve etüv formasını açar.
- İlâve etüv: er bir saanı teşkere, tekrarlar aqqında ihtar bere, yapıştırılğan cedveldan çoq söz ilâve ete ve telâffuzını yaza yaki yükley (Ogg yaki WebM içinde Opus, eñ çoqu 50 KB) bir forma; ilâve etkeniñiz siz endirgenge qadar brauzerde qala.
- Çıqarmaq: er şeyni yaki yalñız öz maddeleriñizni TSV (cedvelde açıla) yaki Anki fayılı (til, ışançlılıq ve añlayış etiket olaraq) olaraq ve proyektke yibere bilgen, ses yazıları ile birlikte bir iştirak fayılı olaraq.
- Malümat: `data/dictionaries/` içinde madde başına bir JSON fayılı, til indeksi `data/languages.json` (ISO 639-3 kodları, şiveler, yazuv sistemaları) ve `data/concepts.json` cedveli; sekiz tilde interfeys, qara ve yaruq temalar, klaviatura, 360 px enlikten başlap çalışa; şebeke yoq, közetüv yoq.
- İlâve olaraq quruluşı mümkün ve HTTPS üzerinden berilgende ilk ziyaretten soñ oflayn mevcut (service worker saifeni saqlay; başqa bir şey saqlanmay yaki yibermey). Endirilgen fayıldan açılğanda quruluşsız aynı şekilde çalışa.

## Nasıl çalışa

- `schema.json`, `languages.schema.json` ve `concepts.schema.json` malümatnı tasvirleyler; `scripts/validate.py` er bir fayılnı olar boyunca ve şema ifade ete bilmegen qaideler boyunca teşkere: fayıl adı, tillerge, şivelerge, yazuv sistemalarına ve añlayışlarğa işaretler, `sourced` içün bir web adresi ve `reviewed` içün bir teşkerüvci, tekrarlar ve audio fayılları (Ogg yaki WebM içinde Opus, eñ çoqu 50 KB).
- `src/engine.mjs` motordır (ekran yoq, şebeke yoq): qıdıruv ve fayıl adları içün qullanılğan birleştirüv qaidesi, doğrulav, neticelerniñ sıralanuvı, tekrarlar, qaplav, TSV ve Anki çıqarmaq, iştirak fayılı ve yapıştırılğan cedveller içün tahlilci. `scripts/validate.py` ve `scripts/import_bundle.py` aynı birleştirüv qaidesini qullanalar; testler ekisini qıyaslay.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` interfeystir; `node scripts/build.mjs` malümat ve `audio/` içindeki ses yazıları ketirilgen yalñız `index.html` fayılını yasay (`--check` onıñ kelişkenini teşkere).
- `npm test` motorınıñ, malümatnıñ, Python skriptleriniñ, yasaluvnıñ ve interfeys metinleriniñ testlerini çalıştıra; brauzer testleri hub içindedir. Inkişaf içün Node.js 24 yaki daha yañı ve `jsonschema` ile Python 3 kerek; saifeniñ özü yalñız ES2017ni bilgen brauzerni talap ete.
- `manifest.webmanifest`, `sw.js` ve işaretçikler ortaq küçük takım (`src/app.json` içinde `pwa`) vastasınen `node scripts/build.mjs` tarafından yasala; `--check` olarnı da teşkere, ve `npm test` manifestniñ, service worker versiyasınıñ ve CSPniñ saifege tuya kelgenini teşkere.

## Çeklemeler ve yapmağanları

- Içine qoyulğan cedveller başlanğıç materialdır: sayılar ve birqaç söz, er biri neşir etilgen menbağa (Vikipediya, Vikilugat, kratylos.org adresindeki anglo-roman lugatı) bağlanğan ve “menbalı” dep işaretlengen. Daha hiç bir laf etken olarnı teşkermegen.
- Aromın, meglen-romın ve roman tillerinde er birinde sadece bir avuç söz bar, istro-romın tilinde daha hiç yoq. 50 añlayıştan ibaret esas cedvel daha pek az qaplanğan (“Qaplav” sekmesine baqıñız).
- Yazuv sistemaları menbalar arasında ve laf etkenler arasında farqlana: maddeler qullanılğan sistemanı qayd eteler ve diger yazılışlarnı variant olaraq cedvelleyler. Qıdıruv diakritik işaretlerini saymay (“tinti” “ținți”ni tapa), amma variant körsetmegence eki yazılışnıñ aynı söz olğanını bilmey.
- Yazuv içün Opus yazğan brauzer kerek (Chrome, Edge, Firefox). Safari başqa formatta yaza: onıñ yerine Opus fayılını qullanıñız. Yazılar 50 KB ile çeklengen.
- İlâve etkeniñiz yalñız bu brauzerde saqlana (localStorage, taqriben 5 MB). İştiraklerińizni muntazam endiriñiz; brauzer malümatını temizlev olarnı yoq ete.
- Interfeys tercimeleri bir suniy zekâ yardımcısı ile yapılğan ve ana tilini bilgenler tarafından teşkerilüvni bekley; añlayış adları yalñız inglizce ve romınca bar.

## 5 daqiqada iştirak etiñiz

1. Bu depoğa fork yapıñız.
2. `data/dictionaries/example.json` fayılını `data/dictionaries/` içine köçüriñiz ve tüzetiñiz.
3. `python scripts/validate.py` çalıştırıñız.
4. Bir pull request açıñız — malümat iştirakleri içün kodlama kerek degil.
5. Kodlama kerek degil: saifede (“İlâve et” sekmesi) söz ilâve etiñiz, iştirak fayılıñıznı endiriñiz ve issue yaki pull request içinde yiberiñiz; bir saqlavcı onı `python scripts/import_bundle.py` ile içeri ala (bk. `docs/contributor-guide.md`).

## Yahşı ilk işler

Azır işler içün `ISSUES_GOOD_FIRST.md` fayılına baqıñız.

## Lisenziya

Kod: MIT. İştirak etilgen malümat: menbasını körsetiñiz; fayıl başqasını aytmasa, aynı lisenziya ile çıqarıla.

## Destek

Bu proyekt faydalı olsa, [maña bir qave alabilesiñiz](https://buymeacoffee.com/echo.of.the.strings).

## İştirakçiler

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull requestiñizde `@all-contributors please add @you for data` yazıp özüñizni ilâve etiñiz.
