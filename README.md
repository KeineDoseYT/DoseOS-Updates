# DoseOS-Updates

Dieses Archiv liefert signierte Desktop-Updates für DoseOS auf Debian 13 (amd64).
Ab DoseOS 0.9.0 prüfst du sie unter **Systemeinstellungen → System → DoseOS-Updates**.

## Version 0.10.0

- Dose Files gibt dem vorhandenen KDE-Dateimanager ein blau-violettes Design mit eigenen Ordnersymbolen.
- Suche, Ordnererstellung und Dateiimport sind direkt in der Werkzeugleiste und Ordneransicht erreichbar.
- Die Seitenleiste zeigt Orte, Geräte und den tatsächlich verfügbaren Speicher.

## Version 0.9.1

- Nicht verfügbare KDE-Module erscheinen weder als deaktivierte Karten noch in der Suche.
- Seitenleiste, Überschriften und Einstellungsgruppen einheitlich gestaltet.
- Übersicht auf Version, Updates und Schnellzugriffe reduziert.
- Hintergrundbilder mit Namen versehen und Farbschema-Auswahl vereinfacht.
- Leere Audiogeräte-Karten und doppelte Arbeitsflächen-Einstellungen entfernt.

## Version 0.9.0

- Weiße Ecken um die integrierte Einstellungsoberfläche entfernt.
- Dopplung im Fenstertitel korrigiert.
- Updateprüfung und gemeinsame Installation aus den Systemeinstellungen ergänzt.
- Änderungen der installierten und der angebotenen Version sichtbar gemacht.

APT prüft die Pakete über den separaten [DoseOS-Archivschlüssel](doseos-archive-keyring.asc).
Der Fingerabdruck lautet `90DB 1915 B515 A8C4 7312 8C58 4C3A 4391 EBE2 0DF3`.
Die [passenden KDE- und KWin-Quellen](apt/source/0.10.0/) stehen neben den Paketen bereit.
