# בײַטראָגן — GLOSAR

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · **ייִדיש** · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

ווערסיע: 0.2.1 · לעצטע אַקטואַליזירונג: 2026-11-20

1. פֿאָרקט דעם רעפּאָזיטאָריע.
2. קאָפּירט `data/dictionaries/example.json` אין `data/dictionaries/` און רעדאַגירט עס.
3. לאָזט לויפֿן `python scripts/validate.py`.
4. עפֿנט אַ pull request — דאַטן־בײַטראָגן דאַרפֿן קיין פּראָגראַמירן נישט.

## כּללים

- איין איינטראָג = איין טעקע.
- ציטירט תּמיד אַ קוואַל.
- טראָגט בײַ נאָר מאַטעריאַל וואָס איר מעגט לעגאַל טיילן (קיין קאָפּירטער טעקסט אונטער קאָפּירעכט).
- זײַט גוט: זעט דעם פֿירונג־קאָדעקס.

## צוגעבן ווערטער און אויפֿנעמונגען

1. עפֿנט די זײַט (`index.html`, אָדער https://glosar.chiuta.ro) און גייט צום טאַב „צולייגן“: קלײַבט די שפּראַך, שרײַבט דאָס וואָרט און זײַן באַטײַט אין מינדסטנס איין שפּראַך, קלײַבט דעם וואָרט־טייל, און לייגט צו דעם דיאַלעקט און דעם אויסלייג־סיסטעם אויב איר קענט זיי.
2. גיט תּמיד דעם מקור: אַ בוך אָדער אַ וועב־זײַט (מיט איר אַדרעס), אָדער דער רעדנער פֿון וועמען איר האָט געהערט דאָס וואָרט. באַצייכנט אַן איינטראָג `sourced` נאָר ווען איר האָט עס קאָפּירט פֿון אַ פּובליקירטן מקור, און `reviewed` נאָר ווען אַן אַנדער רעדנער ווי איר האָט עס באַשטעטיקט און געגעבן זײַן נאָמען.
3. שרײַבט נאָר וואָס איר ווײַסט אָדער קענט ציטירן; פֿולט קיינמאָל נישט אויס אַ לאַקונע פֿון זכּרון פֿאַר אַ שפּראַך וואָס איר רעדט נישט. קאָפּירט נישט קיין ווערטערבוך אונטער קאָפּירעכט (איינציקע ווערטער מיט זייער מקור זענען אָוקיי; לאַנגע רשימות און דעפֿיניציעס נישט), און נעמט אויף נאָר מענטשן וואָס האָבן מסכּים געווען.
4. אָפּציאָנעל נעמט אויף דאָס וואָרט (זעט `docs/recording-guide.md`): Opus אין Ogg אָדער WebM, הויכסטנס 50 KB.
5. דריקט „אַראָפּלאָדן אַלץ“ און שיקט `glosar-contribution.json` אין אַן issue אָדער אַ pull request; אַ אָפּהאַלטער לאָזט לויפֿן `python scripts/import_bundle.py glosar-contribution.json` און דערנאָך `python scripts/validate.py`.
6. אויב איר בעסער וועלט טעקעס, קאָפּירט `data/dictionaries/example.json` צו `data/dictionaries/<lang>-<headword>.json` (דאָס קאָפּ־וואָרט אָן דיאַקריטיקס: `ruq-tinti.json`; אַ צווייטער איינטראָג מיט דעם זעלבן קאָפּ־וואָרט באַקומט `-2`), רעדאַגירט עס און לאָזט לויפֿן `python scripts/validate.py`.
7. רעדנער קענען אַמערסטן העלפֿן דורך איבערקוקן די אָנהייב־איינטראָגן און אויפֿנעמען די נומערן: עפֿנט אַן issue מיט דער איינטראָג־id (`rup-tsintsi`) און אײַער ריכטונג. פּרטים אין `docs/contributor-guide.md`.
