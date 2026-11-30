# Συνεισφορά — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · **Ελληνικά** · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Έκδοση: 0.2.1 · Τελευταία ενημέρωση: 2026-11-20

1. Κάντε fork αυτό το αποθετήριο.
2. Αντιγράψτε το `data/dictionaries/example.json` στο `data/dictionaries/` και επεξεργαστείτε το.
3. Εκτελέστε `python scripts/validate.py`.
4. Ανοίξτε ένα pull request — οι συνεισφορές δεδομένων δεν απαιτούν προγραμματισμό.

## Κανόνες

- Μία καταχώριση = ένα αρχείο.
- Να παραθέτετε πάντα πηγή.
- Συνεισφέρετε μόνο υλικό που μπορείτε νόμιμα να μοιραστείτε (χωρίς αντιγραμμένο κείμενο υπό πνευματικά δικαιώματα).
- Να είστε ευγενικοί: βλ. Κώδικα Δεοντολογίας.

## Προσθήκη λέξεων και ηχογραφήσεων

1. Ανοίξτε τη σελίδα (`index.html`, ή https://glosar.chiuta.ro) και πηγαίνετε στην καρτέλα «Add»: επιλέξτε τη γλώσσα, γράψτε τη λέξη και το νόημά της σε τουλάχιστον μία γλώσσα, διαλέξτε το μέρος του λόγου, και προσθέστε τη διάλεκτο και το ορθογραφικό σύστημα αν τα γνωρίζετε.
2. Δώστε πάντα την πηγή: ένα βιβλίο ή μια ιστοσελίδα (με τη διεύθυνσή της), ή τον ομιλητή από τον οποίο ακούσατε τη λέξη. Σημειώστε μια καταχώριση `sourced` μόνο όταν την αντιγράψατε από δημοσιευμένη πηγή, και `reviewed` μόνο όταν ένας ομιλητής εκτός από εσάς την επιβεβαίωσε και έδωσε το όνομά του.
3. Γράφετε μόνο ό,τι γνωρίζετε ή μπορείτε να παραθέσετε· μην συμπληρώνετε ποτέ ένα κενό από μνήμης για γλώσσα που δεν μιλάτε. Μην αναπαράγετε λεξικό υπό πνευματικά δικαιώματα (μεμονωμένες λέξεις με την πηγή τους επιτρέπονται· μεγάλες λίστες και ορισμοί όχι), και ηχογραφείτε μόνο άτομα που συμφώνησαν.
4. Προαιρετικά ηχογραφήστε τη λέξη (βλ. `docs/recording-guide.md`): Opus σε Ogg ή WebM, το πολύ 50 KB.
5. Πατήστε «Download everything» και στείλτε το `glosar-contribution.json` σε ένα issue ή pull request· ένας συντηρητής εκτελεί `python scripts/import_bundle.py glosar-contribution.json` και μετά `python scripts/validate.py`.
6. Αν προτιμάτε αρχεία, αντιγράψτε το `data/dictionaries/example.json` στο `data/dictionaries/<lang>-<headword>.json` (η λέξη-λήμμα χωρίς διακριτικά: `ruq-tinti.json`· μια δεύτερη καταχώριση με το ίδιο λήμμα παίρνει `-2`), επεξεργαστείτε το και εκτελέστε `python scripts/validate.py`.
7. Οι ομιλητές μπορούν να βοηθήσουν περισσότερο ελέγχοντας τις αρχικές καταχωρίσεις και ηχογραφώντας τα αριθμητικά: ανοίξτε ένα issue με το id της καταχώρισης (`rup-tsintsi`) και τη διόρθωσή σας. Λεπτομέρειες στο `docs/contributor-guide.md`.
