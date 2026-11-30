# Πρώτα εύκολα issues

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · **Ελληνικά** · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Ζητήστε από ομιλητές των αρμανικών να ελέγξουν τις 11 αρχικές καταχωρίσεις (`rup-*`), να τις διορθώσουν και να ορίσουν `status: reviewed` με `reviewed_by`
- [ ] Ζητήστε από ομιλητές των μεγλενορουμανικών να ελέγξουν με τον ίδιο τρόπο τις 10 αρχικές καταχωρίσεις (`ruq-*`)
- [ ] Ζητήστε από ομιλητές των ρομανί να ελέγξουν τις 22 αρχικές καταχωρίσεις (`rom-*`) και να προσθέσουν τη `dialect` κάθε μορφής (οι πηγές δεν τη δίνουν)
- [ ] Προσθέστε τις πρώτες καταχωρίσεις ιστρορουμανικών (`ruo`) από δημοσιευμένη πηγή, με τη διεύθυνση ιστού της (ποτέ από μνήμης)
- [ ] Προσθέστε μια ακόμη γλώσσα μειονότητας ή υπό εξαφάνιση στο `data/languages.json` (κωδικός ISO 639-3, διάλεκτοι, ορθογραφικά συστήματα) με μια πρώτη λίστα λέξεων από παρατιθέμενη πηγή
- [ ] Επεκτείνετε τη βασική λίστα σε 100 έννοιες στο `data/concepts.json` και προσθέστε τα ονόματα των εννοιών στα γαλλικά, ιταλικά, ισπανικά, πορτογαλικά, γερμανικά και ουγγρικά (υπάρχουν μόνο στα αγγλικά και ρουμανικά)
- [ ] Ηχογραφήστε τα δέκα αριθμητικά κάθε γλώσσας με την εφαρμογή (Opus, κάτω από 50 KB) και στείλτε το αρχείο συνεισφοράς (μόνο ομιλητές)
- [ ] Ζητήστε από φυσικούς ομιλητές να ελέγξουν τα κείμενα της διεπαφής στο `src/i18n.mjs` (γαλλικά, ιταλικά, ισπανικά, πορτογαλικά, γερμανικά, ουγγρικά)· γράφτηκαν με βοηθό AI
- [ ] Προσθέστε φίλτρο διαλέκτου και φίλτρο ορθογραφικού συστήματος στην καρτέλα αναζήτησης, με δοκιμές
- [ ] Κάντε την ηχογράφηση να δουλεύει στο Safari: ηχογραφήστε WAV στη σελίδα και κωδικοποιήστε το σε Opus σε JavaScript (χωρίς δίκτυο, το πολύ 50 KB), ή τεκμηριώστε μια εντολή `ffmpeg` στο `docs/recording-guide.md`

Δημιουργήστε τα όλα στο GitHub με το `scripts/create_issues.sh` (χρειάζεται το CLI `gh`).
