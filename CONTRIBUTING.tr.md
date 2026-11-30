# Katkıda bulunma — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · **Türkçe** · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Sürüm: 0.2.1 · Son güncelleme: 2026-11-20

1. Bu depoyu çatallayın (fork).
2. `data/dictionaries/example.json` dosyasını `data/dictionaries/` içine kopyalayın ve düzenleyin.
3. `python scripts/validate.py` komutunu çalıştırın.
4. Bir çekme isteği (pull request) açın — veri katkıları kodlama gerektirmez.

## Kurallar

- Bir girdi = bir dosya.
- Her zaman bir kaynak belirtin.
- Yalnızca yasal olarak paylaşabileceğiniz malzemeyi katkı olarak verin (telif hakkı korumalı metin kopyalamayın).
- Nazik olun: Davranış Kuralları'na bakın.

## Sözcük ve kayıt ekleme

1. Sayfayı açın (`index.html` ya da https://glosar.chiuta.ro) ve “Add” sekmesine gidin: dili seçin, sözcüğü ve anlamını en az bir dilde yazın, sözcük türünü seçin ve biliyorsanız lehçeyi ve yazım sistemini ekleyin.
2. Kaynağı her zaman belirtin: bir kitap ya da bir web sayfası (adresiyle) ya da sözcüğü duyduğunuz konuşur. Bir girdiyi yalnızca yayımlanmış bir kaynaktan kopyaladıysanız `sourced` olarak, yalnızca sizden başka bir konuşur onayladıysa ve adını verdiyse `reviewed` olarak işaretleyin.
3. Yalnızca bildiğiniz ya da alıntılayabileceğiniz şeyi yazın; konuşmadığınız bir dil için boşluğu asla hafızadan doldurmayın. Telif hakkıyla korunan bir sözlüğü çoğaltmayın (kaynağıyla tek tek sözcükler uygundur; uzun listeler ve tanımlar değildir) ve yalnızca kabul eden kişileri kaydedin.
4. İsteğe bağlı olarak sözcüğü kaydedin (bkz. `docs/recording-guide.md`): Ogg ya da WebM içinde Opus, en fazla 50 KB.
5. “Download everything” düğmesine basın ve `glosar-contribution.json` dosyasını bir sorun (issue) ya da çekme isteği içinde gönderin; bir bakımcı `python scripts/import_bundle.py glosar-contribution.json` ve ardından `python scripts/validate.py` çalıştırır.
6. Dosyaları tercih ederseniz `data/dictionaries/example.json` dosyasını `data/dictionaries/<lang>-<headword>.json` olarak kopyalayın (başlık sözcüğü aksanlı harfler olmadan: `ruq-tinti.json`; aynı başlık sözcüğüne sahip ikinci bir girdi `-2` alır), düzenleyin ve `python scripts/validate.py` çalıştırın.
7. Konuşurlar en çok başlangıç girdilerini gözden geçirerek ve sayıları kaydederek yardımcı olabilir: girdi kimliği (`rup-tsintsi`) ve düzeltmenizle bir sorun açın. Ayrıntılar `docs/contributor-guide.md` içinde.
