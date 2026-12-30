# Berichte: Product Manager

## 2026-12-30_13-00_product-manager_umfang-stufe-1

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
„Arbeitsauftrag: Produktumfang der Ausbaustufe 1 ausarbeiten“. Adressat: Product Manager. Aufgabe: vollständigen, prüfbaren Produktumfang für Ausbaustufe 1 „Fahren“ ausarbeiten. Betroffene Dateien: neue Datei `specs/product-stufe-1-entwurf.md` und Fortführung dieser Berichtsdatei. Arbeitsgrundlage ausschließlich aktueller Stand von `main`. Bestehende Spezifikationen, `README.md`, `docs/decisions.md` und Rollenanweisungen dürfen nicht geändert werden. Fremde Rollenanweisungen der Simulation, UI und QA durften für diesen Auftrag gelesen werden. Keine Implementierung, Freigabe oder Produktentscheidung. Definition of Session Done: vollständiger Entwurf mit den geforderten Abschnitten, offene Fragen und Lücken dokumentiert, bestehende Spezifikationen unverändert, Bericht Format A abgeschlossen und Pull Request eröffnet.

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- README, Product-Manager-Rollenanweisung, Simulations-Agent-Rollenanweisung, UI-Agent-Rollenanweisung und QA-Agent-Rollenanweisung auf `main` gelesen.
- Relevante Spezifikationen auf `main` geprüft: `specs/product.md`, `specs/simulation.md`, `specs/road.md`, `specs/car.md`, `specs/traffic.md`, `specs/neural-network.md`, `specs/training.md` und `specs/ui.md`. Die vorhandenen Dateien waren leer; `specs/traffic.md` war unter diesem Pfad nicht vorhanden.
- `docs/decisions.md` und `docs/architecture.md` auf `main` geprüft; beide Dateien sind leer.
- Vorhandene Berichte auf `main` geprüft. `reports/simulation-berichte.md` ist leer. `reports/ui-berichte.md` und `reports/qa-berichte.md` waren unter den in der README benannten Pfaden nicht vorhanden. Die eigene Berichtsdatei auf `agent/product-manager` war leer.
- Branchvergleich durchgeführt: `agent/product-manager` war zu Sitzungsbeginn mit `main` identisch (0 Commits voraus, 0 Commits zurück). Damit enthielt der PM-Branch bereits den aktuellen Stand von `main`; ein zusätzlicher Merge war nicht erforderlich.
- Neue Spezifikationsdatei `specs/product-stufe-1-entwurf.md` erstellt und ausdrücklich als „Entwurf – nicht freigegeben“ gekennzeichnet.
- Den Umfang in belegte README-Vorgaben, Produktvorschläge und offene Entscheidungen getrennt. Muss-Funktionen, Nicht-Ziele, Nutzerinteraktionen, erwartetes Verhalten, Erfolgskriterien, Abnahmekriterien und Abhängigkeiten zu den Schnittstellenspezifikationen dokumentiert.
- Offene Entscheidungen insbesondere zu Tastenbelegung, Fahrphysik, Straßenranddefinition, Erkennungssemantik, Rückmeldung, Start/Pause/Reset, Kurven, Prüfdauer für Endlosigkeit und Browserunterstützung nummeriert.
- Diese Berichtsdatei in Format A fortgeführt. Keine bestehende Spezifikationsdatei wurde geändert.

### Besprochen und entschieden

Keine zusätzlichen Absprachen oder Entscheidungen des Projektinhabers in dieser Sitzung. Der Arbeitsauftrag selbst erteilt keine Entscheidungskompetenz über die offenen Produktfragen. Es wurde keine Produktentscheidung getroffen und keine Spezifikation freigegeben.

### Annahmen und Vorschläge

- **Vorschlag:** Straßenverlassen sollte als Simulationszustand oder eindeutig abfragbares Ereignis bereitgestellt werden. Begründung: Die Simulation ist für Berechnung und Erkennung zuständig; die UI soll den gelieferten Zustand anzeigen und keine eigene Fahrphysik oder Erkennungslogik berechnen.
- **Vorschlag:** Die Erkennung sollte dem Projektinhaber in der Browseransicht sichtbar gemacht werden. Begründung: Die Stufe soll im Browser beurteilt werden können. Die Form der Anzeige bleibt eine Entscheidung des Projektinhabers.
- **Vorschlag:** Die Endlosigkeit sollte in QA über eine festzulegende Mindestdauer oder Mindeststrecke geprüft werden. Begründung: Ein endlicher Test kann mathematische Unendlichkeit nicht beweisen; er kann nur das Ausbleiben eines Straßenendes im vereinbarten Prüfbereich beobachten.
- **Vorschlag:** Das in der README genannte Erfolgskriterium von 8/10 Testfahrten über je 60 Sekunden wird nicht auf Stufe 1 übertragen. Es beschreibt das spätere Ergebnis des Trainings und setzt Funktionen voraus, die ausdrücklich nicht zu Stufe 1 gehören.
- **Vorschlag:** Straßenverlassen sollte zunächst keine automatisch angenommene Folge wie Bremsen, Zurücksetzen oder Fahrtabbruch auslösen. Begründung: Die README fordert nur Erkennung; eine weitere Reaktion wäre eine zusätzliche Produktentscheidung.
- **Vorschlag:** Keine der späteren Funktionen Verkehr, Sensorik, neuronales Netz, Training oder Netzspeicherung wird für manuelles Fahren als erforderlich angenommen.

### Offene Punkte

- Der Entwurf ist nicht freigegeben und darf nicht als alleinige Umsetzungs- oder QA-Grundlage verwendet werden.
- Die offenen Produktentscheidungen D1 bis D14 stehen in Abschnitt 11 von `specs/product-stufe-1-entwurf.md`. D1 bis D6 sind für eine vollständige Konkretisierung und Abnahme besonders blockierend.
- Die Schnittstellenspezifikationen für Simulation, Straße, Fahrzeug und UI müssen die in Abschnitt 8 benannten Zustände, Befehle, Einheiten, Grenzfälle und Anzeigeverhalten konkretisieren.
- `specs/product.md` ist leer, obwohl die README dort Querschnittsregeln zu Determinismus, Seed und Einheiten verortet. Diese Datei wurde nicht geändert. Ob und in welcher Weise solche Querschnittsregeln bereits für Stufe 1 benötigt werden, muss der Projektinhaber klären.
- Die README führt `specs/traffic.md` in der Freigabetabelle, der Dateiinhalt war unter dem Pfad nicht abrufbar. Verkehr ist ausdrücklich nicht Teil von Stufe 1; der Befund ist dennoch als Repository-Lücke dokumentiert.
- Die README listet `reports/ui-berichte.md` und `reports/qa-berichte.md`; beide Dateien waren auf `main` nicht vorhanden. Es lagen daher keine entsprechenden Berichte als Grundlage vor.
- Die Sitzung enthält keine Implementierung und keine QA-Testausführung. Das ist auftragsgemäß; die Abnahmekriterien sind Prüfvorschläge für die spätere Spezifikationsfreigabe, keine behaupteten Testergebnisse.
- Nächster Schritt: Projektinhaber prüft den Entwurf und entscheidet die offenen Punkte; anschließend werden die betroffenen Schnittstellenspezifikationen vom Projektinhaber konkretisiert und freigegeben.

### Rückfragen und Folgeentscheidungen

1. **Blockierend – `specs/ui.md`:** Welche konkreten Tasten steuern Vorwärtsfahrt, Rückwärtsfahrt, Bremsen und Links-/Rechtslenken?
2. **Blockierend – `specs/ui.md` / `specs/car.md`:** Wie werden Tastendruck, Loslassen, gleichzeitige Eingaben und Fokusverlust behandelt?
3. **Blockierend – `specs/car.md`:** Welche Fahrphysikwerte und Grenzwerte gelten für Beschleunigung, Höchstgeschwindigkeit, Bremsen und Lenkung?
4. **Blockierend – `specs/road.md` / `specs/car.md`:** Welche geometrische Grenze definiert das Verlassen der Straße?
5. **Blockierend – `specs/simulation.md`:** Wird Straßenverlassen als Zustand oder Ereignis gemeldet, und wann wird es zurückgesetzt?
6. **Blockierend – `specs/ui.md`:** Wie wird das erkannte Straßenverlassen im Browser sichtbar?
7. **Zu klären – `specs/simulation.md` / `specs/ui.md`:** Läuft die Fahrt nach der Erkennung weiter, oder ist eine Reaktion vorgesehen?
8. **Zu klären – `specs/ui.md`:** Wie startet, pausiert und/oder startet der Nutzer eine Fahrt neu?
9. **Zu klären – `specs/road.md`:** Ist die Straße in Stufe 1 ausschließlich gerade oder sind Kurven vorgesehen?
10. **Zu klären – `specs/road.md`:** Welche Mindestdauer oder Mindeststrecke soll QA für die Endlosigkeitsprüfung verwenden?
11. **Zu klären – `specs/ui.md`:** Welche Browser, Bildschirmgrößen und Eingabegeräte werden unterstützt?
12. **Zu klären – `specs/ui.md`:** Ist eine Geschwindigkeits- oder Richtungsanzeige erforderlich?
13. **Zu klären – `specs/car.md`:** Kann das Fahrzeug im Stand lenken, und wie wirkt Lenkung bei Rückwärtsfahrt?
14. **Zu klären – `specs/ui.md`:** Welche sichere Reaktion erfolgt bei Fokusverlust, wenn eine Taste gehalten wurde?

### Änderungsbedarf an bestehenden Dateien

- **Vorschlag an den Projektinhaber:** `specs/simulation.md` um Befehle und Zustandsfelder für die manuelle Steuerung sowie die Erkennung des Straßenverlassens ergänzen.
- **Vorschlag an den Projektinhaber:** `specs/road.md` um Spurgeometrie, Fahrbahnrand und prüfbare Endlosigkeitsdefinition ergänzen.
- **Vorschlag an den Projektinhaber:** `specs/car.md` um Fahrzeuggeometrie, Fahrphysik und Lenk-/Bremsgrenzfälle ergänzen.
- **Vorschlag an den Projektinhaber:** `specs/ui.md` mit Tastaturbelegung, Eingabeverhalten, Browserdarstellung und Anzeige des Straßenverlassens ausarbeiten.
- **Vorschlag an den Projektinhaber:** Prüfen, ob `specs/product.md` Querschnittsregeln für Einheiten und Zeitangaben für Stufe 1 enthalten soll. Die Datei wurde nicht verändert.
- **Vorschlag an den Projektinhaber:** README-Pfad-/Bestandsangaben für `specs/traffic.md`, `reports/ui-berichte.md` und `reports/qa-berichte.md` prüfen. Diese Dateien wurden nicht erstellt oder verändert.

### Testergebnisse

Keine Tests ausgeführt. Der Auftrag umfasst die Ausarbeitung eines Produktentwurfs, keine Implementierung und keine eigene Testerhebung. Es wurden nur Repository-Dateien und Branchstände gelesen und verglichen. Die Abnahmekriterien in der Spezifikation sind vorgeschlagene spätere Prüfungen, keine ausgeführten Tests.

### Selbstprüfung

- Arbeitsauftrag und Definition of Session Done im Bericht dokumentiert: erfüllt.
- Verbindliche Grundlagen ausschließlich von `main` gelesen: erfüllt.
- `main` in den PM-Branch übernommen: Branchvergleich zeigte zu Sitzungsbeginn identische Stände; kein Merge erforderlich.
- Neue Spezifikation im Status Entwurf und ausdrücklich nicht freigegeben: erfüllt.
- Keine bestehende Spezifikationsdatei, README, Entscheidungsdatei oder Rollenanweisung geändert: erfüllt.
- Fremde Rollenanweisungen nur aufgrund der ausdrücklichen Erlaubnis im Arbeitsauftrag gelesen: erfüllt.
- Produktentscheidungen nicht getroffen; Vorschläge und offene Fragen getrennt: erfüllt.
- Keine Implementierung und keine eigenen Tests durchgeführt: auftragsgemäß.
- Bericht vollständig in Format A geführt; alle Abschnitte ausgefüllt: erfüllt.
- Pull Request: wird nach Erstellung der beiden Änderungen eröffnet; Merge und Freigabe bleiben dem Projektinhaber vorbehalten.
