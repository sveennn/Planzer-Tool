# Planzer-Tool

**Palettenversand dokumentieren und Übergaben nachvollziehen · Microsoft Power Apps**

Wenn eine Rückfrage zu einer Lieferung eingeht, kann der Versand die Fotos der verpackten Palette, den Speditionsauftrag und die quittierte Abholung zusammen prüfen. Das Planzer-Tool verbindet die mobile Erfassung im Lager mit der Auftragssuche am Desktop und einem automatischen Tagesabschluss.

## Funktionen und Ablauf

### Verpackung erfassen und Abholung quittieren

| Mobile Startseite | Vier Fotoansichten | Übergabe erfassen |
| --- | --- | --- |
| <img src="bilder/mobil.jpg" width="230" alt="Startseite mit Erfassung, Unterschrift und Versand"> | <img src="bilder/fotos.jpg" width="230" alt="Vier Fotofelder und Eingabe der Auftrags- und Trackingnummer"> | <img src="bilder/abholung.jpg" width="230" alt="Leeres Formular für Name, Kontrollschild und Unterschrift"> |

1. Unter **Paletten erfassen** drei Ansichten der Palette und eine Nahaufnahme der Etikette aufnehmen. Ein Tipp auf ein Foto ersetzt eine unscharfe Aufnahme.
2. Die **Trackingnummer** scannen, die **Auftragsnummer** ergänzen und die Fotodokumentation senden.
3. Bei der Abholung erfasst das Versandteam Name und Kontrollschild. Die abholende Person bestätigt die Übernahme auf dem Display. Das Team scannt die QR-Codes der übergebenen Paletten. Beim Senden wählt es den Standort aus. Nach der Übermittlung kehrt das Gerät zum mobilen Menü zurück.

Der erste Scan verbindet die Fotos mit dem Auftrag. Die QR-Scans bei der Abholung halten fest, welche Paletten tatsächlich übergeben wurden.

### Testlauf am Handscanner

Die Aufnahme zeigt eine Testunterschrift, die Standortauswahl und die Bestätigung der Übermittlung auf dem Handscanner.

<a href="medien/uebergabe-testlauf.mp4"><img src="bilder/uebergabe-testlauf.jpg" width="250" alt="Vorschaubild des Testvideos zur Übergabe auf dem Handscanner"></a>

[Testvideo öffnen (MP4, 44 Sekunden)](medien/uebergabe-testlauf.mp4)

### Aufträge am Desktop prüfen

Über **Auftrag suchen** lässt sich ein Vorgang anhand der Auftrags- oder Trackingnummer finden. Die Trefferliste steht links, die Dokumentation des gewählten Auftrags rechts.

| Rückfrage | Wo lässt sie sich klären? |
| --- | --- |
| Wurde die Palette erfasst? | Nummern und Erstellungszeit in der Auftragsansicht abgleichen. |
| Wie war sie verpackt? | Die drei Ansichten der Palette und das Foto der Etikette prüfen. |
| Welches Versandteam hat sie erfasst? | Das Feld **Auftrag erstellt von** zeigt das erstellende Konto. Bei einem Sammelkonto lässt sich das Team zuordnen. |
| Wurde sie abgeholt? | Den Auftrag mit dem zugehörigen Übergabenachweis abgleichen. |

### Tagesabschluss und Hilfe

**Gesendete Paletten** zeigt pro Vorgang die Anzahl der Scans, den Zeitpunkt und den Standort. Enthalten zwei Beispielvorgänge vier und sieben Scans, zählen sie zusammen als elf Paletten. Power Automate summiert die verschickten Paletten aller Standorte und verschickt die Tagesmenge per E-Mail.

Das bebilderte Tutorial erklärt die [Fotoaufnahme](bilder/tutorial.jpg) und das [Bestätigen des Barcodes](bilder/scanner.jpg). Über das [Hilfeformular](bilder/hilfe.jpg) lässt sich eine Frage mit Betreff und Nachricht an die zuständige Kontaktperson senden.

## Eingesetzte Technologien

| Technologie | Einsatz im Projekt |
| --- | --- |
| Microsoft Power Apps | Mobile App für Fotos, Barcode- und QR-Scans, Unterschriften sowie Desktop-App für Suche, Tutorial und Hilfe. |
| Power Fx | Formeln für die Eingabemasken und die App-Logik vom Erfassen bis zur Suche. |
| Microsoft Power Automate | Zeitgesteuerter Tagesabschluss mit einer E-Mail zur standortübergreifenden Versandmenge. |

## Mein Beitrag und Lernweg

Ich habe die Fotodokumentation, die Übergabequittierung und die spätere Suche als zusammenhängenden Ablauf umgesetzt. Dabei war wichtig, die erfasste Palette und die bestätigte Abholung als zwei Schritte abzubilden.

Power Fx habe ich mir in mehreren Projekten selbst beigebracht. Viele Formeln schreibe ich selbst. Microsoft Copilot hat mich unterstützt, wenn ich bei einer Umsetzung feststeckte oder eine Funktion noch nicht kannte. Für die GitHub-Dokumentation habe ich Codex genutzt.

## Projektstand

Das Repository dokumentiert die beiden Power Apps. Die Browseraufnahmen zeigen leere Formulare und Ansichten mit verdeckten Versand- und Kontodaten.
