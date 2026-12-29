# Planzer-Tool

**Palettenversand dokumentieren und Übergaben nachvollziehen**  
Microsoft Power Apps · Mobile und Desktop · Power Automate

Bei einer Rückfrage zu einer Lieferung muss der Versand schnell klären können, wie die Palette verpackt war und wer sie übernommen hat. Das Planzer-Tool verbindet die Fotos aus dem Lager mit dem Speditionsauftrag und der quittierten Abholung durch Planzer.

Im Lager erfassen Mitarbeitende die Palette auf einem mobilen Gerät. Am Desktop kann das Team den Vorgang über die Auftrags- oder Trackingnummer wiederfinden. Zum Tagesabschluss fasst Power Automate die versendeten Paletten aller Standorte in einer E-Mail zusammen.

## Vom Verpacken bis zur Abholung

| 1 · Start auf dem Mobilgerät | 2 · Palette dokumentieren | 3 · Übergabe quittieren |
| --- | --- | --- |
| ![Startseite mit Erfassung, Unterschrift und Versand](bilder/mobil.jpg) | ![Vier Fotofelder und Eingabe der beiden Nummern](bilder/fotos.jpg) | ![Leeres Formular für Name, Kontrollschild und Unterschrift](bilder/abholung.jpg) |

### Verpackung festhalten

Unter **Paletten erfassen** führt die App durch vier Aufnahmen. Zwei Bilder zeigen die Palette schräg von vorne, einmal von links und einmal von rechts. Dazu kommen die Rückseite und eine Nahaufnahme der Etikette. So lässt sich später auch bei einer bereits abgeholten Palette prüfen, wie sie verpackt war.

Ein Tipp auf ein Foto ersetzt eine unscharfe Aufnahme. Anschliessend die **Trackingnummer** scannen, die **Auftragsnummer** ergänzen und die Zuordnung prüfen. Mit **Senden** wird die Dokumentation übermittelt. Die Eingabemaske ist danach für die nächste Palette bereit.

### Abholung bestätigen

Bei der Übergabe erfasst das Versandteam über **Unterschrift erfassen** den Namen der abholenden Person und das Kontrollschild des Fahrzeugs. Die Person bestätigt die Übernahme auf dem Display. Über die **QR-Codes auf den Etiketten** ordnet das Team die tatsächlich übergebenen Paletten der Quittierung zu. **Unterschriften senden** übermittelt die erfassten Nachweise.

Der Scan der Trackingnummer gehört zur Fotodokumentation. Die QR-Scans bei der Abholung halten fest, welche Paletten Planzer übernommen hat. Eine fotografierte Palette kann also noch auf ihre Abholung warten.

## Einen Auftrag am Desktop nachverfolgen


Über **Auftrag suchen** die Auftrags- oder Trackingnummer eingeben und **Suchen** wählen. Links erscheint die Trefferliste, rechts die Dokumentation zum ausgewählten Auftrag.

| Frage aus dem Versand | Wo lässt sie sich klären? |
| --- | --- |
| Wurde die Palette bereits erfasst? | Nummern und Erstellungszeit oben mit dem gesuchten Auftrag abgleichen. |
| Wie war sie verpackt? | Die drei Ansichten der Palette und das Foto der Etikette vergleichen. |
| Wer hat sie versendet? | **Auftrag erstellt von** zeigt das erfassende Versandkonto. Bei einem Sammelkonto ist damit nur das Team zugeordnet. |
| Wurde die Palette abgeholt und von wem? | Den Auftrag mit dem zugehörigen Übergabenachweis abgleichen. Name, Kontrollschild und Unterschrift dokumentieren die Übernahme. |

## Gesendete Paletten und Tagesabschluss

**Gesendete Paletten** zeigt pro Vorgang den Zeitstempel, die Anzahl der Scans und den Standort. Für die Tagesmenge zählt die Summe der Scans. Ein Eintrag mit sieben Scans steht beispielsweise für sieben Paletten.

**Power Automate** versendet zum Tagesabschluss automatisch eine E-Mail mit der Gesamtzahl der verschickten Paletten über alle Standorte. Damit erhält das Team die Tagesmenge, ohne die einzelnen Versandvorgänge manuell zusammenzuzählen.

## Unterstützung am Desktop

### Tutorial

Die bebilderte Anleitung lässt sich mit den Pfeilen schrittweise durchgehen. Die Punkte unten zeigen die aktuelle Position. Das Such-Tutorial erklärt, wie ein Auftrag über beide Nummern gefunden wird. Das mobile Tutorial zeigt unter anderem die Kameravorschau und die Bestätigung des erkannten Barcodes.

| Foto aufnehmen oder ersetzen | Trackingnummer scannen und bestätigen |
| --- | --- |
| ![Tutorial zur Kamera auf dem mobilen Erfassungsgerät](bilder/tutorial.jpg) | ![Tutorial zur Bestätigung des erkannten Barcodes mit dem grünen Haken](bilder/scanner.jpg) |

### Hilfe

Über **Hilfe** lässt sich eine Frage direkt aus der Anwendung an die zuständige Kontaktperson senden. Unter **Betreff** das Problem kurz benennen und in **Nachricht** angeben, bei welchem Schritt es auftritt.

<img src="bilder/hilfe.jpg" width="680" alt="Hilfeformular mit Betreff, Nachricht und Senden">

## Entwicklung mit Power Fx und Copilot

Beim Entwickeln des Planzer-Tools habe ich Microsoft Copilot als KI-Assistenten eingesetzt und mir parallel Power Fx selbst beigebracht. Durch mehrere Projekte und viel eigenes Programmieren schreibe ich heute viele Formeln selbst. Copilot nutze ich gezielt, wenn ich bei einer Umsetzung feststecke oder eine Power-Fx-Funktion noch nicht kenne.

---

Diese Projektübersicht zeigt die Bedienung der beiden Power Apps. Die mobilen Ansichten wurden im Browser ohne aktive Kamera aufgenommen. Sendungsnummern, Etikettendaten, Kontokennung und Kontaktadresse sind verdeckt. Das Repository enthält keine App-Exporte oder Zugangsdaten.
