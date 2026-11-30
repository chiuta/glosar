# İlk katkı için uygun sorunlar

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · **Türkçe** · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Ulahça konuşurlarına 11 başlangıç girdisini (`rup-*`) gözden geçirtin, düzeltin ve `reviewed_by` ile `status: reviewed` olarak ayarlayın
- [ ] Megleno-Rumence konuşurlarına 10 başlangıç girdisini (`ruq-*`) aynı şekilde gözden geçirtin
- [ ] Romanice konuşurlarına 22 başlangıç girdisini (`rom-*`) gözden geçirtin ve her biçimin `dialect` değerini ekleyin (kaynaklar bunu vermiyor)
- [ ] Yayımlanmış bir kaynaktan, web adresiyle (asla hafızadan değil), ilk İstro-Rumence (`ruo`) girdilerini ekleyin
- [ ] `data/languages.json` içine başka bir azınlık ya da tehlike altındaki dil ekleyin (ISO 639-3 kodu, lehçeler, yazım sistemleri) ve alıntılanmış bir kaynaktan ilk sözcük listesini koyun
- [ ] `data/concepts.json` içinde temel listeyi 100 kavrama çıkarın ve kavram adlarını Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca ekleyin (yalnızca İngilizce ve Rumence olarak var)
- [ ] Her dilin on sayısını uygulamayla kaydedin (Opus, 50 KB altında) ve katkı dosyasını gönderin (yalnızca konuşurlar)
- [ ] Ana dili konuşanlara `src/i18n.mjs` içindeki arayüz metinlerini (Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca, Macarca) gözden geçirtin; bunlar bir yapay zekâ yardımcısıyla yazıldı
- [ ] Arama sekmesine bir lehçe süzgeci ve bir yazım sistemi süzgeci ekleyin, testleriyle birlikte
- [ ] Kaydı Safari'de çalışır hâle getirin: sayfada WAV kaydedin ve JavaScript'te Opus'a kodlayın (ağ yok, en fazla 50 KB) ya da `docs/recording-guide.md` içinde bir `ffmpeg` komutu belgeleyin

Hepsini `scripts/create_issues.sh` ile GitHub'da oluşturun (`gh` CLI gerekir).
