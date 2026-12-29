# Planzer-Tool

**Palettenversand dokumentieren und Übergaben nachvollziehen · Microsoft Power Apps**

Bei Rückfragen zu einer Lieferung kann das Versandteam die Auftragsdaten, die Fotos der verpackten Palette und die quittierte Abholung gemeinsam prüfen. Das Planzer-Tool verbindet die mobile Erfassung im Lager mit der Auftragssuche am Desktop und einem automatischen Tagesabschluss.

## Funktionen und Ablauf

### Verpackung erfassen und Abholung quittieren

| Mobile Startseite | Vier Fotoansichten | Übergabe erfassen |
| --- | --- | --- |
| <img src="bilder/mobil.jpg" width="230" alt="Mobiles Menü mit Erfassung, Unterschrift und Versand"> | <img src="bilder/fotos.jpg" width="230" alt="Vier Fotofelder und Eingabefelder für Auftrags- und Trackingnummer"> | <img src="bilder/abholung.jpg" width="230" alt="Leeres Formular für Name, Kontrollschild und Unterschrift"> |

1. Unter **Paletten erfassen** nimmt das Versandteam drei Ansichten der Palette und eine Nahaufnahme der Etikette auf. Mit einem Tipp auf ein Foto lässt sich die Aufnahme ersetzen.
2. Das Team scannt die **Trackingnummer**, ergänzt die **Auftragsnummer** und sendet die Fotodokumentation.
3. Bei der Abholung erfasst das Team den Namen und das Kontrollschild. Die abholende Person bestätigt die Übernahme auf dem Display. Das Team scannt die QR-Codes der übergebenen Paletten und sendet die Bestätigung.

Beim ersten Scan wird die Fotodokumentation dem Auftrag zugeordnet. Die QR-Scans bei der Abholung halten fest, welche Paletten tatsächlich übergeben wurden.

Die App ordnet den Standort automatisch anhand des angemeldeten Benutzerkontos zu. Zum Beispiel gehören `user01` und `user02` zum Standort Arbon und `user03` zum Standort Bülach.

### Testlauf am Handscanner

Das 44 Sekunden lange Testvideo zeigt die Erfassung einer Testunterschrift und die Bestätigung der Übermittlung. Es stammt aus einer früheren Version, in der das Versandteam den Standort beim Senden manuell auswählte.

https://github.com/user-attachments/assets/667bfeb3-5749-49db-b114-68556c6f5e54

### Aufträge am Desktop prüfen

Über **Auftrag suchen** lässt sich ein Vorgang anhand der Auftrags- oder Trackingnummer finden. Links steht die Trefferliste, rechts die Dokumentation zum gewählten Auftrag.

![Auftragssuche in der Desktop-App mit Trefferliste, Palettenfotos und verpixelten Auftragsdaten](bilder/desktop-auftragssuche.jpg)

| Rückfrage | Wo lässt sie sich klären? |
| --- | --- |
| Wurde die Palette erfasst? | Auftragsnummer, Trackingnummer und Erstellungszeit in der Auftragsansicht abgleichen. |
| Wie war sie verpackt? | Die drei Ansichten der Palette und das Foto der Etikette prüfen. |
| Welches Versandteam hat sie erfasst? | Das Feld **Auftrag erstellt von** zeigt das Benutzerkonto, mit dem der Auftrag erfasst wurde. Bei einem Sammelkonto lässt sich das Team zuordnen. |
| Wurde sie abgeholt? | Den Auftrag mit dem Übernahmenachweis abgleichen. |

### Versandübersicht und Tagesabschluss

Unter **Gesendete Paletten** zeigt die Desktop-App pro Vorgang den Zeitstempel, die Anzahl der Scans und den Standort. Power Automate addiert die Zahl der verschickten Paletten über alle Standorte und sendet die Tagesmenge per E-Mail.

<img src="bilder/desktop-versand.jpg" width="620" alt="Versandübersicht am Desktop mit Zeitstempeln, Scanmengen und Standorten">

### Tutorial und Hilfe am Desktop

Das Tutorial erklärt, wie das Versandteam die Palette fotografiert und einen erkannten Barcode bestätigt.

| Fotoaufnahme | Barcode bestätigen |
| --- | --- |
| ![Tutorial zur Fotodokumentation am Handscanner](bilder/tutorial.jpg) | ![Tutorial zum Bestätigen eines erkannten Barcodes am Handscanner](bilder/scanner.jpg) |

Im Hilfeformular kann das Team eine Frage mit Betreff und Nachricht an die zuständige Kontaktperson senden.

![Hilfeformular der Desktop-App mit Feldern für Betreff und Nachricht](bilder/hilfe.jpg)

## Eingesetzte Technologien

| Technologie | Einsatz im Projekt |
| --- | --- |
| Microsoft Power Apps | Mobile App für Fotos, Barcode- und QR-Scans sowie Unterschriften. Desktop-App für Auftragssuche, Versandübersicht, Tutorial und Hilfe. |
| Power Fx | Formeln für Eingabemasken, Standortzuordnung und Auftragssuche. |
| Microsoft Power Automate | Zeitgesteuerter Tagesabschluss mit einer E-Mail zur standortübergreifenden Versandmenge. |

## Mein Beitrag und Lernweg

Ich habe die Fotodokumentation, die Bestätigung der Abholung und die spätere Suche als zusammenhängenden Ablauf umgesetzt. Dabei habe ich gelernt, wie ich die Erfassung einer Palette und ihre tatsächliche Übergabe als separate Schritte abbilden kann.

Power Fx habe ich mir in mehreren Projekten selbst beigebracht. Viele Formeln schreibe ich selbst. Microsoft Copilot hat mich unterstützt, wenn ich bei einer Umsetzung feststeckte oder eine Funktion noch nicht kannte.
