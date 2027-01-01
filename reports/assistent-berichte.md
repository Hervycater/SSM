# Berichte: Assistent

## 2026-12-30_17-45_assistent_prozessregel-festhalten

**Status:** abgeschlossen
**Arbeitsauftrag (Wortlaut) und Bezug:** Der Projektinhaber erklärte, dies sei ein guter Moment, den ersten Bericht des Assistenten zu schreiben und die gewonnene Erkenntnis für zukünftige Projekte festzuhalten. Anschließend wurde der Assistent angewiesen: „Ich habe den Fehler behoben und deine Branch nun richtig benannt. Erfülle nun den Arbeitsauftrag.“ Bezug: Gespräch zur Schreibberechtigung des Product Managers für Spezifikationen, zur geltenden README-Regel und zur Einrichtung des Assistenten-Berichts. Berichtsdatei: `reports/assistent-berichte.md`.
**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt
- Die Branch `agent/assistent` wurde geprüft; sie existiert und steht auf demselben Commit wie `main` (Stand: `2a16ad7`). Damit war kein Merge-Schritt erforderlich.
- Die README, die eigene Rollenanweisung und die vorhandene Berichtsdatei wurden geprüft. Die Berichtsdatei war leer; dieser erste Eintrag wurde angelegt.
- Die im Gespräch gewonnene Prozess-Erkenntnis wurde als Empfehlung für zukünftige Projekte dokumentiert, ohne die geltenden Regeln dieses Projekts zu ändern.

### Besprochen und entschieden
- **Entscheidung des Projektinhabers:** Die README von SSM wird zum jetzigen Zeitpunkt nicht geändert.
- **Entscheidung des Projektinhabers:** Im aktuellen SSM-Arbeitsauftrag legt der Product Manager weiterhin eine neue Spezifikationsdatei als Entwurf an, statt eine bestehende Spezifikationsdatei zu konsolidieren oder zu überarbeiten.
- **Entscheidung des Projektinhabers:** Die bestehende Regelung bleibt für SSM maßgeblich; die erkannte Prozessverbesserung soll als Erkenntnis für zukünftige Projekte festgehalten werden.
- **Keine Freigabe oder Regeländerung:** Dieser Bericht ändert weder die README noch die Rechte des Product Managers in SSM.

### Annahmen und Vorschläge
- **Empfehlung für zukünftige Projekte:** Schreibberechtigung auf einem eigenen Branch und Befugnis, Inhalte verbindlich freizugeben, sollten ausdrücklich als zwei getrennte Dinge geregelt werden.
- **Begründung:** Ein Agent kann auf seinem eigenen Branch einen bestehenden Entwurf überarbeiten oder einen neuen Entwurf erstellen, ohne dadurch die verbindliche Projektgrundlage zu ändern. Die verbindliche Fassung bleibt bis zur Prüfung und Freigabe durch den Projektinhaber unangetastet. Dadurch wird unnötige Doppelarbeit vermieden, ohne die Entscheidungs- und Freigabehoheit des Projektinhabers einzuschränken.
- **Mögliche Regel für zukünftige Projekte:** „Der zuständige Agent darf die ihm zugewiesenen Spezifikationsdateien auf seinem eigenen Branch im Rahmen eines Arbeitsauftrags als Entwurf erstellen und überarbeiten. Änderungen werden erst durch Prüfung, Freigabe und Zusammenführung durch den Projektinhaber verbindlich.“
- **Alternative:** Wenn ein Projekt bewusst verlangt, dass Agenten ausschließlich neue Entwurfsdateien anlegen, sollte diese Einschränkung ausdrücklich als Prozessentscheidung dokumentiert werden. Sie sollte nicht unbeabsichtigt aus einer unklaren Trennung von Schreibrecht und Freigaberecht entstehen.
- **Abgrenzung zu SSM:** Diese Empfehlung ist keine geltende SSM-Regel. In SSM gilt weiterhin die README, insbesondere Grundregel 4: Spezifikationen ändert nur der Projektinhaber; der Product Manager legt neue Spezifikationsdateien im Status Entwurf nur im Arbeitsauftrag an und ändert bestehende Spezifikationsdateien nicht.

### Offene Punkte
- Keine. Der Bericht ist erstellt. Die Übernahme der Empfehlung in Regeln eines zukünftigen Projekts ist dort durch dessen Projektverantwortliche zu entscheiden.

### Rückfragen und Folgeentscheidungen
- Keine.

### Änderungsbedarf an bestehenden Dateien
- Keine Änderungen vorgeschlagen, die in SSM jetzt vorzunehmen wären. Eine mögliche spätere Überarbeitung der README wäre eine gesonderte Entscheidung des Projektinhabers und ist ausdrücklich nicht Teil dieses Arbeitsauftrags.

### Testergebnisse
- Keine Tests ausgeführt; es handelt sich um eine Dokumentations- und Prozessaufgabe.
- Repository-Prüfung: `agent/assistent` und `main` waren vor der Änderung identisch; die Berichtsdatei war auf beiden Branches leer.

### Selbstprüfung
- Ausschließlich `reports/assistent-berichte.md` wurde geändert.
- Auf `agent/assistent` gearbeitet; `main` war bereits vollständig enthalten.
- Bericht verwendet Format A und enthält alle vorgeschriebenen Abschnitte.
- Entscheidungen des Projektinhabers, Empfehlungen des Assistenten und offene Punkte sind getrennt.
- README, Rollenanweisungen, Spezifikationen und andere Dateien wurden nicht geändert.
- Der Bericht wird über einen Pull Request zur Prüfung durch den Projektinhaber vorgelegt.

## 2026-12-31_16-00_assistent_projektstand-und-uebernahme

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:** Allgemeines Gespräch. Der Projektinhaber bat den Assistenten, einen neuen Bericht zu erstellen, den bisherigen Projektverlauf zusammenzufassen und für alle Assistenten-Berichte einen Pull Request nach `main` vorzubereiten, den der Projektinhaber nur noch annehmen muss. Bezug: Projektbegleitung DriveSim / SSM, Produktumfang Ausbaustufe 1, Abstimmung der Produktentscheidungen D15–D26, Prüfung des konsolidierten Produktentwurfs sowie Vorbereitung der sauberen Übernahme von Produktdokumenten.  
**Abbruchgrund und nächster Schritt:** Entfällt. Der Bericht wurde ergänzt und wird über einen separaten Pull Request zur Prüfung vorgelegt. Der Pull Request wird nicht durch den Assistenten gemergt.

### Erledigt
- Den bisherigen Assistenten-Bericht vom 2026-12-30 beibehalten und diesen neuen Eintrag chronologisch ergänzt. Der vorhandene Eintrag wurde nicht ersetzt.
- Den Projektverlauf seit dem ersten Bericht zusammengefasst: Produktumfang Stufe 1, Klärung der Produktentscheidungen, Konsolidierung durch den Product Manager, Prüfung des Ergebnisses und Vorbereitung einer sauberen Übernahme nach `main`.
- Den Status der Produktdokumente und der offenen geometrischen 2-Meter-Frage festgehalten.
- Die Trennung zwischen Product-Manager-Berichten und Assistenten-Berichten beibehalten. Für die Assistenten-Berichte wird ein eigener Pull Request vorbereitet.
- Keine Produktentscheidung getroffen, keine Spezifikation freigegeben und keinen Pull Request gemergt.

### Besprochen und entschieden

#### Entscheidungen des Projektinhabers zur Produktausbaustufe 1
Die folgenden Entscheidungen wurden im Gespräch ausdrücklich bestätigt und sind in der konsolidierten Produktspezifikation als D1–D26 nachzuführen:

- **Grundumfang:** Ausbaustufe 1 behandelt das Fahren auf einer geraden, in beide Richtungen unbegrenzten Straße mit drei Fahrspuren. Kurven gehören nicht zum Umfang dieser Simulation.
- **Fahrzeugbewegung:** Vorwärts- und Rückwärtsfahrt, Beschleunigung, Bremsen und die jeweiligen Höchstgeschwindigkeiten sind festgelegt. Vorwärts beträgt die Höchstgeschwindigkeit 72 km/h, rückwärts 18 km/h. Die Beschleunigung beträgt 5 m/s², die Bremsverzögerung 9 m/s².
- **Gleichzeitige Eingaben:** Gleichzeitiges Vorwärts- und Rückwärts-Eingeben hebt den Antriebsbefehl auf. Entsprechendes gilt für gegenläufige Lenkbefehle. Bremsen hat Vorrang vor dem Antrieb.
- **Richtungswechsel:** Wird während der Fahrt ausschließlich die Gegenrichtung angefordert, bremst das Fahrzeug zunächst bis zum Stillstand und beschleunigt erst danach in die neue Richtung.
- **Rollen ohne Gas und Bremse:** Ohne Gas- oder Bremseingabe wird eine konstante Verzögerung von 1 m/s² angewendet, unabhängig von der Antriebsart.
- **Neustart:** Das Fahrzeug wird in die festgelegte Ausgangslage zurückgesetzt: mittlere von drei Spuren, mittig und vollständig innerhalb der Spur, parallel zur Straße und vorwärts ausgerichtet, Geschwindigkeit 0 km/h, Zustand „Bereit“. Nach dem Neustart muss der Nutzer erneut Start drücken.
- **Straßenverlassen:** Die rote Markierung erscheint, sobald das Fahrzeug teilweise oder vollständig außerhalb der Straße ist, und verschwindet erst wieder, wenn es vollständig auf der Straße steht. In Stufe 1 gibt es nur die beiden seitlichen Straßengrenzen; Anfang und Ende der unendlichen Straße sind keine Grenzen.
- **Fokusverlust:** Im Zustand „Bereit“ bleibt der Zustand unverändert. Während der Fahrt wird automatisch pausiert und die aktive Eingabe gelöscht. Ein bereits abgebrochener Zustand wird nicht in eine normale Pause umgewandelt.
- **Lenkverhalten:** Die Lenkstärke ist geschwindigkeitsabhängig. Sie steigt bis 40 % der jeweiligen Höchstgeschwindigkeit auf ihr Maximum und fällt danach bis auf 30 % bei Höchstgeschwindigkeit ab. Die maximale Gierrate beträgt 45°/s. Die gleiche relative Kennlinie gilt vorwärts und rückwärts.
- **Kurven und Geometrie:** Obwohl die Straße gerade ist, kann das Fahrzeug seine Ausrichtung ändern. Bewertet wird die Gierrate in Grad pro Sekunde, nicht die Krümmung einer gefahrenen Kurve.

#### Dokumentations- und Prozessentscheidungen
- **README:** Der Projektinhaber möchte die README aktuell nicht ändern.
- **Product Manager:** Für den damaligen Arbeitsauftrag sollte der Product Manager neue Entwurfsdateien anlegen und keine bestehenden Spezifikationen überschreiben. Diese projektbezogene Regel blieb maßgeblich.
- **Zusammenführung:** Die konsolidierte Produktspezifikation soll als neue Datei `specs/product-stufe-1.md` geführt werden. Sie bleibt bis zur ausdrücklichen Freigabe durch den Projektinhaber ein Entwurf.
- **Offener Punkt:** O1-001, die genaue Messregel für die geometrische 2-Meter-Abbruchgrenze, bleibt die einzige offene Produktfrage in der konsolidierten Spezifikation. QA-20 ist bis zu dieser Entscheidung nicht vollständig ausführbar.
- **Historische Entwürfe:** Frühere Entwürfe sollen später nachvollziehbar unter `specs/history/product-stufe-1/` archiviert werden. Die Archivierung ist ein separater Schritt und wurde nicht in den Übernahme-PR aufgenommen.
- **Übernahme der Produktdokumente:** Produktbericht und konsolidierte Spezifikation sollen gemeinsam und sauber in einem PR übernommen werden. Die vier Zwischenentwürfe sollen nicht ungeprüft mit in diesen PR gelangen.

### Annahmen und Vorschläge
- **Technische Parameter:** Fahrzeugabmessungen, Spurbreiten und gegebenenfalls Toleranzen sind im konsolidierten Produktentwurf als technische bzw. Schnittstellen-Details nachgelagert. Sie sollten vor der Implementierung so festgelegt werden, dass die Abnahmekriterien eindeutig ausführbar sind. Dies wurde als Prüfhinweis benannt, nicht als zusätzliche Produktentscheidung.
- **Geometrische 2-Meter-Messung:** Der Simulations-Agent soll eine Messmethode untersuchen und einen Vorschlag liefern. Die Untersuchung soll insbesondere klar zwischen Abstand zur seitlichen Straßengrenze, äußerstem Punkt der Fahrzeugkontur und möglichen Überschreitungen zwischen Simulationszeitschritten unterscheiden. Ein Vorschlag des Agenten ersetzt nicht die Entscheidung des Projektinhabers.
- **PR #1:** Der ursprüngliche Product-Manager-PR enthält neben dem konsolidierten Entwurf und den Berichten auch vier Zwischenentwürfe. Er sollte deshalb nicht unverändert gemergt werden.
- **PR #3:** Als saubere Alternative wurde PR #3 vorbereitet. Er enthält ausschließlich `specs/product-stufe-1.md` und `reports/product-manager-berichte.md`. Er ist offen und nicht gemergt; die Freigabe und der Merge liegen beim Projektinhaber.
- **Assistenten-Berichte:** Dieser Bericht soll separat in einem eigenen PR übernommen werden. Damit werden die Berichte des Assistenten nicht mit dem Product-Manager-PR vermischt.

### Offene Punkte
- **O1-001 – geometrische 2-Meter-Messregel:** Entscheidung des Projektinhabers steht noch aus. Die Messmethode soll zunächst als Vorschlag des Simulations-Agenten erarbeitet und anschließend gemeinsam geprüft werden.
- **Freigabe der Produktspezifikation:** `specs/product-stufe-1.md` ist weiterhin ein Entwurf. Der Projektinhaber muss den Entwurf prüfen und ausdrücklich freigeben.
- **Übernahme der Berichte:** Der vorliegende Assistenten-Bericht muss vom Projektinhaber über den zugehörigen Pull Request angenommen werden.
- **Archivierung:** Die Zwischenentwürfe sollen zu einem späteren Zeitpunkt nach `specs/history/product-stufe-1/` verschoben bzw. dort eingeordnet werden. Das ist noch nicht erfolgt.
- **PR #1:** Der ältere Product-Manager-PR wurde in diesem Arbeitsgang nicht verändert oder geschlossen.

### Rückfragen und Folgeentscheidungen
- Keine Rückfrage erforderlich. Der Projektinhaber hat die Erstellung des Berichts und die Vorbereitung eines Pull Requests ausdrücklich beauftragt.
- Der Projektinhaber entscheidet über Annahme und Merge des Assistenten-PR sowie über die Freigabe des Produktentwurfs.

### Änderungsbedarf an bestehenden Dateien
- Ausschließlich `reports/assistent-berichte.md` wurde auf dem vorgesehenen Branch ergänzt.
- Keine Änderung an README, Spezifikationen, Rollenanweisungen, Product-Manager-Berichten oder anderen Projektdateien.
- Keine Änderung an `main`.

### Testergebnisse
- Keine Softwaretests ausgeführt; Gegenstand war die Dokumentation und Zusammenfassung des Projektverlaufs.
- Repository-Prüfung: Der Branch `agent/assistent` enthält einen bisherigen Berichtseintrag. Der Branch liegt gegenüber `main` zurück; deshalb wurde die Übernahme auf die eigene Berichtsdatei beschränkt und kein Merge der Branches vorgenommen.
- Die in PR #3 enthaltenen Produktdateien wurden in der vorherigen Sitzung bytegenau mit ihren Quellen auf `agent/product-manager` verglichen. PR #3 enthält laut Commit-Vergleich genau zwei Dateien und ist nicht gemergt.

### Selbstprüfung
- Ausschließlich `reports/assistent-berichte.md` wurde geändert.
- Auf dem vorgesehenen Branch `agent/assistent` gearbeitet.
- Der vorherige Berichtseintrag blieb erhalten; der neue Eintrag wurde angehängt.
- Allgemeines Gespräch korrekt als Arbeitsauftrag dokumentiert.
- Entscheidungen des Projektinhabers, Empfehlungen des Assistenten und offene Punkte sind getrennt.
- Keine Produktentscheidung getroffen, keine Freigabe erteilt und kein Merge ausgeführt.
- Bericht enthält den Projektstand und die offenen Punkte so, dass die nächste Sitzung ohne undokumentierten Kontext fortgesetzt werden kann.


---

# Sitzungsbericht – Branch-Synchronisierung und Projektstand

**Datum:** 01.01.2027  
**Arbeitsauftrag (Wortlaut):** „Bringe alle Branches auf denselben stand und schreibe dann einen Bericht, über das bisher erreichte. Dazu habe ich ein besonderes Learning, dass du festhalten sollt, dass ich bei den nächsten Projekten anweden möchte.“

## Ergebnis der Branch-Synchronisierung

Als gemeinsamer Zielstand wurde der aktuelle Stand von `main` verwendet:

`66efd7cc7621f4087a11113070215d923868224d`

Folgende Branches wurden auf diesen Commit vorgezogen und anschließend per Vergleich verifiziert:

- `agent/assistent-berichte-uebernahme`
- `agent/product-manager`
- `agent/product-stufe-1-uebernahme`
- `agent/qa`
- `agent/simulation`
- `agent/ui`

Diese sechs Branches sind damit identisch zu `main`.

**Ausnahme: `agent/assistent`.** Dieser Branch enthält zwei eigene Commits, die in `main` nicht enthalten sind, und lag zugleich 56 Commits hinter `main`. Ein einfaches Vorziehen würde die beiden eigenen Commits verwerfen. Deshalb wurden sie nicht überschrieben. Zur Übernahme des aktuellen `main`-Stands in diesen Branch wurde PR #8 eröffnet: https://github.com/Hervycater/SSM/pull/8. Der PR ist offen und nicht gemergt. Die Synchronisierung dieses letzten Branches ist daher noch nicht abgeschlossen und erfordert die Entscheidung des Projektinhabers über den PR. `main` wurde nicht verändert.

## Bisher erreichtes im Projekt

### Produktdefinition

- Die Produktspezifikation für Ausbaustufe 1 liegt als `specs/product-stufe-1.1.md` vor.
- Version 1.1 ist laut Dokument ausdrücklich freigegeben (01.01.2027).
- Die Spezifikation beschreibt die erste Ausbaustufe „Fahren“ und enthält keine offenen Produktpunkte.
- Die technischen Schnittstellenfragen sind ausdrücklich als technische Aufgaben für nachgelagerte Spezifikationen abgegrenzt.

### Entscheidungen zur 2-Meter-Abbruchgrenze

Die Entscheidungen D27 bis D30 sind in `docs/decisions.md` dokumentiert:

- D27: Messung über die vier Fahrzeugecken; maßgeblich ist der größte senkrechte Abstand zur jeweiligen äußeren Fahrbahngrenze.
- D28: Der erste Schwellenübertritt innerhalb eines Zeitschritts wird erkannt; angehalten wird auf der tatsächlichen berechneten Trajektorie.
- D29: Der geometrische Fahrzeugmittelpunkt ist translatorischer Referenzpunkt und Rotationsbezug.
- D30: Abbruch bei `d_max(t) >= 2.00 m`, also auch bei exakt 2,00 Metern.

### Technischer Stand

- Die technische Ausarbeitung der Schnittstellen und Architektur steht noch aus.
- Die Dateien `specs/simulation.md`, `specs/road.md`, `specs/car.md` und `specs/ui.md` sind noch nicht mit freigegebenen Schnittstellenspezifikationen gefüllt.
- `docs/architecture.md` ist noch nicht ausgearbeitet.
- Eine Implementierung der Simulation oder Oberfläche ist noch nicht begonnen bzw. durch diesen Bericht nicht belegt.
- Es wurden im Rahmen dieses Auftrags keine Softwaretests ausgeführt.

### Prozess- und Repository-Stand

- Die verbindliche Produktspezifikation und die Entscheidungen sind auf `main` vorhanden.
- Die sechs oben genannten Agenten-/Übernahmebranches sind mit `main` synchron.
- PR #8 ist der einzige noch ausstehende Schritt, um auch `agent/assistent` auf den aktuellen Stand zu bringen, ohne seine zwei eigenen Commits zu verlieren.
- Es wurden keine Produktentscheidungen getroffen, keine Spezifikationen freigegeben und kein PR gemergt.

## Learning für zukünftige Projekte

**Entscheidung / ausdrücklicher Wunsch des Projektinhabers:**

> In der Zukunft darf Projektassistent die Freigabetabelle überarbeiten. Die Freigabetabelle ist in einer separaten Datei, die nur der Projektassistent bearbeiten darf, aber von allen regelmäßig gelesen werden muss.

**Einordnung für die Anwendung in zukünftigen Projekten:**

- Die Freigabetabelle liegt in einer eigenen, von der README getrennten Datei.
- Ausschließlich der Projektassistent darf diese Datei bearbeiten und aktuell halten.
- Alle Agenten und Beteiligten müssen die Freigabetabelle regelmäßig lesen und vor der Arbeit prüfen.
- Die Freigabetabelle ist die maßgebliche Quelle für den Freigabestatus von Spezifikationen.

Dieses Learning ist für zukünftige Projekte festgehalten. Es ändert nicht automatisch die derzeitige README oder Zuständigkeitsregeln von DriveSim.

## Offene Punkte

1. PR #8 prüfen und über die Übernahme von `main` in `agent/assistent` entscheiden.
2. Anschließend die Synchronisierung aller Branches erneut verifizieren.
3. Als nächster fachlicher Projektschritt: technische Architektur und Schnittstellenspezifikationen für Ausbaustufe 1 ausarbeiten, bevor Implementierungsaufträge vergeben werden.

## Selbstprüfung

- Die Branches wurden verglichen; sechs Branches wurden ohne Verlust eigener Commits auf den aktuellen `main`-Stand vorgezogen.
- `agent/assistent` wurde wegen zweier eigener Commits nicht überschrieben; PR #8 bewahrt diese Historie und wartet auf die Entscheidung des Projektinhabers.
- Der Bericht wurde in der vorgesehenen Berichtsdatei ergänzt.
- Das Learning wurde ausdrücklich als Regel für zukünftige Projekte festgehalten und nicht stillschweigend auf DriveSim angewendet.
- Keine Änderung an `main`, README, Spezifikationen oder Entscheidungen.
- Keine Freigabe und kein Merge vorgenommen.
