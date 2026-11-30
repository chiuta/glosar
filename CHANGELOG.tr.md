# Değişiklik günlüğü

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · **Türkçe** · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Değişti
- fff-kit 1.8.1: tarayıcı depolamayı engellediğinde ya da depolama bulunmadığında (`localStorage`/`sessionStorage` hata verir ya da yoktur), sayfa artık durmak yerine geçici bellek içi depolamayla başlar; sayfa kapatıldıktan sonra veriler saklanmaz.
- fff-kit 1.8.1: küçük denetimleri 44 px'e büyüten kılavuz artık sayfa gövdesinin ve üst öğenin genişliğini de ölçer; böylece bir düğme sırası ekranın dışına taşamaz (büyütme grubu çok genişletecekse grup olduğu gibi bırakılır).

## [0.2.0] - 2026-11-17

### Eklendi
- `src/engine.mjs` içindeki motor: aksanlı harflere bakmadan, sıralamalı arama, girdi doğrulaması, yinelenenler, temel listenin kapsamı, TSV ve Anki dışa aktarma, katkı dosyası ve yapıştırılmış listeler için ayrıştırıcı.
- Elektronik tablolar için TSV dışa aktarma: `=`, `+`, `-` ya da `@` ile başlayan bir hücrenin önüne kesme işareti konur; böylece Excel ya da LibreOffice onu formül olarak çalıştırmaz (bu yüzden gerçekten `-` ile başlayan bir sözcük kesme işaretini gösterir); Anki dosyası HTML'i kaçışlar.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` içindeki arayüz: arama, kapsam, ekleme (kayıtla ya da yüklemeyle), dışa aktarma ve kılavuz; sekiz dil, koyu ve açık temalar, klavye, 360 px genişlikten itibaren çalışır; eklediğiniz şeyler tarayıcıda kalır.
- Veriler: dil dizini `data/languages.json` (Ulahça, Megleno-Rumence, İstro-Rumence, Romanice; ISO 639-3 lehçeleri ve yazım sistemleriyle), 50 temel kavramlık liste `data/concepts.json` ve her biri bir kaynakla (Wikipedia, Wiktionary, Angloromani sözlüğü) 43 başlangıç girdisi; her kaynak için bir lisans alanı.
- `scripts/validate.py`: her dosyayı şemasına ve bir şemanın ifade edemediği kurallara karşı denetler (dosya adı, başvurular, `sourced` ve `reviewed`, yinelenenler, en fazla 50 KB Opus ses); `scripts/import_bundle.py` bir katkı dosyasını hiçbir şeyin üzerine yazmadan veri dosyalarına dönüştürür.
- `docs/contributor-guide.md` ve `docs/recording-guide.md` (Rumence de): kodlamadan sözcük ve kayıt nasıl eklenir.
- Testler: `npm test` (motor, veriler, Python betikleri, derleme ve arayüz metinleri) ve merkezde tarayıcı testleri (sekiz dil, erişilebilirlik, düşmanca saklanmış durum, içe ve dışa aktarma, küçük ekranlar).
- `src/` ve `scripts/build.mjs`: tek `index.html` artık verilerle ve kayıtlarla gömülü olarak kaynaklardan derlenir ve `--check` bunu doğrular.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz dilin hepsine çevrildi.
- İngilizce, Rumence, Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca README: durum ve planlanan kapsam bölümleri (`ISSUES_GOOD_FIRST.md` dosyasından türetildi).
- Kurulabilir (PWA): `manifest.webmanifest`, `sw.js` ve paylaşılan kit (`fff-kit/pwa`) tarafından üretilen simgeler; sayfa HTTPS üzerinden ilk ziyaretten sonra çevrimdışı çalışır.

### Değişti
- İş akışı Node.js 26 ile Ubuntu 26.04 üzerinde çalışır ve ayrıca testleri, derleme denetimini ve veri doğrulamasını çalıştırır.
- `schema.json` bilinmeyen alanları reddeder; `lang` yalın bir ISO 639-3 kodudur (lehçeler `dialect` içine girer) ve `numeral` yeni bir sözcük türüdür.
- README artık planlanan bir kapsam listelemez: sayfanın ne yaptığını ve henüz ne yapmadığını anlatır.

## [0.1.0] - 2026-11-13

### Eklendi
- İlk iskelet: yapı, veri şeması ya da ilk örnekler, sekiz dilde katkı rehberleri.
