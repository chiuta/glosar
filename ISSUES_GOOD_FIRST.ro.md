# Sarcini bune pentru început

[English](ISSUES_GOOD_FIRST.md) · **Română** · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Cere vorbitorilor de aromână să revizuiască cele 11 intrări de pornire (`rup-*`), să le corecteze și să pună `status: reviewed` cu `reviewed_by`
- [ ] Cere vorbitorilor de meglenoromână să revizuiască în același fel cele 10 intrări de pornire (`ruq-*`)
- [ ] Cere vorbitorilor de romani să revizuiască cele 22 de intrări de pornire (`rom-*`) și să adauge `dialect` pentru fiecare formă (sursele nu îl dau)
- [ ] Adaugă primele intrări în istroromână (`ruo`) dintr-o sursă publicată, cu adresa ei web (niciodată din memorie)
- [ ] Adaugă în `data/languages.json` o altă limbă minoritară sau pe cale de dispariție (cod ISO 639-3, dialecte, sisteme de scriere), cu o primă listă de cuvinte dintr-o sursă citată
- [ ] Extinde lista de bază la 100 de concepte în `data/concepts.json` și adaugă numele conceptelor în franceză, italiană, spaniolă, portugheză, germană și maghiară (există doar în engleză și română)
- [ ] Înregistrează cele zece numerale ale fiecărei limbi cu aplicația (Opus, sub 50 KB) și trimite fișierul de contribuție (doar vorbitori)
- [ ] Cere vorbitorilor nativi să revizuiască textele interfeței din `src/i18n.mjs` (franceză, italiană, spaniolă, portugheză, germană, maghiară); au fost scrise cu un asistent de IA
- [ ] Adaugă un filtru de dialect și unul de sistem de scriere în fila de căutare, cu teste
- [ ] Fă înregistrarea să funcționeze în Safari: înregistrează WAV în pagină și codează-l în Opus în JavaScript (fără rețea, cel mult 50 KB) sau documentează o comandă `ffmpeg` în `docs/recording-guide.ro.md`

Creează-le pe toate pe GitHub cu `scripts/create_issues.sh` (cere CLI-ul `gh`).
