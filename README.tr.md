# GLOSAR

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 0.2.1 · Son güncelleme: 22 Kasım 2026

🌐 https://glosar.chiuta.ro

> Azınlık ve yok olma tehlikesi altındaki diller için, konuşurları tarafından hazırlanan çevrimdışı sözlükler.

Ticaretsiz (trade-free): izleme yok, reklam yok, hesap yok, çevrimdışı çalışır.

## Durum

Alfa, kullanılabilir: tek `index.html` dosyası Ulahça (Aromanca), Megleno-Romence ve Romanca için çevrimdışı bir sözlüktür (İstro-Romence bildirilmiştir ancak henüz hiç maddesi yoktur). Aksan işaretlerini yok sayarak arama yapar, 50 temel sözcükten hangilerinin eksik olduğunu gösterir, kaynak ve ses kaydıyla sözcük eklemenize olanak tanır, TSV ve Anki biçimine dışa aktarır ve `scripts/import_bundle.py` tarafından veri dosyalarına dönüştürülen bir katkı dosyası üretir. 43 başlangıç maddesi kaynak gösterilen herkese açık sayfalardan gelir ve konuşurlar tarafından denetlenmemiştir.

## Ne yapar

- Sözcüğe, çeşide veya anlama göre (sekiz arayüz dilinden herhangi birinde) aksan işaretlerini yok sayarak arama: `tinti` yazmak `ținți` sözcüğünü bulur. Dile, güvenilirliğe (taslak, kaynaklı, denetlenmiş) ve ses kayıtlarına göre süzgeçler; her sonuç sözcük türünü, lehçeyi, yazım sistemini, kaynağı ve lisansı gösterir ve ses kaydını oynatır.
- Kapsam: 50 temel kavramdan (sayılar, aile, vücut, doğa, nitelikler) oluşan bir tablo, her dil için hangi sözcüklerin bulunduğunu ve hangilerinin eksik olduğunu gösterir; bir boşluğa tıklamak, kavram önceden doldurulmuş olarak ekleme formunu açar.
- Ekleme: her alanı denetleyen, yinelenenler konusunda uyaran, yapıştırılmış bir listeden çok sayıda sözcük ekleyen ve bir telaffuzu kaydeden veya yükleyen (Ogg veya WebM içinde Opus, en çok 50 KB) bir form; eklediğiniz şey siz indirene kadar tarayıcıda kalır.
- Dışa aktarma: her şeyi veya yalnızca kendi maddelerinizi TSV (bir hesap tablosunda açılır) veya Anki dosyası (dil, güvenilirlik ve kavram etiket olarak) biçiminde ve projeye gönderebileceğiniz, ses kayıtları dahil bir katkı dosyası olarak.
- Veri: `data/dictionaries/` içinde madde başına bir JSON dosyası, dil dizini `data/languages.json` (ISO 639-3 kodları, lehçeler, yazım sistemleri) ve `data/concepts.json` listesi; sekiz dilde arayüz, koyu ve açık temalar, klavye, 360 px genişlikten itibaren çalışır; ağ yok, izleme yok.
- Uygulama olarak kurulabilir ve HTTPS üzerinden sunulduğunda ilk ziyaretten sonra çevrimdışı kullanılabilir (bir service worker sayfayı saklar; başka hiçbir şey saklanmaz veya gönderilmez). İndirilmiş bir dosyadan açıldığında kurulum olmadan aynı şekilde çalışır.

## Nasıl çalışır

- `schema.json`, `languages.schema.json` ve `concepts.schema.json` verileri tanımlar; `scripts/validate.py` her dosyayı bunlara ve bir şemanın ifade edemediği kurallara göre denetler: dosya adı, dillere, lehçelere, yazım sistemlerine ve kavramlara göndermeler, `sourced` için bir web adresi ve `reviewed` için bir denetçi, yinelenenler ve ses dosyaları (Ogg veya WebM içinde Opus, en çok 50 KB).
- `src/engine.mjs` motordur (ekran yok, ağ yok): arama ve dosya adları için kullanılan katlama kuralı, doğrulama, sonuçların sıralanması, yinelenenler, kapsam, TSV ve Anki dışa aktarımı, katkı dosyası ve yapıştırılmış listeler için ayrıştırıcı. `scripts/validate.py` ve `scripts/import_bundle.py` aynı katlama kuralını uygular; testler ikisini karşılaştırır.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` arayüzdür; `node scripts/build.mjs`, verilerin ve `audio/` içindeki ses kayıtlarının gömülü olduğu tek `index.html` dosyasını üretir (`--check` bunun eşleştiğini doğrular).
- `npm test` motorun, verilerin, Python betiklerinin, derlemenin ve arayüz metinlerinin testlerini çalıştırır; tarayıcı testleri hub içindedir. Geliştirme için Node.js 24 veya daha yenisi ve `jsonschema` kurulu Python 3 gerekir; sayfanın kendisi yalnızca ES2017'yi bilen bir tarayıcı gerektirir.
- `manifest.webmanifest`, `sw.js` ve simgeler, ortak takım (`src/app.json` içindeki `pwa`) aracılığıyla `node scripts/build.mjs` tarafından üretilir; `--check` bunları da doğrular ve `npm test` manifestonun, service worker sürümünün ve CSP'nin sayfayla eşleştiğini denetler.

## Sınırlar ve yapmadıkları

- Yerleşik listeler başlangıç malzemesidir: sayılar ve birkaç sözcük; her biri yayımlanmış bir kaynağa (Vikipedi, Vikisözlük, kratylos.org adresindeki Anglo-Roman sözlüğü) dayandırılmış ve “kaynaklı” olarak işaretlenmiştir. Henüz hiçbir konuşur bunları denetlememiştir.
- Ulahça, Megleno-Romence ve Romancanın her birinde yalnızca bir avuç sözcük vardır, İstro-Romencede henüz hiç yoktur. 50 kavramlık temel liste henüz çok uzaktan bile kapsanmış değildir (“Kapsam” sekmesine bakın).
- Yazım sistemleri kaynaklar arasında ve konuşurlar arasında farklılık gösterir: maddeler kullanılan sistemi kaydeder ve diğer yazımları çeşit olarak listeler. Arama aksan işaretlerini yok sayar (“tinti”, “ținți” sözcüğünü bulur) ancak bir çeşit belirtmedikçe iki yazımın aynı sözcük olduğunu bilmez.
- Kayıt için Opus kaydeden bir tarayıcı gerekir (Chrome, Edge, Firefox). Safari başka bir biçimde kaydeder: onun yerine bir Opus dosyası kullanın. Kayıtlar 50 KB ile sınırlıdır.
- Eklediğiniz şey yalnızca bu tarayıcıda saklanır (localStorage, yaklaşık 5 MB). Katkılarınızı düzenli olarak indirin; tarayıcı verilerini temizlemek onları siler.
- Arayüz çevirileri bir yapay zekâ asistanıyla yapılmıştır ve ana dili konuşanlar tarafından denetlenmeyi bekler; kavram adları yalnızca İngilizce ve Romence olarak vardır.

## 5 dakikada katkıda bulunun

1. Bu depoyu çatallayın (fork).
2. `data/dictionaries/example.json` dosyasını `data/dictionaries/` içine kopyalayın ve düzenleyin.
3. `python scripts/validate.py` çalıştırın.
4. Bir pull request açın — veri katkıları için kod yazmak gerekmez.
5. Kod yazmak gerekmez: sayfada (“Ekle” sekmesi) sözcük ekleyin, katkı dosyanızı indirin ve bir issue veya pull request içinde gönderin; bir bakımcı bunu `python scripts/import_bundle.py` ile içe aktarır (bkz. `docs/contributor-guide.md`).

## İyi ilk görevler

Hazır görevler için `ISSUES_GOOD_FIRST.md` dosyasına bakın.

## Lisans

Kod: MIT. Katkı verileri: kaynağını belirtin; dosya aksini söylemedikçe aynı lisansla yayımlanır.

## Destek

Bu proje işinize yarıyorsa [bana bir kahve ısmarlayabilirsiniz](https://buymeacoffee.com/echo.of.the.strings).

## Katkıda bulunanlar

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull request'inizde `@all-contributors please add @you for data` yazarak kendinizi ekleyin.
