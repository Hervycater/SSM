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


## 2026-12-30_17-52_product-manager_produktspezifikation-stufe-2

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
„Arbeitsauftrag: Produktspezifikation für Ausbaustufe 2 erstellen“. Adressat: Product Manager. Projekt: DriveSim / SSM. Branch: \`agent/product-manager\`. Neue Datei: \`specs/product-stufe-2-entwurf.md\`; fortzuschreiben: \`reports/product-manager-berichte.md\`. Grundlage ist \`specs/product-stufe-1-entwurf.md\`; diese bestehende Datei und alle anderen bestehenden Spezifikationen, README, Entscheidungsdatei, Rollenanweisungen sowie Berichte anderer Agenten bleiben unverändert. D1–D14 und weitere ausdrücklich getroffene Produktinhaberentscheidungen sind verbindlich. Neue Stage-2-Anforderungen sind aus bisherigen Gesprächen und Entscheidungen abzuleiten; nicht belegte Anforderungen bleiben offen. Abnahmekriterien, offene Entscheidungen, Konsistenzprüfung, Bericht und aktualisierter PR sind Teil der Definition of Session Done.

### Erledigt

- Den vollständigen Arbeitsauftrag aus der vom Projektinhaber angehängten Textdatei gelesen.
- README, eigene Rollenanweisung, Simulations-Agent-, UI-Agent- und QA-Agent-Rollenanweisungen auf \`main\` geprüft, soweit der Arbeitsauftrag die Konsistenzprüfung deckt.
- Die bestehende Datei \`specs/product-stufe-1-entwurf.md\` ausschließlich gelesen. Sie wurde nicht verändert.
- \`docs/decisions.md\`, \`docs/architecture.md\` und \`specs/product.md\` auf \`main\` geprüft; sie sind leer.
- Repository-Befund geprüft: \`specs/traffic.md\` steht in der README-Freigabetabelle als Entwurf, war auf \`main\` aber unter dem genannten Pfad nicht abrufbar. \`reports/simulation-berichte.md\` ist leer; \`reports/ui-berichte.md\` und \`reports/qa-berichte.md\` waren auf \`main\` nicht vorhanden.
- Den Branchvergleich durchgeführt: \`agent/product-manager\` liegt 4 Commits vor und 0 Commits hinter \`main\`; der gemeinsame Ausgangspunkt ist der aktuelle \`main\`-Stand. Es war kein zusätzlicher Merge erforderlich.
- PR #1 geprüft: offen, nicht gemergt, Basis \`main\`, Head \`agent/product-manager\`.
- Neue Datei \`specs/product-stufe-2-entwurf.md\` als ausdrücklich nicht freigegebenen Entwurf erstellt.
- Die Grundlagen der Ausbaustufe 1 und D1–D14 in die neuen Anforderungsabschnitte übernommen: Tastaturbelegung, Eingabekombinationen, Fahrphysik, Fahrzeug-/Straßengeometrie, \`offRoad\`, 2-Meter-Abbruch, Darstellung, Verhalten nach Straßenverlassen, Start/Pause/Fortsetzen/Neustart, gerade endlose Straße, Fünf-Minuten-Regressionstests, Browser-/Auflösungs-/Sprach-/Eingabeunterstützung, Geschwindigkeits-/Richtungsanzeige, Lenkverhalten und Fokusverlust.
- Die Stage-2-Muss-Anforderungen auf die in der README genannten Punkte begrenzt: weitere Fahrzeuge/Verkehr, Unfallerkennung und gleicher Seed erzeugt denselben Verkehr.
- Die Abnahmekriterien in Produkt-Sollverhalten und konkrete QA-Prüfschritte getrennt.
- Offene Stage-2-Entscheidungen zu Verkehrsteilnehmern, Dichte, Erzeugung/Entfernung, Fahrtrichtung, Bewegungsregeln, Kollisionspartnern, Kollisionsdefinition, Unfallfolgen, UI-Darstellung, Seed-Bereitstellung, Regressionstests und Fahrbahnverlassen dokumentiert.
- Die geometrische Unklarheit der 2-Meter-Grenze für gedrehte Fahrzeugrechtecke ausdrücklich offengehalten; keine Messmethode wurde eigenmächtig festgelegt.
- Die bestehenden Berichtseinträge nicht verändert; dieser Sitzungsbericht wird als neuer Eintrag angehängt.

### Besprochen und entschieden

- **Entscheidung des Projektinhabers – D1 bis D14:** Die im bisherigen Arbeitsverlauf getroffenen Entscheidungen für Ausbaustufe 1 gelten als verbindliche Grundlage und wurden in der neuen Stage-2-Spezifikation fortgeführt.
- **Keine zusätzliche Stage-2-Produktentscheidung gefunden:** In den verfügbaren bisherigen Gesprächen wurden keine weiteren ausdrücklichen Festlegungen zu Verkehrsdichte, Verkehrsverhalten, Fahrzeugtypen, Kollisionsdefinition oder Kollisionsfolgen gefunden. Diese Punkte wurden nicht durch den Product Manager entschieden.

### Annahmen und Vorschläge

- **Produktvorschlag:** Die UI soll die von der Simulation gelieferten Verkehrsteilnehmer und Kollisionsinformationen sichtbar darstellen, damit der Projektinhaber die in der README geforderte Browserprüfung durchführen kann. Konkrete Darstellung und Kennzeichnung bleiben offen.
- **Abgrenzung:** „Gleicher Seed erzeugt denselben Verkehr“ wird auf gleiche Seeds und gleiche Ausgangsbedingungen bezogen. Es wird nicht gefordert, dass unterschiedliche Seeds zwingend unterschiedliche Verkehrsszenarien erzeugen.
- **Keine Kollisionsfolge angenommen:** Aus der Erkennung eines Zusammenstoßes wird keine automatische Pause, Bremsung, Beendigung oder Neustartreaktion abgeleitet.
- **Keine zusätzlichen Verkehrseigenschaften angenommen:** Anzahl, Dichte, Richtung, Geschwindigkeit, Spurwechsel, Spawn-Abstände und Fahrzeugtypen bleiben Projektinhaberentscheidungen.

### Offene Punkte

- Die neue Stage-2-Spezifikation ist ein Entwurf und nicht freigegeben. Sie darf nicht als alleinige Implementierungsgrundlage verwendet werden.
- Die Stage-1-Datei bleibt in ihrem bisherigen, nicht konsolidierten Stand unverändert. D1–D14 sind im neuen Stage-2-Entwurf als fortgeltende Projektinhaberentscheidungen wiedergegeben; der Stage-1-Entwurf selbst enthält weiterhin frühere offene Formulierungen.
- Die 2-Meter-Grenze ist noch nicht geometrisch vollständig messbar definiert. Für gedrehte Rechtecke fehlt die genaue Abstandsmessregel (Rückfrage O2-001).
- Stage-2-Verkehr und Kollisionen sind in der README nur auf Ergebnisebene festgelegt. Für eine vollständige technische Konkretisierung fehlen die in Abschnitt 12 der neuen Spezifikation nummerierten Projektinhaberentscheidungen O2-002 bis O2-012.
- \`specs/traffic.md\` ist als Repository-Befund in README aufgeführt, konnte aber auf \`main\` nicht abgerufen werden. Die Datei wurde nicht erstellt oder verändert.
- Der Product Manager hat keine Tests ausgeführt; die QA-Schritte sind geplante, aus Anforderungen abgeleitete Prüfungen.
- Nächster Schritt: Projektinhaber beantwortet die offenen Fragen und prüft den Entwurf. Danach können die betroffenen Schnittstellenspezifikationen vom Projektinhaber ergänzt und freigegeben werden.

### Rückfragen und Folgeentscheidungen

1. **Blockierend – O2-001 – \`specs/road.md\`, \`specs/car.md\`, \`specs/simulation.md\`:** Soll die 2-Meter-Entfernung bei einem gedrehten Fahrzeug als senkrechter/kürzester Abstand zur jeweiligen äußeren Fahrbahngrenze gemessen werden, wobei das Maximum über alle außerhalb liegenden Punkte des Fahrzeugrechtecks maßgeblich ist?
2. **Blockierend – O2-002 bis O2-005 – \`specs/traffic.md\`:** Welche Verkehrsteilnehmer, Verkehrsdichte, Erzeugungs-/Entfernungs-/Abstandsregeln, Fahrtrichtungen und Bewegungsregeln sollen gelten?
3. **Blockierend – O2-006 bis O2-008 – \`specs/car.md\`, \`specs/traffic.md\`, \`specs/simulation.md\`:** Welche Fahrzeugpaarungen werden auf Kollision geprüft, was gilt geometrisch als Zusammenstoß und welche Folge hat eine erkannte Kollision?
4. **Zu klären – O2-009 bis O2-010 – \`specs/ui.md\`, \`specs/traffic.md\`:** Wie werden Verkehr/Kollisionen dargestellt und wie wird ein Seed für einen reproduzierbaren Lauf bereitgestellt?
5. **Zu klären – O2-011 bis O2-012 – \`specs/traffic.md\`, \`specs/simulation.md\`:** Wie können die Stage-1-Endlosigkeitstests im Verkehrsbetrieb isoliert werden, und wie ist das Verlassen der Fahrbahn durch Verkehrsteilnehmer zu behandeln?

### Änderungsbedarf an bestehenden Dateien

- **Vorschlag an den Projektinhaber:** \`specs/traffic.md\` anlegen beziehungsweise den README-Befund korrigieren; die konkrete Zuständigkeit und Schreibfreigabe verbleibt beim Projektinhaber.
- **Vorschlag an den Projektinhaber:** \`specs/car.md\` um die Produktentscheidung zur Kollisionsgeometrie und den zu erfassenden Fahrzeugpaarungen konkretisieren.
- **Vorschlag an den Projektinhaber:** \`specs/simulation.md\` um die fachlich festgelegten Verkehrszustände, Kollisionsinformationen und Zustandsübergänge ergänzen.
- **Vorschlag an den Projektinhaber:** \`specs/ui.md\` um die Darstellung der Verkehrsteilnehmer und Kollisionsinformationen ergänzen.
- **Vorschlag an den Projektinhaber:** Die geometrische Messregel der 2-Meter-Grenze in den zuständigen Spezifikationen eindeutig festlegen.
- Es wurden keine bestehenden Dateien verändert.

### Testergebnisse

Keine Tests ausgeführt. Der Auftrag betrifft die Produktspezifikation und die Dokumentation. Der Branchvergleich und die Leseprüfungen des Repository-Standes sind keine Produkt- oder QA-Tests. Die QA-Prüfschritte in \`specs/product-stufe-2-entwurf.md\` sind Vorschläge für die spätere unabhängige Prüfung und keine behaupteten Testergebnisse.

### Selbstprüfung

- Vollständiger Arbeitsauftrag dokumentiert: erfüllt.
- Verbindliche Grundlagen von \`main\` gelesen; eigene Entwurfsgrundlage aus dem PM-Branch gelesen: erfüllt.
- Neue Spezifikationsdatei im erlaubten Schreibbereich erstellt und als Entwurf gekennzeichnet: erfüllt.
- \`specs/product-stufe-1-entwurf.md\` und alle anderen bestehenden Spezifikationen unverändert gelassen: erfüllt.
- D1–D14 übernommen, ohne sie abzuschwächen oder zu ersetzen: erfüllt.
- Stage-2-Umfang auf Verkehr, weitere Fahrzeuge, Unfallerkennung und Seed-Reproduzierbarkeit begrenzt: erfüllt.
- Keine zusätzlichen Stage-2-Produktentscheidungen erfunden: erfüllt.
- Offene Punkte und geometrische Unklarheit ausdrücklich dokumentiert: erfüllt.
- Abnahmekriterien den Produktanforderungen zugeordnet und QA-Prüfschritte separat aufgeführt: erfüllt; einzelne Prüfungen bleiben wegen fehlender Entscheidungen ausdrücklich bedingt oder nicht ausführbar.
- README- und Rollenkompatibilität geprüft: erfüllt. Die Rollenprüfung ist eine Konsistenzprüfung, keine Umsetzungsfreigabe.
- Nur die neue Spezifikationsdatei und die eigene Berichtsdatei geändert: erfüllt.
- Keine Implementierung, keine Freigabe und kein Merge durchgeführt: erfüllt.
- PR #1 wird mit der neuen Stage-2-Datei und dem aktualisierten Bericht zur Prüfung vorgelegt; Merge und Freigabe bleiben dem Projektinhaber vorbehalten.


## 2026-12-30_18-08_product-manager_konsolidierung-stufe-1

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
„Arbeitsauftrag: Produktspezifikation für Ausbaustufe 1 überarbeiten und neu erstellen“. Der vollständige Auftrag wurde aus der vom Projektinhaber angehängten Textdatei gelesen. Adressat: Product Manager; Projekt: DriveSim / SSM; Branch: `agent/product-manager`. Neue Zieldatei: `specs/product-stufe-1-entwurf2.md`; fortzuschreiben: `reports/product-manager-berichte.md`. Die Ausgangsfassung `specs/product-stufe-1-entwurf.md` bleibt unverändert. D1–D14 sind verbindlich. Die neue Datei bleibt Entwurf und ist nicht freigegeben. Weitere bestehende Dateien bleiben unverändert. Der Auftrag verlangt die Konsolidierung, die Prüfung der geometrischen 2-Meter-Regel, überarbeitete Abnahmekriterien, aktualisierte offene Punkte, Konsistenzprüfung mit README und den benannten Rollen sowie die Aktualisierung des bestehenden PR.

### Erledigt

- Den vollständigen angehängten Arbeitsauftrag gelesen.
- README auf `main`, die Product-Manager-Rollenanweisung, die Rollen des Simulations-Agenten, UI-Agenten und QA-Agenten sowie die relevanten Spezifikationen und Dokumentationsdateien geprüft.
- Die Ausgangsdatei `specs/product-stufe-1-entwurf.md` vollständig als Grundlage gelesen. Die Datei wurde nicht verändert.
- `specs/product-stufe-1-entwurf2.md` neu erstellt und als **ENTWURF – NICHT FREIGEGEBEN** gekennzeichnet.
- D1–D14 in die fachlich passenden Abschnitte integriert: Umfang/Muss-Anforderungen, Nutzerinteraktionen, Straßen- und Fahrzeugverhalten, Fahrphysik, Straßenverlassen, 2-Meter-Abbruch, Statusdarstellung, Steuerungszustände, Browser-/UI-Anforderungen und Abnahmekriterien.
- Den Entscheidungsnachweis in Abschnitt 12 auf eine Rückverfolgbarkeitstabelle beschränkt. Die verbindlichen Anforderungen stehen in den jeweiligen Anforderungsabschnitten und werden nicht durch die Tabelle ersetzt.
- Abschnitt 9 neu gegliedert: zuerst Produktanforderungen mit beobachtbarem Sollverhalten, danach davon abgeleitete konkrete QA-Prüfschritte mit Anforderungsbezug.
- Die früheren offenen Fragen D1–D14 aus dem offenen Entscheidungsbestand entfernt. Als offene Produktentscheidung verbleibt die geometrische Präzisierung der 2-Meter-Abstandsmessung für gedrehte Fahrzeugrechtecke.
- Technische Konkretisierungen, die keine neue Produktentscheidung darstellen, gesondert benannt: Fahrzeug-/Straßenabmessungen, Fahrphysikformeln, Lenkfunktion, Zustandsübergänge, Schnittstellenfelder, Fokusbehandlung und erforderliche Mess-/Toleranzfestlegungen.
- Die 2-Meter-Geometrie nicht eigenmächtig präzisiert. Die konkrete Unklarheit und die betroffenen Spezifikationen stehen in Abschnitt 5.6 und 11.1.
- Die Berichtsdatei um diesen neuen Eintrag ergänzt. Die beiden vorherigen Berichtseinträge wurden nicht rückwirkend geändert.
- Keine Produktimplementierung und keine QA-Tests ausgeführt.

### Besprochen und entschieden

- **Entscheidung des Projektinhabers – D1 bis D14:** Alle zuvor im Gespräch getroffenen Festlegungen sind als verbindliche Vorgaben in die neue Stage-1-Entwurfsfassung übernommen. Sie wurden nicht verändert oder abgeschwächt.
- **Entscheidung des Projektinhabers – Zielpfad:** Die angehängte korrigierte Auftragsfassung verlangt ausdrücklich die neue Datei `specs/product-stufe-1-entwurf2.md`; die ursprüngliche Stage-1-Datei bleibt unverändert.
- **Keine neue Produktentscheidung:** Für die mathematische Definition der 2-Meter-Abstandsmessung bei gedrehtem Fahrzeugrechteck liegt keine zusätzliche Entscheidung vor. Der Product Manager hat keine Variante ausgewählt.

### Annahmen und Vorschläge

- **Konsolidierungsentscheidung zur Dokumentstruktur:** D1–D14 werden in den Anforderungsabschnitten geführt. Abschnitt 12 dient nur als Index zur Rückverfolgbarkeit und enthält keine konkurrierenden Anforderungen.
- **Vorschlag:** Die geometrische Rückfrage O1-001 sollte vor einer vollständigen technischen Spezifikation der Fahrbahnüberschreitung beantwortet werden, weil Simulation und QA sonst die 2-Meter-Grenze unterschiedlich interpretieren könnten.
- **Keine zusätzlichen Produktwerte:** Es wurden keine Fahrzeugabmessungen, Spurbreiten, numerischen Toleranzen oder mathematischen Fahr-/Lenkformeln erfunden.
- **Abgrenzung:** Die fünfminütigen Vorwärts- und Rückwärtsprüfungen sind die vom Projektinhaber festgelegten QA-Mindesttests; sie werden nicht als mathematischer Beweis einer unendlichen Straße bezeichnet.

### Offene Punkte

- **O1-001 – Geometrie der 2-Meter-Grenze:** Bei gedrehtem Fahrzeugrechteck ist nicht festgelegt, welche mathematische Distanz zwischen einem außerhalb liegenden Punkt und der äußeren Fahrbahngrenze maßgeblich ist. Ebenso ist die Aggregation über mehrere außerhalb liegende Punkte und gegebenenfalls beide Fahrbahngrenzen nicht abschließend definiert. Der Grenztest QA-20 bleibt bis zur Entscheidung nicht vollständig ausführbar.
- **Technische Konkretisierung:** Die zuständigen Schnittstellenspezifikationen müssen die in Abschnitt 11.2 genannten technischen Details festlegen, ohne D1–D14 fachlich zu verändern.
- Die neue Spezifikation ist weiterhin ein Entwurf und nicht freigegeben. Sie darf nicht als alleinige Grundlage für Implementierung oder QA verwendet werden.
- Der Product Manager hat keine Tests ausgeführt. QA-Prüfschritte sind vorgeschlagene Testableitungen, keine Testergebnisse.
- Der bestehende PR #1 ist offen und nicht gemergt. Sein aktuell gespeicherter Titel und Beschreibungstext beziehen sich laut zuletzt abgerufenem PR-Metadatum noch auf Ausbaustufe 2 und müssen auf den tatsächlichen Inhalt dieser PR aktualisiert werden.

### Rückfragen und Folgeentscheidungen

1. **Blockierend – O1-001 – `specs/road.md`, `specs/car.md`, `specs/simulation.md`:** Wie genau ist bei einem gedrehten Fahrzeugrechteck die größte Entfernung zwischen äußerer Fahrbahngrenze und äußerstem Fahrzeugpunkt zu messen? Soll der Abstand als kürzester senkrechter Abstand zur jeweiligen äußeren Grenzlinie bestimmt werden, oder gilt eine andere Distanzdefinition? Wie wird das Maximum über alle außerhalb liegenden Punkte und gegebenenfalls beide Fahrbahngrenzen gebildet? Der Product Manager trifft diese Entscheidung nicht.
2. **Zu klären – `specs/car.md`, `specs/road.md`:** Welche konkreten Fahrzeugabmessungen sowie Straßen- und Spurbreiten sollen in den technischen Spezifikationen gelten? D4 legt Rechteckmodell und Grenzen fest, aber keine Maße.
3. **Zu klären – `specs/car.md`:** Welche mathematische Lenkfunktion setzt die beschlossene geschwindigkeitsrelative Lenkempfindlichkeit um? Die Produktregel ist beschlossen; die Formel ist technische Konkretisierung.
4. **Zu klären – `specs/simulation.md`, `specs/ui.md`:** Welche konkreten Zustandsnamen und Schnittstellenfelder repräsentieren Bereitschaft, Lauf, reguläre Pause, Abbruchhalt, Neustart, Geschwindigkeit, Ausrichtung, Fahrtrichtung und `offRoad`? Die technische Ausgestaltung muss die beschlossenen Zustandsunterschiede erhalten.

### Änderungsbedarf an bestehenden Dateien

- **Vorschlag an den Projektinhaber:** Die geometrische Messregel O1-001 in `specs/road.md`, `specs/car.md` und/oder `specs/simulation.md` nach Entscheidung eindeutig festhalten.
- **Vorschlag an den Projektinhaber:** Fahrzeug- und Straßenabmessungen in `specs/car.md` und `specs/road.md` festlegen.
- **Vorschlag an den Projektinhaber:** Fahrphysik, Lenkfunktion und erforderliche numerische Prüfverfahren in `specs/car.md` konkretisieren.
- **Vorschlag an den Projektinhaber:** Simulationszustände, Zustandsübergänge und UI-Schnittstellenwerte in `specs/simulation.md` und `specs/ui.md` definieren.
- Es wurden keine dieser bestehenden Dateien verändert.

### Testergebnisse

Keine Produkt- oder QA-Tests ausgeführt. Die Tätigkeit umfasste Spezifikationskonsolidierung und Repository-Konsistenzprüfung. Die QA-Schritte in Abschnitt 9.2 sind abgeleitete Prüfschritte und keine ausgeführten Tests. Der 2-Meter-Grenztest ist wegen O1-001 noch nicht vollständig spezifiziert.

### Selbstprüfung

- Vollständiger Arbeitsauftrag und Definition of Session Done berücksichtigt: erfüllt.
- Neue Datei `specs/product-stufe-1-entwurf2.md` erstellt und als nicht freigegeben gekennzeichnet: erfüllt.
- Ausgangsfassung `specs/product-stufe-1-entwurf.md` unverändert: erfüllt.
- D1–D14 in passende Anforderungen integriert und im Entscheidungsindex rückverfolgbar gemacht: erfüllt.
- Erledigte Entscheidungen nicht mehr als offene Fragen geführt: erfüllt.
- Geometrische 2-Meter-Unklarheit konkret benannt und nicht eigenmächtig entschieden: erfüllt.
- Produkt-Sollverhalten und QA-Prüfschritte getrennt sowie mit Anforderungsbezug versehen: erfüllt.
- Keine zusätzlichen Produktwerte, Toleranzen oder Messverfahren eingeführt: erfüllt.
- README- und Rollen-Konsistenz geprüft: erfüllt. Der Entwurf ist ausdrücklich nicht freigegeben; die Agenten dürfen ihn nicht als alleinige Implementierungsgrundlage verwenden.
- Nur die neue Spezifikationsdatei und die eigene Berichtsdatei geändert: erfüllt.
- Keine Implementierung, Freigabe oder Merge durchgeführt: erfüllt.
- PR #1 muss noch auf den tatsächlichen Inhalt dieser PR ausgerichtet werden; der Projektinhaber bleibt für Prüfung, Übernahme und Freigabe zuständig.


## 2026-12-31_15-02_product-manager_ergaenzung-stufe-1

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: neue Datei `specs/product-stufe-1-ergaenzung-entwurf.md`; Ausgangsspezifikation `specs/product-stufe-1-entwurf2.md` (Entwurf ohne Versionsnummer, Stand Commit `f485c49`, unverändert); Fortschreibung dieser Berichtsdatei. Wortlaut:

> Hier zuerst deinen Teilauftrag. Nachdem du den erledigt hast, erstellst du einen Entwurf für den Simulations-Agenten. Versuche nicht beides gleichzeitig zu erledigen. Konzentriere dich zuerst auf den Teilauftrag und dann den Entwurf für den Simulations-Agenten.
>
> Teilauftrag: Produktspezifikation Ausbaustufe 1 ergänzen
> Adressat: Product Manager
> Projekt: DriveSim / SSM
> Branch: `agent/product-manager`
> 1. Ausgangslage und Ziel
> Die Datei `specs/product-stufe-1-entwurf2.md` enthält bereits den aktuellen Entwurf der Produktspezifikation für Ausbaustufe 1.
> Im Rahmen der anschließenden fachlichen Prüfung hat der Product Manager sechs noch nicht ausreichend definierte Punkte identifiziert. Diese wurden inzwischen mit dem Projektinhaber besprochen und verbindlich entschieden.
> Deine Aufgabe ist es, diese Entscheidungen in einer neuen Ergänzungsdatei nachvollziehbar und spezifikationsgerecht zu dokumentieren.
> Die bestehende Datei `specs/product-stufe-1-entwurf2.md` darf nicht verändert werden.
> 2. Zieldatei
> Erstelle ausschließlich folgende neue Spezifikationsdatei:
> `specs/product-stufe-1-ergaenzung-entwurf.md`
> Die Datei soll als eigenständiger Ergänzungsentwurf zur folgenden bestehenden Spezifikation dienen:
> `specs/product-stufe-1-entwurf2.md`
> Sie muss die sechs Entscheidungen eindeutig beschreiben und auf die entsprechenden Themen der Ausgangsspezifikation Bezug nehmen, soweit dies möglich ist.
> 3. Verbindliche Produktentscheidungen
> D15 – Ausrollen ohne Gas
> Für Ausbaustufe 1 wird keine motorspezifische Simulation eines Benzin-, Diesel- oder Elektroantriebs eingeführt.
> Stattdessen gilt ein vereinfachtes, antriebsunabhängiges Modell:
>
> * Gibt der Nutzer kein Gas, verliert das Fahrzeug durch einen festgelegten Fahrwiderstand allmählich an Geschwindigkeit.
> * Das Fahrzeug kommt dadurch auch ohne Betätigung der Bremse irgendwann zum Stillstand.
> * Ein konkretes Motorverhalten oder eine Unterscheidung zwischen Antriebsarten wird nicht simuliert.
>
> Die konkrete technische Umsetzung und der Zahlenwert des Fahrwiderstands sind im Rahmen der Spezifikation nachvollziehbar festzulegen, sofern sie dort bereits benötigt werden. Keine unbegründeten zusätzlichen Produktannahmen treffen.
> D16 – Richtungswechsel
> Wird während der Rückwärtsfahrt Vorwärts betätigt oder während der Vorwärtsfahrt Rückwärts, gilt:
>
> 1. Das Fahrzeug bremst zunächst mit einer Verzögerung von 9 m/s² bis zum Stillstand.
> 2. Erst nachdem das Fahrzeug zum Stillstand gekommen ist, beginnt die Beschleunigung in die gewünschte Richtung.
> 3. Die Beschleunigung beträgt dabei 5 m/s².
>
> Ein unmittelbarer Wechsel der Fahrtrichtung ohne vorheriges Abbremsen ist nicht vorgesehen.
> D17 – Neustart der Simulation
> Bei einem Neustart gelten folgende Regeln:
>
> * Das Fahrzeug wird auf seine ursprüngliche Startposition zurückgesetzt.
> * Es wird auf der ursprünglichen Startspur platziert.
> * Die Simulation wechselt anschließend in den Bereitschaftszustand.
> * Die Simulation beginnt erst nach einer erneuten Betätigung von „Start“.
>
> Ein Neustart führt somit nicht automatisch zum erneuten Start der Simulation.
> D18 – Fahrzeug vollständig oder teilweise außerhalb der Fahrbahn
> Die rote Fahrzeugmarkierung gilt sowohl bei einem teilweisen als auch bei einem vollständigen Verlassen der Fahrbahn.
>
> * Sobald sich das Fahrzeug teilweise außerhalb der Fahrbahn befindet, wird es rot markiert.
> * Die rote Markierung bleibt auch bestehen, wenn das Fahrzeug vollständig neben der Fahrbahn steht.
> * Sie verschwindet erst wieder, wenn sich das Fahrzeug vollständig auf der Fahrbahn befindet.
>
> Diese Regel gilt unabhängig davon, ob das Fahrzeug die Fahrbahn seitlich oder an einer anderen Begrenzung verlässt.
> D19 – Fokusverlust und Simulationszustand
> Das Verhalten bei Fokusverlust richtet sich nach dem aktuellen Zustand der Simulation:
> Bereitschaftszustand:
>
> * Die Simulation bleibt im Bereitschaftszustand.
> * Es erfolgt kein automatischer Start oder Zustandswechsel.
>
> Laufende Simulation:
>
> * Die Simulation wird automatisch pausiert.
> * Aktive Eingaben werden zurückgesetzt.
>
> Abgebrochene Simulation:
>
> * Der Abbruchzustand bleibt bestehen.
> * Ein Fokusverlust darf den Abbruchzustand nicht in einen gewöhnlichen, fortsetzbaren Pausenzustand umwandeln.
>
> Ein abgebrochener Simulationslauf ist somit nicht durch die normale Pausenfunktion fortsetzbar.
> D20 – Geschwindigkeitsabhängige Lenkung
> Die Lenkstärke ist abhängig von der aktuellen Geschwindigkeit und dem jeweiligen Höchsttempo des Fahrzeugs.
> Es gilt folgende Charakteristik:
>
> * Bei sehr niedrigem Tempo ist die Lenkreaktion schwach.
> * Mit zunehmender Geschwindigkeit nimmt die Lenkstärke zunächst zu.
> * Bei etwa 40 % des jeweiligen Höchsttempos erreicht die Lenkung ihre maximale Stärke.
> * Bei weiterer Geschwindigkeitszunahme nimmt die Lenkstärke wieder ab.
> * Bei Annäherung an das jeweilige Höchsttempo ist die Lenkung deutlich gedämpft.
>
> Die Regel gilt sowohl für Vorwärts- als auch für Rückwärtsfahrt.
> Die Geschwindigkeitsabhängigkeit muss sich auf das jeweilige Höchsttempo der Fahrtrichtung beziehen. Bei einem Rückwärts-Höchsttempo von 18 km/h liegt das Lenkmaximum beispielsweise bei etwa 7,2 km/h.
> Die konkrete mathematische Umsetzung darf der Product Manager als Vorschlag ausarbeiten. Sie muss die beschriebene Charakteristik erfüllen und darf keine abweichende Lenkcharakteristik festlegen.
> 4. Anforderungen an die Ergänzungsdatei
> Die neue Datei muss:
>
> * alle sechs Entscheidungen vollständig und eindeutig dokumentieren;
> * die Entscheidungen als Vorgaben des Projektinhabers kennzeichnen;
> * zwischen verbindlichen Produktentscheidungen und noch offenen technischen Umsetzungsdetails unterscheiden;
> * widerspruchsfrei zur bestehenden Spezifikation sein;
> * bei Bedarf auf betroffene Abschnitte der Ausgangsspezifikation verweisen;
> * keine zusätzlichen, nicht genehmigten Produktentscheidungen einführen.
>
> Die Ergänzung darf keine bestehende Entscheidung eigenständig umdeuten oder ersetzen.
> Sollte eine Entscheidung mit dem Inhalt der bestehenden Spezifikation kollidieren, ist der Konflikt ausdrücklich zu dokumentieren und dem Projektinhaber zur Klärung vorzulegen.
> 5. Einschränkungen
>
> * `specs/product-stufe-1-entwurf2.md` darf nicht verändert werden.
> * Die README darf nicht verändert werden.
> * Rollenanweisungen dürfen nicht verändert werden.
> * Keine Änderungen an Implementierung oder Simulationscode.
> * Keine Änderungen an anderen Spezifikationsdateien.
> * Keine eigenständige Freigabe oder Konsolidierung der Ergänzung in die Ausgangsspezifikation.
>
> Die neue Datei bleibt ein Entwurf und ist erst nach Prüfung und ausdrücklicher Freigabe durch den Projektinhaber verbindlich.
> 6. Bericht und Abschluss
> Dokumentiere die Arbeit gemäß den geltenden Projektregeln im Product-Manager-Bericht.
> Der Bericht soll mindestens enthalten:
>
> * die neu erstellte Datei;
> * die dokumentierten Entscheidungen D15 bis D20;
> * gegebenenfalls erkannte Widersprüche oder offene technische Details;
> * eine Bestätigung, dass die Ausgangsspezifikation unverändert geblieben ist;
> * eine Auflistung aller geänderten Dateien.
>
> Erstelle anschließend einen Pull Request gemäß den geltenden Projektregeln.
> 7. Definition of Session Done
> Der Auftrag ist abgeschlossen, wenn:
>
> 1. `specs/product-stufe-1-ergaenzung-entwurf.md` erstellt wurde.
> 2. Alle sechs Entscheidungen D15 bis D20 vollständig dokumentiert sind.
> 3. Die Ergänzung auf Widerspruchsfreiheit zur Ausgangsspezifikation geprüft wurde.
> 4. Keine unzulässigen Dateien verändert wurden.
> 5. Der Product-Manager-Bericht aktualisiert wurde.
> 6. Ein Pull Request zur Prüfung durch den Projektinhaber erstellt wurde.
>
> Wichtig: Der Pull Request dient ausschließlich der Prüfung. Die Ergänzung wird dadurch nicht automatisch zu einer freigegebenen Produktspezifikation.

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- README, eigene Rollenanweisung, Spezifikationen, `docs/decisions.md`, `docs/architecture.md` und Berichte auf `main` gelesen. `docs/decisions.md`, `docs/architecture.md`, die Berichtsdateien und alle vorhandenen Dateien in `specs/` sind auf `main` leer.
- `main` per Merge abgeglichen: Der Branch enthielt den aktuellen Stand bereits, es entstand kein Merge-Commit.
- Neue Datei `specs/product-stufe-1-ergaenzung-entwurf.md` im Status Entwurf erstellt. Sie dokumentiert D15 (Ausrollen ohne Gas), D16 (Richtungswechsel), D17 (Neustart), D18 (rote Markierung außerhalb der Fahrbahn), D19 (Fokusverlust je Zustand) und D20 (geschwindigkeitsabhängige Lenkung).
- D15 bis D20 gegen die Ausgangsspezifikation geprüft: fünf Konflikte (K1 bis K5) in Abschnitt 4 der neuen Datei dokumentiert, keiner davon aufgelöst.
- PR #1 aktualisiert. Er ist noch offen und geht vom selben Branch nach `main`; GitHub lässt dafür keinen zweiten Pull Request zu. Er enthält deshalb auch die Arbeit der früheren Sitzungen.
- Geänderte Dateien dieser Sitzung: `specs/product-stufe-1-ergaenzung-entwurf.md` (neu) und `reports/product-manager-berichte.md` (dieser Eintrag). Keine weiteren.
- Bestätigung: `specs/product-stufe-1-entwurf2.md` ist unverändert (letzte Änderung weiterhin Commit `f485c49`).

### Besprochen und entschieden

Die folgenden Entscheidungen hat der Projektinhaber im Arbeitsauftrag mitgeteilt. Der genaue Wortlaut steht oben und eignet sich zur Übernahme in `docs/decisions.md`.

- **Entscheidung D15:** Antriebsunabhängiges Ausrollen durch einen festgelegten Fahrwiderstand bis zum Stillstand; keine Motorsimulation.
- **Entscheidung D16:** Bei Richtungswechsel zuerst mit 9 m/s² bis zum Stillstand bremsen, danach mit 5 m/s² in die neue Richtung beschleunigen.
- **Entscheidung D17:** Neustart setzt auf ursprüngliche Startposition und Startspur zurück und führt in die Bereitschaft; Beginn erst mit „Start“.
- **Entscheidung D18:** Rote Markierung bei teilweisem und vollständigem Verlassen, bis das Fahrzeug wieder vollständig auf der Fahrbahn ist.
- **Entscheidung D19:** Fokusverlust pausiert nur die laufende Simulation; Bereitschaft und Abbruch bleiben bestehen.
- **Entscheidung D20:** Lenkstärke steigt bis etwa 40 % des Höchsttempos der jeweiligen Fahrtrichtung und nimmt danach bis zu deutlicher Dämpfung ab.
- **Entscheidung zum Vorgehen:** Der Product Manager schreibt nur auf seinem Branch; der Projektinhaber führt alles selbst zusammen.

### Annahmen und Vorschläge

- **Vorschlag Fahrwiderstand:** konstante Verzögerung von 1 m/s², nur ohne Antrieb und Bremse. Begründung: führt sicher zum Stillstand und lässt die Werte aus D3 und D16 unverändert. Der Wert ist eine Setzung ohne Vorgabe des Projektinhabers.
- **Vorschlag Lenkfunktion:** stetige Funktion mit Maximum bei 40 % und Endwert 30 % beim Höchsttempo. Begründung: erfüllt D20 ohne Sprung. Der Endwert ist eine Setzung.
- **Vorschlag „Lenkstärke“ als Drehrate:** Sie ist für den Nutzer unmittelbar sichtbar.
- **Vorschlag Startlage:** mittlere Spur, mittig, in Vorwärtsrichtung. Begründung: gleicher Abstand zu beiden Grenzen.
- **Vorschläge zu K1 bis K5:** stehen als Empfehlung in Abschnitt 4 der neuen Datei.
- **Annahme zum Pull Request:** „Erstelle einen Pull Request“ wurde als Aktualisierung des offenen PR #1 umgesetzt, weil ein zweiter technisch nicht möglich ist.
- **Vorschlag für `docs/decisions.md`:** D15 bis D20 eintragen, nachdem K1 und K2 geklärt sind.

### Offene Punkte

- Die neue Datei ist ein Entwurf und nicht freigegeben. Sie ist wegen K1 und K2 noch nicht widerspruchsfrei zur Ausgangsspezifikation; die Konflikte liegen dem Projektinhaber vor.
- O1-001 (Messregel der 2-Meter-Grenze) bleibt offen und blockierend.
- Offene technische Details: Stillstand im festen Zeitschritt, maximale Lenkstärke je Fahrtrichtung, Zustandsübergänge und ihre Reihenfolge, Fahrzeugbreite, Berührung der Fahrbahngrenze, Toleranzen.
- Risiko: Ab einer Fahrzeugbreite von 2 m kann ein paralleles Fahrzeug bei senkrechter Messung vor dem Abbruch nicht vollständig außerhalb sein. Dieser Teil von D18 wäre dann in dieser Lage nicht prüfbar.
- Nächster Schritt: Der Projektinhaber beantwortet die Rückfragen und prüft PR #1. Der ebenfalls beauftragte Entwurf für den Simulations-Agenten zu O1-001 wird nach Abschluss dieses Teilauftrags im Gespräch vorgelegt und nicht im Repository abgelegt.

### Rückfragen und Folgeentscheidungen

1. **Blockierend – O1-001 – `specs/road.md`, `specs/car.md`, `specs/simulation.md`:** Wie wird die 2-Meter-Entfernung bei gedrehtem Fahrzeug gemessen? (unverändert aus der Ausgangsspezifikation)
2. **Blockierend – O1-002 (K1) – `specs/car.md`:** Ersetzt der Verlauf aus D20 die Aussage „sinkt mit steigendem Tempo“ aus D13, Punkt 5, und QA-14 unterhalb von 40 %? Bezeichnet „Lenkstärke“ die Drehrate oder den Lenkwinkel?
3. **Blockierend – O1-003 (K2) – `specs/car.md`, `specs/simulation.md`:** Gilt bei gleichzeitig gedrücktem Vorwärts und Rückwärts die Aufhebung aus D2 oder die Bremsung aus D16?
4. **Zu klären – O1-004 (K3) – `specs/simulation.md`, `specs/ui.md`:** Gilt das automatische Pausieren aus D14 nur für die laufende Simulation?
5. **Zu klären – O1-005 (K4) – `specs/road.md`:** Führt „andere Begrenzung“ in D18 für Stufe 1 keine weitere Grenze ein?
6. **Zu klären – O1-006 – `specs/road.md`, `specs/simulation.md`:** Welche Spur, Position und Ausrichtung sind die ursprüngliche Startlage?
7. **Zu klären – O1-007 – `specs/car.md`:** Wird der Fahrwiderstand von 1 m/s² bestätigt?
8. **Zu klären – O1-008 – `specs/car.md`:** Wird die Lenkfunktion mit Endwert 30 % bestätigt?

### Änderungsbedarf an bestehenden Dateien

Nur Vorschläge; keine dieser Dateien wurde geändert.

- `specs/product-stufe-1-entwurf2.md`: Bei einer späteren Konsolidierung nach Klärung 5.4, Punkt 5, und QA-14 (K1), 4.2 und QA-06 (K2), 4.3, 4.4 und P1-018 (K3), P1-010 (K5) sowie 5.7 und QA-31 (D18) anpassen.
- `specs/car.md`, `specs/simulation.md`, `specs/road.md`, `specs/ui.md`: D15 bis D20 technisch konkretisieren. Die Dateien `car.md`, `simulation.md`, `road.md` und `ui.md` sind auf `main` leer.
- `.github/pull_request_template.md`: Die README verweist auf diese Vorlage, sie ist auf `main` nicht vorhanden.

### Testergebnisse

Keine Tests ausgeführt. Der Auftrag umfasst nur Dokumentation. Die Werte der vorgeschlagenen Lenkfunktion und die Rechenbeispiele wurden nachgerechnet; das ist kein Produkt- oder QA-Test.

### Selbstprüfung

1. Arbeitsauftrag vollständig im Bericht: erfüllt.
2. Nur im eigenen Schreibbereich geschrieben, verbindliche Dateien von `main` gelesen: erfüllt. Die Ausgangsspezifikation liegt nur auf dem eigenen Branch und wurde dort gelesen.
3. `main` zu Sitzungsbeginn gemergt: erfüllt, bereits aktuell.
4. Neue Spezifikation als Entwurf gekennzeichnet: erfüllt.
5. Bestehende Spezifikationen unverändert: erfüllt.
6. Widersprüche, Lücken und offene Fragen dokumentiert: erfüllt.
7. Entscheidungen nur vorgeschlagen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig, fortlaufend, committet und mit korrektem Status: erfüllt.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: PR #1 aktualisiert, siehe „Erledigt“.


## 2026-12-31_15-30_product-manager_konsolidierung-d15-d26

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: neue Datei `specs/product-stufe-1-ergaenzung-entwurf2.md`; Ausgangsspezifikation `specs/product-stufe-1-entwurf2.md` (Stand Commit `f485c49`) und erste Ergänzung `specs/product-stufe-1-ergaenzung-entwurf.md` (Stand Commit `4a6c45f`), beide Entwurf und unverändert; Fortschreibung dieser Berichtsdatei. Wortlaut:

> Hinweise für den Product Manager
>
> 1. Die Entscheidungen D15 bis D26 sind vom Projektinhaber bestätigt.
> 2. Die bestehende Spezifikation `specs/product-stufe-1-entwurf2.md` soll nicht eigenmächtig überschrieben werden.
> 3. Die Ergänzungen sollen in einer neuen Entwurfsdatei konsolidiert werden. Name: specs/product-stufe-1-ergaenzung-entwurf2.md
> 4. Bereits bestehende Anforderungen, Akzeptanzkriterien und Entscheidungskonflikte müssen mit den neuen Entscheidungen abgeglichen werden.
> 5. O1-001 bleibt ausdrücklich offen.
> 6. Technische Umsetzungsdetails, die nicht durch diese Entscheidungen festgelegt sind, dürfen nicht eigenmächtig zu Produktentscheidungen erklärt werden.
>
> Entscheidungen zur Produktspezifikation – Ausbaustufe 1
> Projekt: DriveSim / SSM
> Geltungsbereich: Ergänzung zu specs/product-stufe-1-entwurf2.md
> Entscheidungsstatus: Vom Projektinhaber bestätigt
> Entscheidungen: D15 bis D26
> D15 – Fahrwiderstand ohne Gas
> Wenn weder Gas noch Bremse betätigt werden, verliert das Fahrzeug kontinuierlich Geschwindigkeit.
> - Es gilt eine konstante Verzögerung von 1 m/s².
> - Die Verzögerung ist unabhängig vom Antriebssystem.
> - Das Fahrzeug kommt dadurch auch ohne Bremsbetätigung zum vollständigen Stillstand.
> - Bei aktiver Gas- oder Bremseingabe gelten die jeweils dafür definierten Regeln.
> D16 – Richtungswechsel während der Fahrt
> Wird während der Vorwärtsfahrt die Rückwärtsrichtung oder während der Rückwärtsfahrt die Vorwärtsrichtung betätigt:
> 1. Das Fahrzeug wird zunächst mit 9 m/s² bis zum Stillstand abgebremst.
> 2. Erst nach Erreichen des Stillstands beginnt die Beschleunigung in die gewünschte Richtung.
> 3. Die Beschleunigung beträgt 5 m/s².
> D17 – Neustart der Simulation
> Bei einem Neustart wird das Fahrzeug vollständig in seinen ursprünglichen Ausgangszustand zurückgesetzt:
> - Mittlere der drei Fahrspuren.
> - Mittig auf der festgelegten Startposition.
> - Vollständig innerhalb der Fahrspur.
> - Parallel zur Straße und in Vorwärtsrichtung ausgerichtet.
> - Geschwindigkeit: 0 km/h.
> - Simulationszustand: Bereit.
> Ein Neustart startet die Simulation nicht automatisch. Der Benutzer muss erneut „Start“ drücken.
> D18 – Rote Markierung beim Verlassen der Fahrbahn
> - Die rote Markierung erscheint bereits, sobald das Fahrzeug die Fahrbahn teilweise verlässt.
> - Sie bleibt bestehen, solange sich irgendein Teil des Fahrzeugs außerhalb der Fahrbahn befindet.
> - Sie verschwindet erst, wenn das Fahrzeug wieder vollständig auf der Fahrbahn ist.
> D19 – Verlust des Fensterfokus
> Das Verhalten richtet sich nach dem aktuellen Simulationszustand:
> - Bereit: Der Zustand bleibt unverändert.
> - Läuft: Die Simulation wird automatisch pausiert und die aktive Eingabe wird zurückgesetzt.
> - Abgebrochen/Beendet: Der Zustand bleibt erhalten. Es erfolgt keine Umwandlung in eine normale Pause.
> D20 – Geschwindigkeitsabhängige Lenkung
> Die Lenkstärke ist abhängig von der relativen Geschwindigkeit des Fahrzeugs.
> - Bei sehr niedriger Geschwindigkeit ist die Lenkung schwach.
> - Mit steigender Geschwindigkeit nimmt die Lenkstärke zu.
> - Bei 40 % des jeweiligen Höchsttempos erreicht sie ihr Maximum.
> - Danach nimmt sie wieder ab.
> - Bei Höchstgeschwindigkeit beträgt sie noch 30 % der maximalen Lenkstärke.
> - Das Verhalten gilt sowohl für Vorwärts- als auch für Rückwärtsfahrt, jeweils relativ zum entsprechenden Höchsttempo.
> - Die Lenkwirkung beim Rückwärtsfahren bleibt entgegengesetzt zur Vorwärtsfahrt.
> Als Messgröße dient die Drehgeschwindigkeit der Fahrzeugausrichtung (Yaw-Rate), nicht die Kurvenkrümmung. Die Straße bleibt in Ausbaustufe 1 gerade.
>
> Maximale Drehrate: 45°/s.
>
> Die mathematische Funktion lautet:
> \[
> r=\frac{|v|}{v_{\max}}
> \]
>
> Für \(0\leq r\leq 0{,}4\):
> \[
> x=\frac{r}{0{,}4}
> \]
>
> \[
> f(r)=x(2-x)
> \]
>
> Für \(0{,}4<r\leq 1\):
> \[
> y=\frac{r-0{,}4}{0{,}6}
> \]
>
> \[
> f(r)=1-0{,}7y^2(3-2y)
> \]
>
> Die tatsächliche Drehrate ergibt sich aus:
> \[
> \omega(v)=45^\circ/s\cdot f(r)
> \]
>
> Die Funktion gewährleistet einen stetigen Übergang ohne Sprünge oder Knicke.
> D21 – Gleichzeitige Vorwärts- und Rückwärtseingabe
> - Werden Vorwärts- und Rückwärtseingabe gleichzeitig betätigt, heben sie sich auf.
> - Es erfolgt weder Beschleunigung noch eine durch D16 ausgelöste Richtungswechselbremsung.
> - Das Fahrzeug rollt gegebenenfalls aufgrund seiner bestehenden Bewegung und des Fahrwiderstands aus.
> - D16 greift erst, wenn ausschließlich die Gegenrichtung zur aktuellen Bewegung betätigt wird.
> D22 – Geltungsbereich der Straßenbegrenzungen
> - In Ausbaustufe 1 existieren ausschließlich zwei seitliche Außengrenzen der Straße.
> - D18 gilt für beide Grenzen.
> - Es gibt keine zusätzliche Begrenzung am Anfang oder Ende der Straße.
> - Weitere Begrenzungen können in späteren Ausbaustufen ergänzt werden.
> D23 – Ausgangszustand nach einem Neustart
> Die Ausgangsposition ist eindeutig festgelegt:
> Eigenschaft	Festlegung
> Fahrspur	Mittlere Fahrspur
> Längsposition	Festgelegte Startposition
> Seitliche Position	Mittig auf der Fahrspur
> Ausrichtung	Parallel zur Straße, vorwärts
> Geschwindigkeit	0 km/h
> Simulationszustand	Bereit
> D24 – Fahrwiderstand ohne Gas: Zahlenwert
> Die in D15 festgelegte Verzögerung beträgt verbindlich 1 m/s². Sie gilt ohne Gas- und Bremseingabe und ist unabhängig vom Antriebssystem.
> D25 – Lenkstärke bei Höchstgeschwindigkeit
> Bei 100 % des jeweiligen Höchsttempos beträgt der Lenkfaktor 30 %.
>
> Bei einer maximalen Drehrate von 45°/s ergibt sich:
> \[
> 45^\circ/s\cdot 0{,}3=13{,}5^\circ/s
> \]
>
> D26 – Mathematische Lenkfunktion
> Die vom Product Manager vorgeschlagene mathematische Interpolation wird vollständig übernommen. Sie definiert den Anstieg bis zum Maximum bei 40 % und den anschließenden Abfall auf 30 % bei Höchstgeschwindigkeit.

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- PR #1 geprüft: offen, nicht zusammengeführt. `main` war bereits im Branch enthalten; es entstand kein Merge-Commit.
- Neue Datei `specs/product-stufe-1-ergaenzung-entwurf2.md` im Status Entwurf erstellt. Sie konsolidiert D15 bis D26 nach Themen.
- Anforderungen, Prüfschritte und Konflikte der Ausgangsspezifikation abgeglichen (Abschnitt 4 der neuen Datei). K1 bis K5 und O1-002 bis O1-008 sind durch die Entscheidungen geklärt. O1-001 bleibt ausdrücklich offen.
- D15 bis D26 untereinander geprüft: keine Widersprüche.
- PR #1 auf den neuen Inhalt aktualisiert.
- Geänderte Dateien dieser Sitzung: `specs/product-stufe-1-ergaenzung-entwurf2.md` (neu) und `reports/product-manager-berichte.md` (dieser Eintrag). Keine weiteren.
- `specs/product-stufe-1-entwurf2.md` und `specs/product-stufe-1-ergaenzung-entwurf.md` sind unverändert.

### Besprochen und entschieden

Der genaue Wortlaut steht oben und eignet sich zur Übernahme in `docs/decisions.md`.

- **Entscheidung D15 und D24:** Ausrollen ohne Gas und Bremse mit konstant 1 m/s², unabhängig vom Antriebssystem.
- **Entscheidung D16:** Richtungswechsel mit 9 m/s² bis zum Stillstand, danach 5 m/s² in die neue Richtung.
- **Entscheidung D17 und D23:** Neustart auf mittlerer Spur, mittig, vorwärts ausgerichtet, 0 km/h, Zustand „Bereit“; Beginn erst mit „Start“.
- **Entscheidung D18 und D22:** Rote Markierung ab teilweisem Verlassen bis zur vollständigen Rückkehr; nur zwei seitliche Außengrenzen.
- **Entscheidung D19:** Fokusverlust pausiert nur die laufende Simulation.
- **Entscheidung D20, D25 und D26:** Lenkstärke als Drehrate, Maximum 45°/s bei 40 %, Endwert 30 % (13,5°/s), Lenkfunktion übernommen.
- **Entscheidung D21:** Vorwärts und Rückwärts gleichzeitig heben sich auf; D16 greift nur bei ausschließlicher Gegenrichtung.
- **Entscheidung zu O1-001:** Der Punkt bleibt ausdrücklich offen.

### Annahmen und Vorschläge

- **Annahme zur Definition of Session Done:** Der Auftrag enthält keine. Engste Lesart: neue Datei, Bericht und Aktualisierung des offenen PR #1; keine Änderung bestehender Spezifikationen.
- **Annahme zu K1:** D20 ist die neuere und genauere Entscheidung und wurde nach Vorlage des Konflikts bestätigt. Deshalb gilt D13, Punkt 5, nur noch oberhalb von 40 %.
- **Vorschlag:** Für eine spätere Freigabe nur die Ausgangsspezifikation und die konsolidierte Ergänzung heranziehen. Begründung: Die erste Ergänzung enthält überholte Vorschläge und Fragen.
- **Vorschlag für `docs/decisions.md`:** D15 bis D26 eintragen.

### Offene Punkte

- Die neue Datei ist nicht freigegeben.
- O1-001 blockiert den exakten Grenztest QA-20.
- Offene technische Details stehen in Abschnitt 5 der neuen Datei, insbesondere Fahrzeugmaße, Drehpunkt, Toleranzen und Zustandsübergänge.
- Risiko: Die maximale Drehrate von 45°/s gilt für beide Richtungen. Der Kurvenradius beim Lenkmaximum beträgt rechnerisch vorwärts rund 10,2 m, rückwärts nur rund 2,5 m. Bei der Browser-Vorführung beurteilen.
- Nächster Schritt: Der Projektinhaber prüft PR #1. Nach der Zusammenführung kann er den Simulations-Agenten mit der Analyse zu O1-001 beauftragen; der Auftragsentwurf liegt im Gespräch vor und verweist künftig auf die konsolidierte Ergänzung.

### Rückfragen und Folgeentscheidungen

1. **Blockierend – O1-001 – `specs/road.md`, `specs/car.md`, `specs/simulation.md`:** Wie wird die 2-Meter-Entfernung bei gedrehtem Fahrzeug gemessen? Wortlaut in Abschnitt 11.1 der Ausgangsspezifikation.

### Änderungsbedarf an bestehenden Dateien

Nur Vorschläge; keine dieser Dateien wurde geändert.

- `specs/product-stufe-1-entwurf2.md`: bei einer späteren Übernahme die in Abschnitt 4.2 und 4.3 der neuen Datei genannten Stellen anpassen.
- `specs/car.md`, `specs/simulation.md`, `specs/road.md`, `specs/ui.md`: D15 bis D26 technisch konkretisieren.
- `docs/decisions.md`: D15 bis D26 eintragen.

### Testergebnisse

Keine Tests ausgeführt, weil der Auftrag nur Dokumentation umfasst. Lenkfaktoren, Drehraten, Rollstrecken und Kurvenradien wurden nachgerechnet; das ist kein Produkt- oder QA-Test.

### Selbstprüfung

1. Arbeitsauftrag vollständig im Bericht: erfüllt.
2. Nur im eigenen Schreibbereich geschrieben, verbindliche Dateien von `main` gelesen: erfüllt. Die eigenen Entwürfe liegen nur auf dem eigenen Branch.
3. `main` zu Sitzungsbeginn gemergt: erfüllt, bereits aktuell.
4. Neue Spezifikation als Entwurf gekennzeichnet: erfüllt.
5. Bestehende Spezifikationen unverändert: erfüllt.
6. Widersprüche, Lücken und offene Fragen dokumentiert: erfüllt.
7. Entscheidungen nur wiedergegeben oder vorgeschlagen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig, fortlaufend, committet und mit korrektem Status: erfüllt.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: PR #1 aktualisiert.


## 2026-12-31_15-39_product-manager_stufe-1-zusammenfuehren

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: neue Datei `specs/product-stufe-1.md`; Grundlagen auf dem eigenen Branch (Stand Commit `78ce6c1`, alle vorhanden, Entwürfe ohne Versionsnummer): `specs/product-stufe-1-entwurf.md`, `specs/product-stufe-1-entwurf2.md`, `specs/product-stufe-1-ergaenzung-entwurf.md`, `specs/product-stufe-1-ergaenzung-entwurf2.md`; Fortschreibung dieser Berichtsdatei. Wortlaut:

> Arbeitsauftrag: Produktstufe 1 konsolidieren
> Adressat: Product Manager
> Projekt: DriveSim / SSM
> Arbeitsbranch: `agent/product-manager`
> Zielbranch: `main`
> Zieldatei: `specs/product-stufe-1.md`
> 1. Aufgabe
> Führe sämtliche bisherigen Produktentscheidungen, Anforderungen und Ergänzungen zur Produktstufe 1 in einer neuen, vollständigen und widerspruchsfreien Produktspezifikation zusammen.
> Die neue Datei `specs/product-stufe-1.md` soll künftig als zentrale Spezifikationsgrundlage für Produktstufe 1 dienen.
> Es handelt sich ausdrücklich um einen neuen Entwurf. Bestehende Spezifikationsdateien dürfen nicht verändert oder überschrieben werden.
> 2. Verbindliche Arbeitsgrundlagen
> Arbeite auf Grundlage der folgenden Dokumente:
>
> * `README.md`
> * die für dich geltende Product-Manager-Rollenanweisung
> * `specs/product-stufe-1-entwurf.md`
> * `specs/product-stufe-1-entwurf2.md`
> * `specs/product-stufe-1-ergaenzung-entwurf.md`
> * sämtliche im Projekt bereits dokumentierten und vom Projektinhaber bestätigten Produktentscheidungen D1–D26
>
> Prüfe zunächst, welche dieser Dokumente auf deiner Arbeitsbranch vorhanden sind. Falls eine erforderliche Grundlage fehlt, halte an und dokumentiere das Problem, anstatt Inhalte zu unterstellen oder zu erfinden.
> Die Entwürfe können unterschiedliche Entwicklungsstände und Formulierungen enthalten. Maßgeblich sind die ausdrücklich vom Projektinhaber bestätigten Entscheidungen.
> 3. Verbindliche Produktentscheidungen
> Alle bestätigten Entscheidungen D1–D26 müssen in die neue Spezifikation einfließen.
> Besonders wichtig sind die folgenden Ergänzungen und Konkretisierungen:
> 3.1 Fahrverhalten und Steuerung
>
> * D15: Ohne Gas- und Bremseingabe verliert das Fahrzeug durch einen vereinfachten, antriebsunabhängigen Widerstand allmählich Geschwindigkeit.
> * D16: Wird während der Vorwärtsfahrt ausschließlich Rückwärtsfahrt oder während der Rückwärtsfahrt ausschließlich Vorwärtsfahrt angefordert, bremst das Fahrzeug zunächst mit 9 m/s² bis zum Stillstand. Erst danach beschleunigt es mit 5 m/s² in die gewünschte Richtung.
> * D20: Die Lenkstärke ist geschwindigkeitsabhängig. Sie steigt zunächst an, erreicht bei 40 % der jeweiligen Höchstgeschwindigkeit ihr Maximum und nimmt anschließend bis zur Höchstgeschwindigkeit wieder ab.
> * D21: Gleichzeitige Vorwärts- und Rückwärtseingabe heben sich auf. Es wird kein Fahrbefehl angewendet. Bereits vorhandene Bewegung kann durch das Ausrollen weiterbestehen.
> * D24: Die Ausrollverzögerung beträgt konstant 1 m/s², sofern weder Gas noch Bremse betätigt werden.
> * D25: Bei 100 % der jeweiligen Höchstgeschwindigkeit beträgt der Lenkfaktor 30 %. Bei einer maximalen Drehrate von 45°/s ergibt sich damit eine tatsächliche Drehrate von 13,5°/s.
> * D26: Die mathematische Lenkfunktion ist vollständig zu übernehmen:
> Für (r=|v|/v_{\max}):
> Für (0 \leq r \leq 0{,}4):
> [
> x=\frac{r}{0{,}4}
> ]
> [
> f(r)=x(2-x)
> ]
> Für (0{,}4 < r \leq 1):
> [
> y=\frac{r-0{,}4}{0{,}6}
> ]
> [
> f(r)=1-0{,}7y^2(3-2y)
> ]
> Die tatsächliche Drehrate lautet:
> [
> \omega(v)=45^\circ/s \cdot f(r)
> ]
> Die Funktion erreicht bei 40 % der Höchstgeschwindigkeit 100 % der maximalen Drehrate und fällt bis zur Höchstgeschwindigkeit gleichmäßig auf 30 % ab.
>
> 3.2 Neustart und Simulationszustände
>
> * D17: Ein Neustart setzt das Fahrzeug auf seine ursprüngliche Startposition und Startspur zurück. Anschließend befindet sich die Simulation im Zustand „Ready“. Ein erneuter Start erfolgt erst durch eine ausdrückliche Eingabe des Benutzers.
> * D19: Bei Fokusverlust bleibt die Simulation im Zustand „Ready“ unverändert. Im Zustand „Running“ wird automatisch pausiert und eine aktive Eingabe gelöscht. Ein bereits abgebrochener beziehungsweise terminaler Zustand wird nicht in eine normale Pause umgewandelt.
> * D23: Der konkrete Ausgangszustand nach einem Neustart ist:
>    * mittlere von drei Fahrspuren,
>    * Fahrzeug mittig und vollständig innerhalb der Fahrspur,
>    * Ausrichtung parallel zur Fahrbahn,
>    * Fahrtrichtung vorwärts,
>    * Geschwindigkeit 0 km/h,
>    * Simulationszustand „Ready“,
>    * kein automatischer Start.
>
> 3.3 Fahrbahn und Markierungen
>
> * D18: Die rote Markierung erscheint, sobald das Fahrzeug teilweise oder vollständig außerhalb der Fahrbahn liegt. Sie bleibt bestehen, bis das Fahrzeug wieder vollständig auf der Fahrbahn ist.
> * D22: In Produktstufe 1 gibt es ausschließlich die beiden seitlichen äußeren Fahrbahngrenzen. Die Fahrbahn ist in Längsrichtung unendlich; Anfangs- und Endgrenzen existieren daher nicht. Weitere Grenztypen sind möglichen späteren Ausbaustufen vorbehalten.
>
> 3.4 Weitere Entscheidungen
> Die Entscheidungen D1–D14 sowie sämtliche übrigen bestätigten Entscheidungen D15–D26 sind ebenfalls vollständig zu übernehmen. Die obige Aufzählung ersetzt nicht die Prüfung der vollständigen Entscheidungsgrundlage.
> Insbesondere sind bestehende Regeln zu Eingabeprioritäten, Höchstgeschwindigkeiten, Beschleunigung, Bremsen, Fahrbahnaufbau und Simulationsablauf zu erhalten.
> 4. Einziger offener Punkt: O1-001
> Die geometrische 2-Meter-Messung bleibt ausdrücklich offen.
> Der Product Manager darf hierfür keine eigene Messmethode festlegen und keine Entscheidung vorwegnehmen.
> In der neuen Spezifikation muss O1-001 als einziger offener Produktpunkt eindeutig gekennzeichnet sein. Die offene Frage soll so beschrieben werden, dass erkennbar ist:
>
> * welche Produktanforderung betroffen ist,
> * weshalb eine eindeutige geometrische Messdefinition noch benötigt wird,
> * welche Anforderungen und Verhaltensregeln davon abhängen,
> * dass die konkrete Messmethode noch durch den Projektinhaber entschieden werden muss.
>
> Alle Anforderungen, die unabhängig von der konkreten Messmethode festgelegt werden können, sollen bereits vollständig spezifiziert sein.
> 5. Konflikte und redaktionelle Konsolidierung
> Prüfe insbesondere die bereits bekannten Konflikte und stelle sicher, dass sie in der neuen Spezifikation aufgelöst sind:
>
> 1. Lenkverhalten: Ältere Formulierungen, nach denen die Lenkempfindlichkeit mit steigender Geschwindigkeit durchgehend abnimmt, müssen mit D20 und D26 in Einklang gebracht werden. Unterhalb von 40 % steigt die Lenkstärke, oberhalb davon fällt sie.
> 2. Gegenläufige Fahrbefehle: Die gleichzeitige Eingabe von Vorwärts- und Rückwärtsfahrt ist von einem tatsächlichen Richtungswechsel durch alleinige Eingabe der Gegenrichtung zu unterscheiden.
> 3. Fokusverlust: Die Regelung aus D19 muss die Zustände Ready, Running und Aborted eindeutig unterscheiden.
> 4. Fahrbahngrenzen: D18 und D22 müssen gemeinsam und ohne Widerspruch beschrieben werden.
> 5. Neustart: Die Formulierungen zum erneuten Start dürfen nicht den Eindruck erwecken, dass die Simulation nach einem Neustart automatisch weiterläuft.
>
> Weitere Widersprüche sind ebenfalls zu identifizieren und anhand der bestätigten Entscheidungen aufzulösen.
> Der Product Manager darf redaktionelle Klarstellungen vornehmen, aber keine neuen Produktentscheidungen treffen. Ist eine inhaltliche Entscheidung tatsächlich erforderlich und nicht durch eine bereits bestätigte Entscheidung gedeckt, muss sie als offene Frage ausgewiesen werden. Sie darf jedoch nicht als zusätzlicher offener Produktpunkt neben O1-001 bestehen bleiben, ohne dies ausdrücklich zu begründen.
> 6. Anforderungen an die neue Spezifikation
> Die Datei `specs/product-stufe-1.md` muss:
>
> * alle Anforderungen aus den bisherigen Produktentwürfen vollständig enthalten;
> * alle bestätigten Entscheidungen D1–D26 berücksichtigen;
> * alle relevanten QA- und Akzeptanzkriterien, insbesondere QA-17 bis QA-21, erhalten und widerspruchsfrei integrieren;
> * Anforderungen, Regeln, Zustände und Akzeptanzkriterien nachvollziehbar strukturieren;
> * eindeutige und testbare Formulierungen verwenden;
> * die noch offene geometrische 2-Meter-Messung klar abgrenzen;
> * keine unbeabsichtigten Funktionsverluste gegenüber den bisherigen Entwürfen enthalten.
>
> Die neue Datei darf keine bloße Zusammenfassung sein. Sie muss als eigenständig lesbare, vollständige Produktspezifikation funktionieren.
> 7. Änderungsumfang und Berechtigungen
> Erstelle ausschließlich die neue Datei:
> `specs/product-stufe-1.md`
> Bestehende Spezifikationen, README, Rollenbeschreibungen und sonstige Projektdokumente dürfen nicht verändert werden.
> Erstelle beziehungsweise aktualisiere zusätzlich deinen regulären Arbeitsbericht unter:
> `reports/product-manager-berichte.md`
> Der Entwurf muss eindeutig als ENTWURF – NICHT FREIGEGEBEN gekennzeichnet sein.
> 8. Ergebnis und Pull Request
> Nach erfolgreicher Konsolidierung:
>
> 1. Prüfe die neue Spezifikation auf Vollständigkeit und innere Widerspruchsfreiheit.
> 2. Prüfe, dass O1-001 der einzige offene Produktpunkt ist.
> 3. Prüfe, dass keine nicht bestätigte Produktentscheidung als verbindliche Regel aufgenommen wurde.
> 4. Dokumentiere die vorgenommenen Konsolidierungen und gegebenenfalls verbliebene Unsicherheiten im Arbeitsbericht.
> 5. Erstelle einen Pull Request von `agent/product-manager` nach `main`.
>
> Der Pull Request dient ausschließlich der Vorlage zur Prüfung. Er darf nicht selbstständig gemergt werden.
> Die Freigabe und das Mergen bleiben ausschließlich dem Projektinhaber vorbehalten.
> 9. Definition of Session Done
> Der Auftrag gilt als abgeschlossen, wenn:
>
> * [ ] `specs/product-stufe-1.md` neu erstellt wurde.
> * [ ] Alle bisherigen Anforderungen und Akzeptanzkriterien erhalten sind.
> * [ ] D1–D26 vollständig und korrekt integriert sind.
> * [ ] Die bekannten Konflikte aufgelöst sind.
> * [ ] O1-001 der einzige offene Produktpunkt ist.
> * [ ] Keine neue Produktentscheidung eigenmächtig getroffen wurde.
> * [ ] Die Datei eindeutig als nicht freigegebener Entwurf gekennzeichnet ist.
> * [ ] Der Arbeitsbericht aktualisiert wurde.
> * [ ] Ein Pull Request nach `main` zur Prüfung erstellt wurde.
>
> Wichtig: Mit der Erstellung oder dem Mergen dieses Entwurfs wird noch keine Implementierungsfreigabe erteilt. Die Spezifikation muss zunächst vom Projektinhaber geprüft und ausdrücklich freigegeben werden.

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- Grundlagen geprüft: README und eigene Rollenanweisung auf `main`, alle vier Entwurfsdateien auf dem eigenen Branch vorhanden. `main` war bereits enthalten; es entstand kein Merge-Commit.
- Neue Datei `specs/product-stufe-1.md` als „ENTWURF – NICHT FREIGEGEBEN“ erstellt. Sie ist eigenständig lesbar und enthält D1 bis D26.
- Anforderungen: P1-001 bis P1-020 mit bisherigen Nummern übernommen und abgeglichen. P1-021 bis P1-026 neu nummeriert; sie geben nur bestätigte Entscheidungen wieder (Ausrollen, Richtungswechsel, gegenläufige Eingaben, Anzeige der Tasten, Trennung von Simulation und Oberfläche, Unabhängigkeit von Bildrate und Fenstergröße).
- Prüfschritte: QA-01 bis QA-32 erhalten, QA-33 bis QA-38 ergänzt. Jede Anforderung hat mindestens einen Prüfschritt. QA-17 bis QA-21 sind enthalten und geben ihre Abhängigkeit von O1-001 an. AC1 bis AC11 des ersten Entwurfs sind zugeordnet.
- Die fünf im Auftrag genannten Konflikte sind aufgelöst: Lenkverhalten (5.5), gegenläufige Fahrbefehle (4.2, 5.4), Fokusverlust (6.4), Fahrbahngrenzen (5.1, 5.8) und Neustart (6.2, 6.3).
- Weitere Widersprüche aufgelöst (Anhang A): Bewegung nach dem Loslassen (D3 gegen D15 und D24), „keine Reaktion auf das Verlassen“ im ersten Entwurf (gegen D4 und D7) und die als offen bezeichnete Lenkformel (gegen D26).
- Aus dem ersten Entwurf wiederhergestellt, weil sie in der zweiten Fassung fehlte: „Die Steuerung darf keine physikalisch unmöglichen Zustände erzeugen“ (D2).
- PR #1 geprüft (offen, nicht zusammengeführt) und auf den neuen Inhalt aktualisiert. Ein zweiter Pull Request vom selben Branch ist nicht möglich.
- Geänderte Dateien dieser Sitzung: `specs/product-stufe-1.md` (neu) und `reports/product-manager-berichte.md` (dieser Eintrag). Alle bestehenden Spezifikationen sind unverändert.

### Besprochen und entschieden

- **Entscheidung:** D1 bis D26 sind die verbindliche Grundlage der neuen Spezifikation; Wortlaut der Ergänzungen im Arbeitsauftrag oben und im Eintrag `2026-12-31_15-30_product-manager_konsolidierung-d15-d26`.
- **Entscheidung:** `specs/product-stufe-1.md` soll künftig die zentrale Spezifikationsgrundlage für Stufe 1 sein.
- **Entscheidung:** O1-001 bleibt offen und ist der einzige offene Produktpunkt.

### Annahmen und Vorschläge

- **Annahme zu den Grundlagen:** Der Auftrag nennt `specs/product-stufe-1-ergaenzung-entwurf2.md` nicht. Die Datei wurde trotzdem genutzt, weil sie D15 bis D26 dokumentiert und der Auftrag alle Entscheidungen verlangt.
- **Annahme zur Lenkfunktion:** Der Auftrag beschreibt den Abfall oberhalb von 40 % als „gleichmäßig“. Die Formel aus D26 fällt durchgehend, aber nicht linear. Maßgeblich ist die Formel; das steht ausdrücklich in 5.5.
- **Annahme zum Neustart:** D8 beschränkt ihn auf keinen Zustand. Deshalb ist er in der Übergangstabelle aus jedem Zustand möglich und als Folgerung gekennzeichnet.
- **Redaktionell:** Die Zustände heißen „Bereit“, „Läuft“, „Pausiert“ und „Abgebrochen“, mit Ready, Running, Paused und Aborted in Klammern. „Paused“ ist ergänzt; interne Namen legt `specs/simulation.md` fest.
- **Nicht als Regel übernommen:** unbestätigte Vorschläge des ersten Entwurfs (Bedienung ohne Quellcodeänderung und Entwicklerwerkzeuge, Abnahmeregel). Sie sind als unverbindlich ausgewiesen.
- **Vorschlag für `docs/decisions.md`:** D1 bis D26 eintragen.

### Offene Punkte

- Die neue Spezifikation ist nicht freigegeben und darf nicht umgesetzt werden.
- O1-001 blockiert den genauen Abbruchzeitpunkt und QA-20.
- Technische Details in Abschnitt 9 der neuen Datei sind noch festzulegen, insbesondere Fahrzeug- und Fahrbahnmaße, Drehpunkt, Toleranzen und Zustandsübergänge.
- Unsicherheit: Ob ein Fahrzeug vor dem Abbruch vollständig außerhalb der Fahrbahn stehen kann, hängt von der Fahrzeugbreite und O1-001 ab. Davon hängt die vollständige Prüfung von D18 ab.
- Risiko: 45°/s gelten auch rückwärts. Der rechnerische Kurvenradius beim Lenkmaximum beträgt dort nur rund 2,5 m, vorwärts rund 10,2 m. Bei der Browser-Vorführung beurteilen.
- Nächster Schritt: Der Projektinhaber prüft PR #1 und führt ihn gegebenenfalls zusammen. Danach kann er den Simulations-Agenten mit der Analyse zu O1-001 beauftragen. Der Auftragsentwurf liegt im Gespräch vor; seine Verweise sind auf `specs/product-stufe-1.md` umzustellen.

### Rückfragen und Folgeentscheidungen

1. **Blockierend – O1-001 – `specs/road.md`, `specs/car.md`, `specs/simulation.md`:** Wie wird die 2-Meter-Entfernung bei gedrehtem Fahrzeug gemessen? Vollständige Beschreibung in Abschnitt 10 von `specs/product-stufe-1.md`.

### Änderungsbedarf an bestehenden Dateien

Nur Vorschläge; keine dieser Dateien wurde geändert.

- `README.md`: `specs/product-stufe-1.md` in die Freigabetabelle mit Versionsnummer aufnehmen. Ohne Eintrag müssen Agenten laut Freigaberegel 3 nachfragen und dürfen nicht umsetzen.
- `docs/decisions.md`: D1 bis D26 eintragen.
- `specs/car.md`, `specs/simulation.md`, `specs/road.md`, `specs/ui.md`: technische Punkte aus Abschnitt 9 der neuen Datei festlegen.

### Testergebnisse

Keine Produkt- oder QA-Tests ausgeführt, weil der Auftrag nur Dokumentation umfasst. Dokumentprüfung per Skript: P1-001 bis P1-026 lückenlos, jede Anforderung mit Prüfschritt, D1 bis D26 im Nachweis enthalten.

### Selbstprüfung

1. Arbeitsauftrag vollständig im Bericht: erfüllt.
2. Nur im eigenen Schreibbereich geschrieben, verbindliche Dateien von `main` gelesen: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt, bereits aktuell.
4. Neue Spezifikation als Entwurf gekennzeichnet: erfüllt.
5. Bestehende Spezifikationen unverändert: erfüllt.
6. Widersprüche, Lücken und offene Fragen dokumentiert: erfüllt.
7. Keine neue Produktentscheidung getroffen; Folgerungen gekennzeichnet: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig, fortlaufend, committet und mit korrektem Status: erfüllt.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: PR #1 aktualisiert.


## 2027-01-01_21-06_product-manager_entwuerfe-archivieren

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: Freigabeangaben in `README.md` und `specs/product-stufe-1.md` (`main`, Commit `91d0170`); die vier früheren Entwürfe zu Ausbaustufe 1 auf dem eigenen Branch; Fortschreibung dieser Berichtsdatei. Wortlaut:

> Jetzt müsste 1. vollkommen erledigt sein. Prüfe das.
>
> Nach der Prüfung schlage ich folgendes vor: ich würde die Entwürfe archivieren statt endgültig löschen. Dafür bietet sich beispielsweise dieser Pfad an:
>
> specs/history/product-stufe-1/
>
> Dort könnten die ursprünglichen Entwürfe gesammelt werden. Die freigegebene Fassung specs/product-stufe-1.md bleibt dagegen an ihrem aktuellen Ort.
>
> Wenn du keine Einwände hast, erstelle so einen Ordner und verschiebe die Entwürfe dorthin. Danach können wir an Punkt 2 (Plane deine Entscheidung zu O1-001 ein. Sie kommt in die Spezifikation, und du gibst die neue Version frei.) arbeiten.

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- Freigabeangaben auf `main` (Commit `91d0170`) geprüft. Erledigt sind Version, Datum und Status in der README-Tabelle, die Rücksetzung von `product.md` auf Entwurf, die Streichung des Absatzes „Verbindlichkeit“ und die Korrektur in Abschnitt 8.1. Nicht erledigt sind zwei Punkte, siehe „Änderungsbedarf“.
- `main` in den Branch gemergt. Der Konflikt in `specs/product-stufe-1.md` wurde durch unveränderte Übernahme der Fassung von `main` gelöst.
- Vier Entwürfe ohne inhaltliche Änderung nach `specs/history/product-stufe-1/` verschoben: `product-stufe-1-entwurf.md`, `product-stufe-1-entwurf2.md`, `product-stufe-1-ergaenzung-entwurf.md`, `product-stufe-1-ergaenzung-entwurf2.md`.
- PR #5 von `agent/product-manager` nach `main` eröffnet. PR #1 war geschlossen und nicht zusammengeführt.

### Besprochen und entschieden

- **Entscheidung:** Die früheren Entwürfe werden unter `specs/history/product-stufe-1/` archiviert statt gelöscht. `specs/product-stufe-1.md` bleibt an ihrem Ort.
- **Entscheidung:** Danach folgt die Arbeit an O1-001; die Entscheidung kommt in die Spezifikation, deren neue Version der Projektinhaber freigibt.

### Annahmen und Vorschläge

- **Annahme zur Zulässigkeit:** Die Verschiebung ist mit der README vereinbar. Die Dateien lagen nie auf `main`, gelten dort als neu hinzugefügt, bleiben inhaltlich unverändert und wurden ausdrücklich beauftragt.
- **Annahme zum Pull Request:** Der Auftrag nennt keinen. Er wurde eröffnet, weil das Archiv nur so nach `main` gelangt.

### Offene Punkte

- Die Freigabe ist bis zur Korrektur der zwei Punkte unter „Änderungsbedarf“ nicht eindeutig.
- O1-001 ist offen. Nächster Schritt: Der Projektinhaber korrigiert die zwei Punkte und erteilt dem Simulations-Agenten den Analyseauftrag.

### Rückfragen und Folgeentscheidungen

1. **Blockierend – O1-001 – `specs/product-stufe-1.md`, Abschnitt 10:** Messregel der 2-Meter-Abbruchgrenze. Entscheidung durch den Projektinhaber nach der Analyse des Simulations-Agenten.

### Änderungsbedarf an bestehenden Dateien

Nur Vorschläge; keine dieser Dateien wurde geändert.

- `specs/product-stufe-1.md`, Zeile 3: „ENTWURF – NICHT FREIGEGEBEN“ durch „FREIGEGEBEN – Version 1 – 01.01.2027“ ersetzen. Die Angabe widerspricht Abschnitt 12 und der README.
- `README.md`, Freigabetabelle: In zwei Zeilen steht `spec/` statt `specs/` (`product.md` und `product-stufe-1.md`).
- Nicht dringend: `specs/product-stufe-1.md`, Anhang A, nennt die alten Pfade der Entwürfe. Die README beschreibt den Ordner `specs/history/` noch nicht und nennt in der Zeile „Stand“ alle Spezifikationen als Entwurf.

### Testergebnisse

Keine Tests ausgeführt; reine Dokumentationsaufgabe. Git weist alle vier Verschiebungen als inhaltsgleich (100 %) aus.

### Selbstprüfung

1. Arbeitsauftrag vollständig im Bericht: erfüllt.
2. Nur im eigenen Schreibbereich geschrieben: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt.
4. Neue Spezifikationen: keine; die archivierten Dateien bleiben als Entwurf gekennzeichnet.
5. Bestehende Spezifikationen inhaltlich unverändert: erfüllt.
6. Widersprüche und offene Fragen dokumentiert: erfüllt.
7. Keine Entscheidung getroffen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig, committet und mit korrektem Status: erfüllt.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: PR #5 eröffnet.


## 2027-01-01_21-46_product-manager_o1-001-einarbeiten

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: `specs/product-stufe-1.md` (Version 1, `main`, Commit `bcec6ca`, unverändert); Analyse des Simulations-Agenten auf `agent/simulation` (Commit `374f51d`, PR #6, noch nicht zusammengeführt). Wortlaut:

> Der simulations-agent hat seine Arbeit erledigt. Ließ seine Analyse. Ich teile dir meine Entscheidungen mit.
>
> Zusammenfassung der Entscheidungen zu O1-001
> 1. Messregel: Größter senkrechter Abstand einer der vier Fahrzeugecken zur jeweiligen äußeren Fahrbahngrenze
> 2. Prüfung: Erkennung des ersten Grenzübertritts innerhalb eines Simulationsschritts
> 3. Referenzpunkt: Geometrischer Fahrzeugmittelpunkt
> 4. Grenzberührung: Abbruch bereits bei exakt 2,00 m
>
> Die resultierende Abbruchbedingung lautet: \[ d_{\max}(t)\geq 2{,}00\,\text{m} \]
>
> Dabei bezeichnet \(d_{\max}(t)\) den größten Abstand einer Fahrzeugecke außerhalb der Fahrbahn, gemessen senkrecht zur jeweiligen äußeren Fahrbahngrenze.
>
> Der Abbruch erfolgt am ersten Zeitpunkt innerhalb des Simulationsschritts, an dem diese Bedingung erfüllt ist. Die Fahrzeugposition wird nicht nachträglich korrigiert.

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- Analyse zu O1-001 auf `agent/simulation` gelesen und die Zahlenwerte zum Zeitschritt nachgerechnet; sie stimmen.
- Die vier Festlegungen mit D1 bis D26 abgeglichen: keine Widersprüche.
- Vollständigen Textvorschlag für Version 1.1 von `specs/product-stufe-1.md` erstellt. Er liegt dem Projektinhaber in der Projektbibliothek als `specs/product-stufe-1-version-1.1.md` vor, nicht im Repository.
- Zuvor am selben Tag: Auftragstext für den Simulations-Agenten nach dem Feedback des Projektinhabers überarbeitet (Projektbibliothek, `auftraege/simulations-agent-o1-001.md`).
- Im Repository wurde nur diese Berichtsdatei geändert.
- Der Projektinhaber hat am selben Tag die Zeile „Stand“ der `README.md` direkt auf diesem Branch geändert (Commit `4c1261b`). Die Änderung wurde unverändert übernommen und fehlt noch auf `main`.

### Besprochen und entschieden

Die Nummern D27 bis D30 sind ein Vorschlag des Product Managers; der Inhalt stammt vom Projektinhaber.

- **Entscheidung D27:** Gemessen wird der größte senkrechte Abstand einer der vier Fahrzeugecken zur jeweiligen Außengrenze.
- **Entscheidung D28:** Der erste Grenzübertritt wird innerhalb eines Simulationsschritts erkannt; keine nachträgliche Korrektur der Position.
- **Entscheidung D29:** Referenzpunkt ist der geometrische Fahrzeugmittelpunkt.
- **Entscheidung D30:** Abbruch bereits bei exakt 2,00 m.

### Annahmen und Vorschläge

- **Annahme zur Halteposition (D28):** Das Fahrzeug bleibt in der Lage stehen, die es zum Zeitpunkt des Übertritts erreicht hat. Die Bewegung wird nur bis dorthin berechnet. Die Lage am Ende des Schritts würde der Vorgabe „Abbruch am ersten Zeitpunkt“ widersprechen.
- **Annahme zum Referenzpunkt (D29):** Er gilt für Position und Drehung, weil die Rückfrage des Simulations-Agenten beides betraf.
- **Vorschlag zur Version:** 1.1, weil die Entscheidung eine bestehende Lücke schließt.

Kern des Textvorschlags (Abschnitt 5.7):

> **Messregel [D27]**
>
> 1. Für jede der vier Fahrzeugecken, die außerhalb einer Außengrenze liegt, wird der senkrechte Abstand zu dieser Außengrenze gemessen. Die Außengrenze gilt dabei als in Längsrichtung unendlich fortgesetzte Gerade.
> 2. Die Abbruchentfernung `d_max` ist der größte dieser Abstände über alle vier Ecken und beide Außengrenzen. Abstände zu beiden Seiten werden weder addiert noch verrechnet.
> 3. Liegt keine Ecke außerhalb, ist `d_max = 0`.
>
> Die vier Ecken genügen: Bei einer geraden Außengrenze liegt der äußerste Punkt eines Rechtecks immer auf mindestens einer Ecke. Die Messung entspricht dem größten seitlichen Überstand des Fahrzeugs. **[FOLGERUNG]**
>
> **Abbruchbedingung [D28, D30]**
>
> ```text
> d_max(t) ≥ 2,00 m
> ```
>
> 1. Die Simulation bricht am ersten Zeitpunkt ab, an dem die Bedingung erfüllt ist. Exakt 2,00 m genügen.
> 2. Dieser Zeitpunkt wird auch innerhalb eines Simulationsschritts erkannt. Eine Prüfung nur am Ende des Schritts genügt nicht.
> 3. Die Bewegung wird nur bis zu diesem Zeitpunkt berechnet. Das Fahrzeug bleibt in der dort tatsächlich erreichten Lage stehen; der Rest des Schritts wird nicht ausgeführt.
> 4. Die Fahrzeugposition wird nicht nachträglich korrigiert. Insbesondere wird keine weiter außen liegende Lage berechnet und danach auf die Abbruchgrenze zurückgesetzt.
> 5. Die Simulation wechselt in den Zustand „Abgebrochen“ (Abschnitt 6).
>
> **[TECHNISCH OFFEN]** Bewegungsbahn innerhalb eines Simulationsschritts, Verfahren zur Bestimmung des ersten Zeitpunkts und numerische Toleranz. Das Verfahren muss bei gleichen Eingaben dasselbe Ergebnis liefern.

### Offene Punkte

- Version 1.1 ist nicht freigegeben. Bis zur Freigabe gilt Version 1 mit offenem O1-001.
- PR #6 ist noch nicht zusammengeführt.
- Technisch offen bleiben: Bewegungsbahn innerhalb eines Schritts, Suchverfahren und Toleranz für 2,00 m, Fahrzeug- und Fahrbahnmaße, Berührung der Fahrbahngrenze bei `offRoad`. D30 regelt Letzteres nicht.
- Der Sonderfall einer Fahrzeugbreite von genau 2 m hat keine sichtbare Auswirkung mehr: Der Abbruch erfolgt in jedem Fall und die Markierung ist bei teilweisem wie vollständigem Verlassen rot.
- Nächster Schritt: Übernahme und Freigabe von Version 1.1 durch den Projektinhaber, danach Auftrag für die technischen Spezifikationen.

### Rückfragen und Folgeentscheidungen

1. **Zu bestätigen – `specs/product-stufe-1.md`, 5.7:** Ist die Halteposition zum Zeitpunkt des Übertritts gemeint? Mit der Freigabe von Version 1.1 gilt das als bestätigt.

### Änderungsbedarf an bestehenden Dateien

Nur Vorschläge; keine dieser Dateien wurde geändert.

- `specs/product-stufe-1.md`: durch Version 1.1 ersetzen. Betroffen sind Kopf, 1, 3.1 (P1-009, P1-010), 5.5, 5.6, 5.7, 8.2 (QA-17 bis QA-21, QA-31, neu QA-39 und QA-40), 9, 10, 11, 12 und Anhang A.
- `README.md`, Freigabetabelle: Version 1.1 mit Status und Freigabedatum eintragen.
- `docs/decisions.md`: D1 bis D30 eintragen.
- `reports/simulation-berichte.md` (Simulations-Agent): Der Eintrag zu O1-001 weicht von Format A ab. Die Uhrzeit in der Kennung fehlt („22-xx“), der Auftrag steht nicht im Wortlaut, und die Abschnitte „Offene Punkte“ und „Abbruchgrund“ fehlen.

### Testergebnisse

Keine Tests ausgeführt; reine Dokumentationsaufgabe. Dokumentprüfung des Textvorschlags: D1 bis D30 im Nachweis, QA-01 bis QA-40 lückenlos.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt; die Tabelle ist als Liste wiedergegeben.
2. Nur im eigenen Schreibbereich geschrieben: erfüllt. Der Bericht des Simulations-Agenten wurde auf ausdrücklichen Wunsch vor der Zusammenführung auf dessen Branch gelesen.
3. `main` zu Sitzungsbeginn gemergt: erfüllt.
4. Neue Spezifikationen im Repository: keine.
5. Bestehende Spezifikationen unverändert: erfüllt.
6. Widersprüche und offene Fragen dokumentiert: erfüllt.
7. Keine Entscheidung getroffen; Annahmen gekennzeichnet: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt. Er wurde in dieser Sitzung erst am Ende angelegt, nicht fortlaufend.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: nicht verlangt. Der Bericht gelangt mit dem nächsten Pull Request nach `main`.

## 2027-01-01_22-04_product-manager_feedback-version-1-1

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: Textvorschlag für Version 1.1 von `specs/product-stufe-1.md` (Projektbibliothek); `main`, Commit `ec994e4`. Wortlaut des Projektinhabers:

> Mein Feedback zu product-stufe-1-version1.1.md
>
> Drei Punkte:
> Punkt 1 – Exakte Grenzberührung bei offRoad
>
> In Abschnitt 5.6 steht:
> offRoad = false, wenn das gesamte Fahrzeugrechteck innerhalb der beiden Außengrenzen liegt.
>
> Gleichzeitig wird die technische Behandlung der exakten Berührung einer Außengrenze ausdrücklich als offen bezeichnet.
>
> Das ist grundsätzlich richtig erkannt. Allerdings könnte die Formulierung „innerhalb“ bereits als Festlegung verstanden werden, dass eine Berührung noch als innerhalb gilt.
>
> Ich würde den Product-Manager bitten, diese Formulierung ausdrücklich neutral zu halten. D30 entscheidet nur über die 2-Meter-Abbruchgrenze, nicht über den Zustand offRoad.
>
> Punkt 2 – Numerische Toleranz bei QA-39
>
> QA-39 verlangt, dass das Fahrzeug am ersten Grenzübertritt mit d_max = 2,00 m stehen bleibt.
>
> Das ist als Sollverhalten richtig. Allerdings ist die numerische Toleranz laut Abschnitt 8.1 noch offen.
>
> Das ist kein konzeptioneller Fehler, aber bei der späteren technischen Spezifikation muss geklärt werden, wie diese Gleichheit numerisch geprüft wird. Andernfalls könnte QA einen korrekten Algorithmus wegen Rundungsabweichungen beanstanden.
>
> Punkt 3 – Bewegungsbahn innerhalb eines Simulationsschritts
>
> Abschnitt 5.7 lässt die konkrete Bewegungsbahn und das Verfahren zur Bestimmung des ersten Grenzübertritts ausdrücklich offen.
>
> Das ist gut. Diese Frage gehört tatsächlich in die technische Spezifikation und sollte nicht nachträglich durch die Produktspezifikation vorweggenommen werden.
>
> Wichtig ist allerdings: Die technische Umsetzung muss auch bei Beschleunigung und veränderlicher Drehrate zuverlässig funktionieren. Die bisherige Analyse mit konstanten Werten innerhalb eines Zeitschritts reicht dafür nicht als allgemeiner Nachweis.

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- `main` gemergt (enthält jetzt PR #6) und geprüft: `specs/product-stufe-1.md` ist dort weiterhin Version 1.
- Punkt 1: Textvorschlag für Version 1.1 neutral formuliert. Geändert sind die Begriffsdefinition von `offRoad`, 5.6, 5.8, QA-18, QA-31 und die Erläuterung zu QA-31.
- Punkte 2 und 3: Auftragsentwurf für die technischen Spezifikationen um die Abschnitte 4.1 (numerische Prüfung) und 4.2 (Nachweis bei veränderlicher Bewegung) ergänzt; 3.2 bis 3.4, Wertetabelle und Abschnitt 5 angepasst.
- Zuvor am selben Tag: diesen Auftragsentwurf in der Projektbibliothek angelegt (`auftraege/product-manager-technische-spezifikationen-stufe-1.md`). Er ist nicht erteilt.
- Im Repository wurde nur diese Berichtsdatei geändert. Beide Texte liegen in der Projektbibliothek.

### Besprochen und entschieden

- Der Projektinhaber stellt klar: D30 entscheidet nur über die Abbruchgrenze von 2,00 m, nicht über `offRoad`.
- Numerische Prüfung und Bewegungsbahn gehören in die technische Spezifikation. Die Analyse mit konstanten Werten im Zeitschritt reicht nicht als allgemeiner Nachweis.

### Annahmen und Vorschläge

- **Vorschlag:** Rechentoleranz der Simulation und Prüftoleranz von QA getrennt festlegen. Keine der beiden verschiebt die Abbruchgrenze.
- **Annahme:** Das Feedback zu QA-39 gilt auch für QA-20, weil dort ebenfalls bei genau 2,00 m geprüft wird.

Kern der Neufassung von 5.6:

> | `offRoad` | Bedingung |
> |---|---|
> | `false` | Das gesamte Fahrzeugrechteck liegt zwischen den beiden Außengrenzen und berührt keine von ihnen. |
> | `true` | Mindestens ein Teil des Fahrzeugrechtecks ragt über eine Außengrenze hinaus. |
> | nicht festgelegt | Das Fahrzeugrechteck berührt eine Außengrenze exakt, ohne über eine Außengrenze hinauszuragen. |

### Offene Punkte

- Version 1.1 ist nicht freigegeben; auf `main` gilt Version 1.
- Der Wert von `offRoad` bei exakter Berührung ist offen. Er bestimmt auch, ob die rote Markierung in diesem Fall sichtbar ist.
- Nächster Schritt: Übernahme und Freigabe von Version 1.1 durch den Projektinhaber, Löschen der fünf leeren Dateien, danach Auftrag für die technischen Spezifikationen.

### Rückfragen und Folgeentscheidungen

Keine neuen Rückfragen.

### Änderungsbedarf an bestehenden Dateien

Nur Vorschläge; keine dieser Dateien wurde geändert.

- `specs/product-stufe-1.md`: durch den überarbeiteten Textvorschlag für Version 1.1 ersetzen. Die neutrale Formulierung fehlt auch in Version 1.
- `README.md`, Freigabetabelle: Version 1.1 mit Freigabedatum eintragen.

### Testergebnisse

Keine Tests ausgeführt; reine Dokumentationsaufgabe. Dokumentprüfung des Textvorschlags: D1 bis D30, P1-001 bis P1-026 und QA-01 bis QA-40 vollständig; Tabellenspalten stimmig.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur im eigenen Schreibbereich geschrieben: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt.
4. Neue Spezifikationen im Repository: keine.
5. Bestehende Spezifikationen unverändert: erfüllt.
6. Widersprüche und offene Fragen dokumentiert: erfüllt.
7. Keine Entscheidung getroffen; Annahmen gekennzeichnet: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt. Er wurde erst nach der Überarbeitung angelegt, nicht fortlaufend.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: nicht verlangt. Der Bericht gelangt mit dem nächsten Pull Request nach `main`.

## 2027-01-01_22-09_product-manager_redaktion-version-1-1

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: Textvorschlag für Version 1.1 von `specs/product-stufe-1.md` (Projektbibliothek); `main`, Commit `ec994e4`, dort weiterhin Version 1. Wortlaut des Projektinhabers:

> Eine kleine redaktionelle Unstimmigkeit gibt es noch in P1-019: „Die Straße besteht getrennte, ununterbrochene Fahrtests …“ sollte vermutlich „Es sind getrennte, ununterbrochene Fahrtests …“ heißen. Außerdem würde ich bei P1-010 D27 in der Quellenangabe ergänzen und D27 bei P1-009 entfernen. D27 beschreibt die Messregel der Abbruchgrenze, nicht die allgemeine Steuerbarkeit außerhalb der Fahrbahn.

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- P1-019 im Textvorschlag: „Es sind getrennte, ununterbrochene Fahrtests von je mindestens fünf Minuten vorwärts und rückwärts möglich.“
- P1-009: D27 aus der Quellenangabe entfernt.
- P1-010: D27 stand bereits in der Quellenangabe; keine Änderung.
- Alle Verweise auf D27 bis D30 geprüft. D29 fehlte als Quelle bei P1-007 und ist ergänzt; die übrigen Verweise stimmen.
- Im Repository wurde nur diese Berichtsdatei geändert.

### Besprochen und entschieden

- D27 beschreibt nur die Messregel der Abbruchgrenze, nicht die allgemeine Steuerbarkeit außerhalb der Fahrbahn.

### Annahmen und Vorschläge

- **Annahme:** P1-019 endet auf „möglich“, damit der vom Projektinhaber angefangene Satz vollständig ist. Die Anforderung bleibt gleich.
- **Vorschlag:** D29 als Quelle bei P1-007, weil der Referenzpunkt in 5.5 zur Lenkung gehört und QA-40 ihn unter P1-007 prüft.

### Offene Punkte

- Version 1.1 ist nicht freigegeben; auf `main` gilt Version 1.
- Nächster Schritt: unverändert gegenüber dem vorigen Eintrag.

### Rückfragen und Folgeentscheidungen

Keine.

### Änderungsbedarf an bestehenden Dateien

- `specs/product-stufe-1.md`: durch den Textvorschlag für Version 1.1 ersetzen. Der Satz zu P1-019 steht auch in Version 1. Nicht geändert, nur vorgeschlagen.

### Testergebnisse

Keine Tests ausgeführt; reine Dokumentationsaufgabe.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur im eigenen Schreibbereich geschrieben: erfüllt.
3. `main` gemergt: erfüllt; seit dem vorigen Eintrag unverändert.
4. Neue Spezifikationen im Repository: keine.
5. Bestehende Spezifikationen unverändert: erfüllt.
6. Widersprüche und offene Fragen dokumentiert: erfüllt.
7. Keine Entscheidung getroffen; Annahmen gekennzeichnet: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt. Er wurde nach der Korrektur angelegt.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: nicht verlangt. Der Bericht gelangt mit dem nächsten Pull Request nach `main`.

## 2027-01-01_22-22_product-manager_entscheidungen-d27-d30

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: `specs/product-stufe-1.1.md` (Version 1.1, `main`, Commit `4af1018`); Analyse O1-001 in `reports/simulation-berichte.md`. Wortlaut (Aufzählung in Abschnitt 3, Punkt 4 zusammengezogen):

> Arbeitsauftrag: Entscheidungen D27 bis D30 dokumentieren  
> Adressat: Product-Manager  
> Projekt: DriveSim / SSM  
> Zielbereich: `docs/decision/`  
> 1. Ausgangslage und Ziel  
> Der Projektinhaber hat im Rahmen der Analyse O1-001 vier Entscheidungen zur geometrischen 2-Meter-Abbruchgrenze getroffen.  
> Diese Entscheidungen sind bislang in der Produktspezifikation Version 1.1 als D27 bis D30 enthalten. Sie sollen zusätzlich zentral im Entscheidungsbereich des Projekts dokumentiert werden.  
> Ziel ist eine nachvollziehbare, eigenständige Entscheidungsdokumentation. Die bereits getroffenen Entscheidungen dürfen dabei weder verändert noch durch neue Interpretationen erweitert werden.  
> 2. Verbindliche Entscheidungen  
> D27 – Geometrische Messregel  
> Die Entfernung zur Fahrbahn wird anhand der vier Fahrzeugecken gemessen.  
> Für jede Fahrzeugecke, die außerhalb einer der beiden äußeren Fahrbahngrenzen liegt, wird der senkrechte Abstand zur entsprechenden, geradlinig und unendlich verlängert gedachten Fahrbahngrenze bestimmt.  
> Maßgeblich ist der größte dieser Abstände über alle vier Fahrzeugecken und beide Fahrbahnseiten.  
> D28 – Erkennung innerhalb eines Zeitschritts  
> Die Simulation muss den ersten Zeitpunkt erkennen, an dem die Abbruchbedingung innerhalb eines Zeitschritts erreicht wird.  
> Die Simulation wird an diesem Zeitpunkt angehalten. Das Fahrzeug verbleibt an seiner tatsächlichen Position und Orientierung auf der berechneten Bewegungstrajektorie.  
> Eine nachträgliche Positionskorrektur ist nicht zulässig.  
> D29 – Geometrischer Fahrzeugmittelpunkt  
> Der geometrische Mittelpunkt des Fahrzeugrechtecks ist der translatorische Referenzpunkt des Fahrzeugs.  
> Die Position und die Rotation des Fahrzeugs beziehen sich auf diesen Mittelpunkt.  
> D30 – Abbruch bei exakt 2,00 Metern  
> Die Simulation wird abgebrochen, sobald der maximale geometrische Abstand den Wert von 2,00 Metern erreicht oder überschreitet.  
> Die Abbruchbedingung lautet:  
> `d_max(t) >= 2.00 m`  
> Der Abbruch erfolgt somit bereits bei exakt 2,00 Metern.  
> 3. Arbeitsumfang  
> 1. Prüfe die bestehende Struktur im Verzeichnis `docs/decision/`.  
> 2. Lege dort eine geeignete Entscheidungsdokumentation für D27 bis D30 an.  
> 3. Übernimm die vier Entscheidungen vollständig und inhaltlich unverändert.  
> 4. Dokumentiere für jede Entscheidung mindestens: Entscheidungs-ID; Titel; Status: beschlossen; Entscheidungsdatum: 01.01.2027; Entscheidungstext; Bezug zur Analyse O1-001; Bezug zur Produktspezifikation Version 1.1  
> 5. Stelle sicher, dass die Dokumentation eindeutig erkennen lässt, dass es sich um Entscheidungen des Projektinhabers handelt.  
> 4. Einschränkungen  
> * Ändere keine bestehende Produktspezifikation.  
> * Ändere keine technischen Schnittstellenspezifikationen.  
> * Führe keine Implementierung durch.  
> * Triff keine zusätzlichen Produkt- oder Technikentscheidungen.  
> * Verändere nicht die inhaltliche Bedeutung von D27 bis D30.  
> * Ändere keine README-Datei.  
> * Falls die vorgesehene Verzeichnisstruktur nicht existiert oder bereits eine geeignete Entscheidungsdatei vorhanden ist, dokumentiere dies im Bericht und nimm keine eigenmächtige Umstrukturierung vor.  
> 5. Erwartetes Ergebnis  
> * Eine neue oder – sofern bereits vorhanden und passend – ergänzte Entscheidungsdokumentation unter `docs/decision/`.  
> * Alle vier Entscheidungen D27 bis D30 sind vollständig und eindeutig dokumentiert.  
> * Ein Arbeitsbericht in `reports/`, der die angelegte oder ergänzte Datei nennt und die Durchführung nachvollziehbar zusammenfasst.  
> 6. Definition of Session Done  
> Der Auftrag ist abgeschlossen, wenn:  
> * D27, D28, D29 und D30 dokumentiert sind.  
> * Die Texte inhaltlich mit den bestätigten Entscheidungen und der Produktspezifikation Version 1.1 übereinstimmen.  
> * Keine nicht beauftragten Dateien verändert wurden.  
> * Der Arbeitsbericht erstellt wurde.  
> * Die Änderungen auf dem Branch des Product-Managers vorliegen und zur Prüfung bereitstehen.  
> Wichtig: Dieser Auftrag dient ausschließlich der Dokumentation bereits getroffener Entscheidungen. Er erteilt keine Freigabe für Änderungen an der Produktspezifikation oder für die Implementierung.  

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- Struktur geprüft: `docs/decision/` existiert auf `main` nicht. Vorhanden ist die leere Datei `docs/decisions.md`, die laut README für Entscheidungen vorgesehen ist.
- Keine Entscheidungsdatei im Repository angelegt oder ergänzt. Gründe stehen unter „Rückfragen und Folgeentscheidungen“.
- Vollständige Dokumentation von D27 bis D30 unten als Eintragsvorschlag aufgenommen. Derselbe Text liegt in der Projektbibliothek als `docs/entscheidungen-d27-bis-d30.md`.
- Die vier Texte mit `specs/product-stufe-1.1.md` verglichen: keine inhaltlichen Widersprüche.
- Im Repository wurde nur diese Berichtsdatei geändert.

### Besprochen und entschieden

- **Entscheidung D27 bis D30:** Der Projektinhaber hat die Entscheidungstexte im Arbeitsauftrag ausformuliert. Maßgeblicher Wortlaut siehe Eintragsvorschlag.
- Der Text zu D28 bestätigt die bisherige Annahme zur Halteposition: Das Fahrzeug bleibt dort stehen, wo es die Abbruchgrenze erreicht.

### Annahmen und Vorschläge

**Abgleich mit Version 1.1:** Die Spezifikation ist an zwei Stellen ausführlicher, ohne dem Auftrag zu widersprechen. Diese Zusätze sind nicht in die Entscheidungstexte übernommen.

- D27: In 5.7 steht zusätzlich, dass Abstände beider Seiten weder addiert noch verrechnet werden und `d_max = 0` gilt, wenn keine Ecke außerhalb liegt.
- D28: In 5.7 steht zusätzlich, dass eine Prüfung nur am Ende des Schritts nicht genügt und der Rest des Schritts nicht ausgeführt wird.

**Eintragsvorschlag für `docs/decisions.md`:**

> Der Projektinhaber hat diese Entscheidungen getroffen. Der Product Manager hat sie nur dokumentiert; die Entscheidungstexte stammen wörtlich aus dem Arbeitsauftrag des Projektinhabers vom 01.01.2027.
>
> ### D27 – Geometrische Messregel
>
> - **Entscheidungs-ID:** D27
> - **Status:** beschlossen
> - **Entscheidungsdatum:** 01.01.2027
> - **Entschieden durch:** Projektinhaber
> - **Analyse:** O1-001, `reports/simulation-berichte.md`
> - **Produktspezifikation:** `specs/product-stufe-1.1.md`, Version 1.1, Abschnitt 5.7 (Messregel) und Abschnitt 10
>
> **Entscheidungstext**
>
> Die Entfernung zur Fahrbahn wird anhand der vier Fahrzeugecken gemessen.
>
> Für jede Fahrzeugecke, die außerhalb einer der beiden äußeren Fahrbahngrenzen liegt, wird der senkrechte Abstand zur entsprechenden, geradlinig und unendlich verlängert gedachten Fahrbahngrenze bestimmt.
>
> Maßgeblich ist der größte dieser Abstände über alle vier Fahrzeugecken und beide Fahrbahnseiten.
>
> ### D28 – Erkennung innerhalb eines Zeitschritts
>
> - **Entscheidungs-ID:** D28
> - **Status:** beschlossen
> - **Entscheidungsdatum:** 01.01.2027
> - **Entschieden durch:** Projektinhaber
> - **Analyse:** O1-001, `reports/simulation-berichte.md`
> - **Produktspezifikation:** `specs/product-stufe-1.1.md`, Version 1.1, Abschnitt 5.7 (Abbruchbedingung) und Abschnitt 10
>
> **Entscheidungstext**
>
> Die Simulation muss den ersten Zeitpunkt erkennen, an dem die Abbruchbedingung innerhalb eines Zeitschritts erreicht wird.
>
> Die Simulation wird an diesem Zeitpunkt angehalten. Das Fahrzeug verbleibt an seiner tatsächlichen Position und Orientierung auf der berechneten Bewegungstrajektorie.
>
> Eine nachträgliche Positionskorrektur ist nicht zulässig.
>
> ### D29 – Geometrischer Fahrzeugmittelpunkt
>
> - **Entscheidungs-ID:** D29
> - **Status:** beschlossen
> - **Entscheidungsdatum:** 01.01.2027
> - **Entschieden durch:** Projektinhaber
> - **Analyse:** O1-001, `reports/simulation-berichte.md`
> - **Produktspezifikation:** `specs/product-stufe-1.1.md`, Version 1.1, Abschnitt 5.5 (Referenzpunkt) und Abschnitt 10
>
> **Entscheidungstext**
>
> Der geometrische Mittelpunkt des Fahrzeugrechtecks ist der translatorische Referenzpunkt des Fahrzeugs.
>
> Die Position und die Rotation des Fahrzeugs beziehen sich auf diesen Mittelpunkt.
>
> ### D30 – Abbruch bei exakt 2,00 Metern
>
> - **Entscheidungs-ID:** D30
> - **Status:** beschlossen
> - **Entscheidungsdatum:** 01.01.2027
> - **Entschieden durch:** Projektinhaber
> - **Analyse:** O1-001, `reports/simulation-berichte.md`
> - **Produktspezifikation:** `specs/product-stufe-1.1.md`, Version 1.1, Abschnitt 5.7 (Abbruchbedingung) und Abschnitt 10
>
> **Entscheidungstext**
>
> Die Simulation wird abgebrochen, sobald der maximale geometrische Abstand den Wert von 2,00 Metern erreicht oder überschreitet.
>
> Die Abbruchbedingung lautet:
>
> `d_max(t) >= 2.00 m`
>
> Der Abbruch erfolgt somit bereits bei exakt 2,00 Metern.

### Offene Punkte

- D27 bis D30 stehen noch nicht im Entscheidungsbereich `docs/`. Nächster Schritt: Übernahme durch den Projektinhaber.
- D1 bis D26 sind dort ebenfalls nicht eingetragen.

### Rückfragen und Folgeentscheidungen

1. **Blockierend für die Ablage – `docs/decision/` oder `docs/decisions.md`:** Der Auftrag nennt als Ziel `docs/decision/`. Dieses Verzeichnis gibt es nicht, und es liegt außerhalb der Pfade, die README und Rollenanweisung dem Product Manager erlauben. Laut README ist die Zuständigkeitstabelle die Obergrenze, und kein Arbeitsauftrag verleiht Schreibrechte auf `docs/decisions.md`. Abschnitt 4 des Auftrags verlangt für diesen Fall eine Meldung statt einer Umstrukturierung. Trägt der Projektinhaber den Vorschlag in `docs/decisions.md` ein, oder erlaubt er ausdrücklich eine neue Datei unter `docs/decision/`?

### Änderungsbedarf an bestehenden Dateien

Nur Vorschläge; keine dieser Dateien wurde geändert.

- `docs/decisions.md`: Eintragsvorschlag übernehmen.
- `README.md`, Freigabetabelle: Der Pfad lautet `specs/product-stufe-1.1md` statt `specs/product-stufe-1.1.md`, und als Version steht 1 statt 1.1.
- `specs/product-stufe-1.1.md`, Kopf: Die Zeile „Dokument“ nennt noch `specs/product-stufe-1.md`.
- `reports/simulation-berichte.md` (Simulations-Agent): Die Kennung des Eintrags zu O1-001 enthält „22-xx“ statt einer Uhrzeit. Ein Verweis auf die Kennung ist deshalb nicht eindeutig; der Vorschlag verweist auf die Datei.

### Testergebnisse

Keine Tests ausgeführt; reine Dokumentationsaufgabe.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur im eigenen Schreibbereich geschrieben: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt.
4. Neue Spezifikationen im Repository: keine.
5. Bestehende Spezifikationen unverändert: erfüllt.
6. Widersprüche und offene Fragen dokumentiert: erfüllt.
7. Keine Entscheidung getroffen; Entscheidungstexte wörtlich übernommen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: von `agent/product-manager` nach `main` eröffnet. Er enthält auch die vorherigen Berichtseinträge und die README-Zeile „Stand“ des Projektinhabers (Commit `4c1261b`).

## 2027-01-01_23-02_product-manager_technische-spezifikationen-stufe-1

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: `main`, Commit `d10e390`; `specs/product-stufe-1.1.md` (Version 1.1, freigegeben); `docs/decisions.md` (D27 bis D30). Wortlaut:

> Arbeitsauftrag: Technische Spezifikationen für Ausbaustufe 1 entwerfen  
> Adressat: Product Manager  
> Projekt: DriveSim / SSM  
> Branch: `agent/product-manager`  
> Zielbranch: `main`  
> Ergebnis: Fünf technische Spezifikationsentwürfe, Version 0.1  
> 1. Ausgangslage und Ziel  
> Die Produktspezifikation für Ausbaustufe 1 wurde als Version 1.1 auf `main` freigegeben.  
> Der nächste Schritt besteht darin, aus den freigegebenen Produktanforderungen technische Spezifikationen abzuleiten. Diese sollen den nachfolgenden Agenten (Simulation, UI und QA) eine gemeinsame, eindeutige technische Grundlage geben.  
> Deine Aufgabe ist es, fünf neue technische Spezifikationsdateien als Entwürfe zu erstellen.  
> Die Entwürfe dürfen keine neuen Produktentscheidungen treffen und müssen klar zwischen verbindlichen Anforderungen, technischen Vorschlägen und offenen Fragen unterscheiden.  
> 2. Verbindliche Arbeitsgrundlage  
> Arbeite ausschließlich auf Grundlage des aktuellen Stands von `main`.  
> Berücksichtige insbesondere:  
> * `README.md`  
> * die geltenden Rollen- und Projektregeln  
> * `specs/product-stufe-1.1.md` (Version 1.1, freigegeben)  
> * `reports/simulation-berichte.md`, insbesondere die Analyse zu O1-001  
> * `docs/decisions.md`  
> Die Freigabetabelle in der README ist für DriveSim weiterhin verbindlich.  
> Technische Rahmenbedingungen aus der README dürfen als Grundlage verwendet werden, sofern sie nicht im Widerspruch zu freigegebenen Entscheidungen stehen. Rahmenbedingungen, die nicht ausdrücklich beschlossen wurden, sind als Vorschläge zu kennzeichnen.  
> Die fünf bisherigen leeren Spezifikationsdateien wurden bereits auf deiner Branch gelöscht. Lege die fünf Dateien neu an. Eine erneute Löschung ist nicht erforderlich.  
> 3. Zu erstellende Dateien  
> Erstelle die folgenden fünf Dateien in der angegebenen Reihenfolge:  
> 3.1 `specs/product.md`  
> Übergreifende technische Grundlagen:  
> * Maßeinheiten und Zahlenformate  
> * Koordinatensystem und Vorzeichenkonventionen  
> * Winkeldefinition und Drehrichtung  
> * Zeitmodell und Zeitschritte  
> * IDs und Zustandsdefinitionen  
> * Determinismus und Zufallszahlengenerierung  
> * Seed-Verwendung  
> * übergreifende technische Konventionen  
> Achte darauf, bereits freigegebene Produktregeln nicht zu duplizieren oder abzuändern.  
> Berücksichtige die Strukturvorgabe aus der README, insbesondere den dort referenzierten Abschnitt 6.  
> 3.2 `specs/road.md`  
> Technische Spezifikation der Fahrbahn:  
> * Fahrbahnbreite und Fahrstreifen  
> * Fahrbahnmittelpunkt und Begrenzungen  
> * Geometrie der geraden, unendlich ausgedehnten Fahrbahn  
> * Verhalten an der Fahrbahngrenze  
> * Definition von `offRoad`  
> * geometrische Grundlage der 2-Meter-Abbruchregel gemäß D27  
> Die genaue Bedeutung von `offRoad` bei exaktem Kontakt mit der Fahrbahngrenze ist noch nicht abschließend entschieden. Behandle diesen Punkt als Vorschlag oder offene Frage, nicht als verbindliche Regel.  
> 3.3 `specs/car.md`  
> Technische Spezifikation des Fahrzeugs:  
> * Fahrzeugabmessungen  
> * Fahrzeugmittelpunkt als geometrischer Referenzpunkt gemäß D29  
> * Fahrzeugrechteck und dessen vier Ecken  
> * Beschleunigen, Bremsen und Ausrollen  
> * Stillstand und Richtungswechsel  
> * Geschwindigkeitsbegrenzung  
> * Lenkverhalten vorwärts und rückwärts gemäß D26  
> * Bewegungsmodell innerhalb eines Zeitschritts bei veränderlicher Geschwindigkeit und Giergeschwindigkeit  
> Noch nicht freigegebene Fahrzeugparameter sind als Vorschläge zu kennzeichnen.  
> 3.4 `specs/simulation.md`  
> Technische Spezifikation der Simulation:  
> * Simulationszustände und Zustandsübergänge  
> * Ablauf eines Simulationsschritts  
> * Verarbeitung von Eingaben  
> * Verhalten bei Fokusverlust  
> * Verhalten bei gleichzeitig eintretenden Abbruchbedingungen  
> * Initialzustand  
> * Abbruchbedingungen  
> * Umgang mit ungültigen Befehlen  
> * Trennung zwischen Simulation und UI  
> Insbesondere sind D28 und D30 umzusetzen:  
> * Die erste Überschreitung der 2-Meter-Abbruchgrenze innerhalb eines Zeitschritts ist zu erkennen.  
> * Die Simulation hält an dem Zeitpunkt an, an dem die Abbruchbedingung erstmals erfüllt wird.  
> * Es erfolgt keine nachträgliche Positionskorrektur.  
> * Die Abbruchbedingung lautet `d_max(t) >= 2,00 m`.  
> Beschreibe das notwendige Verfahren einschließlich seiner mathematischen Grundlagen und Grenzen.  
> 3.5 `specs/ui.md`  
> Technische Spezifikation der Benutzeroberfläche:  
> * Tastatureingaben und deren Zuordnung  
> * Tastaturfokus und Fokusverlust  
> * Darstellung und Skalierung bei 1280 × 720  
> * Zustandsabhängige Bedienelemente  
> * rote Markierung und Meldungen  
> * Geschwindigkeitsanzeige und Rundung  
> * Anzeige der Fahrtrichtung im Stillstand  
> * Schnittstelle zur Simulation  
> Die UI darf keine eigene Physikberechnung, `offRoad`-Ermittlung oder Abbruchlogik implementieren.  
> 4. Besondere technische Prüfaufträge  
> 4.1 Parameter und Toleranzen  
> Für folgende Werte können noch verbindliche Festlegungen fehlen:  
> * Fahrzeuglänge und Fahrzeugbreite  
> * Fahrstreifenbreite  
> * Simulationszeitschritt  
> * numerische Berechnungstoleranz für die Abbruchzeit  
> * QA-Testtoleranzen  
> Falls ein Wert nicht verbindlich festgelegt ist, entwickle einen begründeten technischen Vorschlag.  
> Kennzeichne jeden solchen Wert ausdrücklich als nicht freigegebenen Vorschlag und dokumentiere die Begründung sowie die Auswirkungen.  
> Unterscheide ausdrücklich zwischen:  
> * numerischer Berechnungstoleranz der Simulation  
> * Toleranz bei der Überprüfung von Testergebnissen  
> Eine Toleranz darf die freigegebene Abbruchgrenze von exakt 2,00 m nicht verschieben. Insbesondere darf sie nicht dazu führen, dass die Simulation erst nachträglich korrigiert oder die Abbruchbedingung verändert wird.  
> 4.2 Geometrische Abbruchregel innerhalb eines Zeitschritts  
> Untersuche die Bewegung des Fahrzeugs innerhalb eines Zeitschritts bei veränderlicher Geschwindigkeit und Giergeschwindigkeit.  
> Der Nachweis muss insbesondere berücksichtigen:  
> * Beschleunigen und gleichzeitiges Lenken  
> * Bremsen bis zum Stillstand und gleichzeitiges Lenken  
> * Rückwärtsfahrt und gleichzeitiges Lenken  
> * kurzzeitige Überschreitung der Abbruchgrenze mit anschließendem Zurückkehren unter die Grenze  
> * Wechsel der maßgeblichen Fahrzeugecke  
> * beide äußeren Fahrbahngrenzen  
> * exakte Berührung der Abbruchgrenze  
> Es muss nachvollziehbar geklärt werden, ob das vorgeschlagene Verfahren die erste Grenzüberschreitung zuverlässig erkennt oder ob zwischen zwei Messpunkten eine Überschreitung unentdeckt bleiben könnte.  
> Wichtig: Behaupte keinen mathematischen Nachweis, wenn dieser nicht erbracht wurde. Wenn die Zuverlässigkeit nicht bewiesen werden kann, dokumentiere:  
> 1. welche Fälle sicher abgedeckt sind,  
> 2. welche Fälle nicht sicher abgedeckt sind,  
> 3. welche Annahmen dem Verfahren zugrunde liegen,  
> 4. welche offene technische Frage daraus entsteht.  
> D28 und D30 bleiben dabei unverändert verbindlich.  
> 5. Vollständigkeits- und Konsistenzprüfung  
> Prüfe vor Abschluss:  
> 1. Sind alle relevanten Anforderungen aus Abschnitt 9 und dem Bereich `TECHNISCH OFFEN` der Produktspezifikation berücksichtigt?  
> 2. Sind sämtliche freigegebenen Entscheidungen D1 bis D30 korrekt berücksichtigt?  
> 3. Widersprechen sich die fünf technischen Spezifikationen nicht?  
> 4. Sind Produktregeln von technischen Implementierungsvorschlägen getrennt?  
> 5. Sind die Anforderungen P1-001 bis P1-026 den technischen Spezifikationen zugeordnet?  
> 6. Sind die QA-Testfälle QA-01 bis QA-40 den jeweiligen technischen Regeln zugeordnet?  
> 7. Sind alle Testfälle technisch ausführbar, soweit die erforderlichen Festlegungen vorliegen?  
> 8. Sind fehlende Voraussetzungen für einzelne QA-Testfälle ausdrücklich dokumentiert?  
> 9. Sind alle Parameter und Toleranzen eindeutig als verbindlich oder vorgeschlagen gekennzeichnet?  
> 10. Ist der Nachweis zur Erkennung der ersten Abbruchgrenzenüberschreitung erbracht oder sind seine Grenzen ausdrücklich dokumentiert?  
> Umgang mit QA-01 bis QA-40  
> Ordne jedem QA-Testfall die zugehörige technische Regel zu.  
> Wenn ein Testfall aufgrund fehlender Produktentscheidungen oder technischer Festlegungen nicht eindeutig ausführbar ist:  
> * kennzeichne ihn als noch nicht vollständig spezifiziert,  
> * benenne die fehlende Festlegung,  
> * formuliere die offene Frage,  
> * triff keine eigene Entscheidung, um den Testfall scheinbar ausführbar zu machen.  
> 6. Abgrenzung und Einschränkungen  
> Du darfst:  
> * neue technische Spezifikationsdateien erstellen,  
> * technische Lösungsvorschläge entwickeln,  
> * offene Fragen identifizieren,  
> * Konsistenz- und Vollständigkeitsprüfungen durchführen.  
> Du darfst nicht:  
> * bestehende freigegebene Produktspezifikationen verändern,  
> * die README verändern,  
> * Rollen- oder Projektregeln verändern,  
> * `docs/decisions.md` verändern,  
> * Berichte anderer Agenten verändern,  
> * Implementierungscode erstellen oder verändern,  
> * Tests implementieren oder ausführen,  
> * Produktentscheidungen treffen,  
> * technische Vorschläge eigenständig als verbindlich festlegen,  
> * Architekturentscheidungen vorwegnehmen, die nicht Teil dieses Auftrags sind.  
> Technische Vorschläge, die das sichtbare Verhalten oder die Produktlogik beeinflussen, müssen ausdrücklich als Vorschläge oder offene Fragen gekennzeichnet werden.  
> 7. Abschlussbericht  
> Ergänze `reports/product-manager-berichte.md` nach dem geltenden Berichtsformat.  
> Der Bericht muss enthalten:  
> 7.1 Erstellte Dateien  
> Für jede der fünf Dateien:  
> * Dateiname  
> * Zweck  
> * wesentliche Inhalte  
> * Status des Entwurfs  
> 7.2 Übernommene Anforderungen  
> Liste die verwendeten freigegebenen Anforderungen und Entscheidungen auf.  
> 7.3 Technische Vorschläge  
> Liste sämtliche nicht freigegebenen technischen Vorschläge auf, jeweils mit:  
> * vorgeschlagenem Wert oder Verfahren  
> * Begründung  
> * Auswirkungen  
> * erforderlicher Entscheidung  
> 7.4 Offene Fragen  
> Liste sämtliche offenen technischen und produktbezogenen Fragen auf.  
> 7.5 QA-Zuordnung  
> Dokumentiere die Zuordnung von QA-01 bis QA-40 und kennzeichne Testfälle, die noch nicht vollständig ausführbar sind.  
> 7.6 Nachweis zur Abbruchregel  
> Dokumentiere den mathematischen Nachweis oder die Grenzen des vorgeschlagenen Verfahrens.  
> 7.7 Vorgeschlagene Entscheidungen  
> Wenn technische Vorschläge eine Entscheidung des Projektinhabers erfordern, formuliere mögliche Einträge für `docs/decisions.md`.  
> Ändere diese Datei nicht selbst.  
> 7.8 Geänderte Dateien  
> Liste alle neu angelegten und geänderten Dateien vollständig auf.  
> 8. Definition of Session Done  
> Der Auftrag ist abgeschlossen, wenn:  
> * alle fünf technischen Spezifikationsdateien als Version 0.1 erstellt wurden,  
> * die Vollständigkeits- und Konsistenzprüfung dokumentiert ist,  
> * alle technischen Vorschläge ausdrücklich gekennzeichnet sind,  
> * alle offenen Fragen dokumentiert sind,  
> * die QA-Zuordnung vollständig vorliegt,  
> * der Nachweis zur Abbruchregel erbracht oder seine Grenzen nachvollziehbar dokumentiert ist,  
> * keine unzulässigen Dateien verändert wurden,  
> * der Abschlussbericht vollständig ist,  
> * ein Pull Request von `agent/product-manager` nach `main` erstellt wurde.  
> Es ist keine Implementierung und keine Testausführung erforderlich.  
> Wichtig: Alle fünf Spezifikationen sind Entwürfe. Sie gelten erst nach Prüfung und ausdrücklicher Freigabe durch den Projektinhaber als verbindlich.  
> Der Projektinhaber übernimmt Review, Freigabe und Merge des Pull Requests.  

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

**Ausgangslage geprüft:** Version 1.1 ist in der Freigabetabelle als freigegeben eingetragen. `docs/decisions.md` enthält D27 bis D30. Die fünf leeren Dateien waren auf diesem Branch gelöscht, auf `main` sind sie noch vorhanden. Der Pull Request zeigt sie deshalb als geänderte statt als neue Dateien.

**Erstellte Dateien (7.1)**, alle Version 0.1, ENTWURF, nicht freigegeben:

| Datei | Zweck | Wesentliche Inhalte |
|---|---|---|
| `specs/product.md` | gemeinsame Grundlagen | Einheiten, Koordinaten, Zeit, Determinismus, Seed, Kennungen, Toleranzen in Abschnitt 6; Zuordnung P1-001 bis P1-026 |
| `specs/road.md` | Straße | Maße, Endlosigkeit, `offRoad`, Berechnung von `d_max` |
| `specs/car.md` | Fahrzeug | Maße, Ecken, Fahrphysik, Lenkung, Bewegungsbahn im Zeitschritt |
| `specs/simulation.md` | Ablauf und Schnittstelle | Zustände, Schrittablauf, Abbruchverfahren mit Nachweis, Befehle, Zustandsfelder, zehn Prüffälle |
| `specs/ui.md` | Oberfläche | Tasten, Fokus, Fahransicht, Schaltflächen, Meldungen, Anzeigen, Zeitsteuerung |

**Übernommene Anforderungen (7.2):** P1-001 bis P1-026 und D1 bis D30 aus `product-stufe-1.1.md`, unverändert und nur durch Verweis. Abschnitt 9 und alle Stellen „TECHNISCH OFFEN“ sind einer Datei zugeordnet. Jede ist als Vorschlag festgelegt oder als Frage ausgewiesen.

**Nachweis zur Abbruchregel (7.6):** `simulation.md`, 4.5, mit den Bahneigenschaften in `car.md`, 4.7.

- Bewiesen, für die exakte Bahn und exakte Rechnung: Zwischen zwei Messpunkten bleibt kein Übertritt unentdeckt, der 2,00 m um mehr als rund 10⁻¹⁵ m übersteigt. Der Beweis nutzt eine obere Schranke von 32 m/s² für die seitliche Eckenbeschleunigung. Er gilt für Beschleunigen, Bremsen bis zum Stillstand, Richtungswechsel und Rückwärtsfahrt, jeweils mit Lenken, für kurze Übertritte, Wechsel der Ecke und beide Außengrenzen.
- Nicht bewiesen: das Verhalten, wenn die Bahn 2,00 m nur berührt oder um weniger als den Rundungsfehler übersteigt (G1). Ebenso sind die Annahmen zu Rundungsfehlern (G2) und zur Näherung der Position (G3) nur rechnerisch belegt.
- Zugesichert wird deshalb nur die Rechentoleranz von 10⁻⁹ m. Offene Frage dazu: TF-07.
- D28 und D30 sind unverändert übernommen.

**Geänderte Dateien (7.8):** neu `specs/product.md`, `specs/road.md`, `specs/car.md`, `specs/simulation.md`, `specs/ui.md`; fortgeschrieben `reports/product-manager-berichte.md`. Keine weiteren.

### Besprochen und entschieden

Keine neuen Entscheidungen. Der Projektinhaber hat den Auftrag erteilt und die leeren Dateien auf diesem Branch selbst gelöscht.

### Annahmen und Vorschläge

**Technische Vorschläge (7.3).** Keiner ist freigegeben. „Freigabe“ heißt: Der Vorschlag wird mit der Freigabe der Datei verbindlich. Steht zusätzlich eine TF-Nummer, ist vorher die Frage zu beantworten.

| Nr. | Vorschlag | Begründung | Auswirkung | Entscheidung |
|---|---|---|---|---|
| TV-01 | SI-Einheiten und Radiant intern | einfache Formeln, eine Quelle je Größe | Umrechnung nur in der Oberfläche | Freigabe |
| TV-02 | Zahlen doppelter Genauigkeit, keine Rundung in der Simulation | JavaScript-Standard | Rundung nur in Anzeigen | Freigabe |
| TV-03 | `x` längs, `y` nach links, Winkel gegen den Uhrzeigersinn | mathematische Standardlage | legt Vorzeichen aller Schnittstellenwerte fest | Freigabe |
| TV-04 | Zeitschritt 1/60 s | Vorschlag der README, passt zu 60 Hz | geht in die Schranken des Nachweises ein | Freigabe; TF-01 |
| TV-05 | gleiche Eingabe je Schritt ergibt gleichen Zustand | Vorschlag der README | Grundlage für QA-38 | Freigabe; TF-01 |
| TV-06 | Seed wird angenommen, in Stufe 1 ohne Wirkung; kein Zufallsgenerator | Stufe 1 hat keinen Zufall, README sieht den Seed vor | Schnittstelle bleibt für Stufe 2 passend | Freigabe; TF-01 |
| TV-07 | englische technische Namen, Kennung `car-1`, vier Zustandsnamen | eindeutige Schnittstelle | gilt für Simulation, Oberfläche und QA | Freigabe |
| TV-08 | Rechentoleranz 10⁻⁹ m; Prüftoleranz 10⁻⁶ (Länge, Winkel, Tempo, Zeit) | Trennung nach Auftrag 4.1 | macht QA-20 und QA-39 prüfbar, verschiebt 2,00 m nicht | Freigabe |
| TV-09 | Spurbreite 3,50 m, Fahrbahn 10,50 m | übliche Breite, exakt darstellbar | sichtbares Platzangebot, Weg bis zur Grenze | Freigabe; TF-03 |
| TV-10 | Straße ohne Abschnitte, unbegrenztes `x` | einfachste Form der Endlosigkeit | kein Speicherwachstum | Freigabe |
| TV-11 | `offRoad = false` bei exakter Berührung | gleichbedeutend mit `d_max > 0` | rote Markierung erst bei echtem Überstand | Freigabe; TF-02 |
| TV-12 | Fahrzeug 4,50 m × 1,75 m | Pkw-Größe, passt in die Spur, exakt darstellbar | vollständiges Verlassen vor dem Abbruch möglich | Freigabe; TF-03 |
| TV-13 | Wechsel (Stillstand, Höchsttempo) mitten im Schritt | kein Fehler durch die Schrittlänge | Zeiten und Strecken wie in der Produktspezifikation | Freigabe |
| TV-14 | Linkslenken rückwärts dreht im Uhrzeigersinn | Wortlaut von D13, Verhalten echter Autos | sichtbares Fahrverhalten rückwärts | Freigabe; TF-04 |
| TV-15 | Bahn mit Gauß-Formeln, eine Bahn für Bewegung und Prüfung | veränderliches Tempo und Drehrate | Grundlage des Nachweises | Freigabe |
| TV-16 | Befehle, Zustandsfelder, Rückmeldungen | README verlangt feste Namen | Vertrag zwischen Simulation und Oberfläche | Freigabe; TF-01 |
| TV-17 | gehaltene Tasten wirken nach Start, Fortsetzen und Neustart | D2: aktiv, solange gedrückt | sofortiges Losfahren möglich | Freigabe; TF-05 |
| TV-18 | Reihenfolge im Zeitschritt | eindeutiges Ergebnis bei mehreren Ereignissen | Abbruch geht einem späteren Fokusverlust vor | Freigabe |
| TV-19 | Suche des ersten Übertritts durch Abschätzen und Halbieren | lückenlose Aussage zwischen Messpunkten | siehe Nachweis | Freigabe; TF-07 |
| TV-20 | Startposition `x = 0`; Seed bleibt beim Neustart | einfachster Wert | Ausgangszustand vollständig bestimmt | Freigabe |
| TV-21 | Tempo bleibt in Pause und nach Abbruch eingefroren | Fortsetzen braucht den Wert | Anzeige kann bei stehendem Bild ungleich 0 sein | Freigabe; TF-06 |
| TV-22 | Prüfstart nur für QA | Lagen aus QA-20 und QA-39 sind durch Fahren nicht gezielt erreichbar | zusätzlicher Parameter, für Nutzer unsichtbar | Freigabe; TF-08 |
| TV-23 | Tastenlage statt Zeichen; Fokusverlust über `blur` und `visibilitychange` | unabhängig von Umschalttaste | gehaltene Tasten nach Fokusverlust neu drücken | Freigabe |
| TV-24 | vier feste Schaltflächen, nicht mögliche deaktiviert; Leertaste löst keine aus | Leertaste ist die Bremse | Bedienbarkeit | Freigabe |
| TV-25 | Canvas 2D von oben, 15 px/m bei 1280 × 720, Fahrzeug längs mittig | README-Vorschlag, Bereich bis zur Grenze sichtbar | Aussehen der Fahransicht | Freigabe; TF-12, TF-01 |
| TV-26 | Farben und Platz der Meldungen | deutliche Unterscheidung, Text zusätzlich zur Farbe | Aussehen | Freigabe |
| TV-27 | ganze km/h, Plus- und Minuszeichen, 0 ohne Vorzeichen | Wortlaut „positives Vorzeichen“ | unter 0,5 km/h steht 0 | Freigabe; TF-09 |
| TV-28 | „Vorwärts“, „Rückwärts“, „Stillstand“; Pfeil und Grad | Ausrichtung bleibt im Stillstand sichtbar | Anzeige im Stillstand geklärt | Freigabe |
| TV-29 | Schritte nach Echtzeit, höchstens 15 je Bild, keine Interpolation | unabhängig von der Bildrate | zu langsame Rechner laufen verlangsamt | Freigabe; TF-10 |
| TV-30 | lesender Prüfzugang `drivesim.getState()` | QA-37 braucht einen Vergleichswert | für Nutzer ohne Wirkung | Freigabe; TF-11 |

**Vorschläge für `docs/decisions.md` (7.7).** Die Texte gelten nur, wenn der Projektinhaber so entscheidet. Nummern vergibt der Projektinhaber.

1. *Maße:* Jede Spur ist 3,50 m breit. Das Fahrzeug ist 4,50 m lang und 1,75 m breit.
2. *Zeitschritt:* Die Simulation rechnet mit einem festen Zeitschritt von 1/60 Sekunde.
3. *Berührung der Außengrenze:* Bei exakter Berührung ohne Überstand ist `offRoad` `false`.
4. *Rückwärtslenkung:* Bei Rückwärtsfahrt dreht eine Linkseingabe das Fahrzeug im Uhrzeigersinn, eine Rechtseingabe gegen den Uhrzeigersinn.
5. *Toleranzen:* Die Rechentoleranz der Simulation beträgt 10⁻⁹ m, die Prüftoleranz von QA 10⁻⁶ m. Die Abbruchgrenze bleibt `d_max(t) ≥ 2,00 m`. Eine Berührung innerhalb der Rechentoleranz gilt nicht als Fehler.
6. *Gehaltene Tasten:* Eine gedrückte Taste wirkt auch nach Start, Fortsetzen und Neustart. Nur der Fokusverlust setzt sie zurück.
7. *Tempo beim Anhalten:* In „Pausiert“ und „Abgebrochen“ zeigt die Anzeige das Tempo beim Anhalten.
8. *Geschwindigkeitsanzeige:* Ganze km/h mit Plus- oder Minuszeichen, 0 ohne Vorzeichen.
9. *Prüfhilfen:* QA darf einen Prüfstart und einen lesenden Zugriff auf den Zustand nutzen. Die Oberfläche bietet beides dem Nutzer nicht an.
10. *Langsame Rechner:* Kann die Echtzeit nicht gehalten werden, läuft die Simulation langsamer, ohne Schritte zu überspringen.
11. *Fenstergröße:* 1280 × 720 bezeichnet die nutzbare Fläche im Browserfenster.
12. *Technischer Rahmen:* Die Festlegungen der README unter „Technischer Rahmen“ sind verbindlich, soweit sie Ausbaustufe 1 betreffen.

### Offene Punkte

- Alle fünf Dateien sind Entwürfe. Umgesetzt werden darf erst nach Freigabe in der README-Tabelle.
- `docs/architecture.md` ist leer und braucht laut README vor der Umsetzung ebenfalls eine Freigabe. Sie war nicht Teil des Auftrags.
- Nächster Schritt: Fragen TF-01 bis TF-12 beantworten, danach Überarbeitung oder Freigabe.

**Vollständigkeits- und Konsistenzprüfung (Auftrag, Abschnitt 5):**

| Nr. | Ergebnis |
|---:|---|
| 1 | Ja. Abschnitt 9 und alle Stellen „TECHNISCH OFFEN“ sind zugeordnet. |
| 2 | Ja. D1 bis D30 sind in den Dateien genannt und inhaltlich unverändert. |
| 3 | Keine Widersprüche gefunden. Jede Regel steht an einer Stelle, alle Verweise zwischen den Dateien führen auf vorhandene Abschnitte. |
| 4 | Ja, durch die Kennzeichnungen [P], [TV], [TF]. |
| 5 | Ja, `product.md`, Abschnitt 4. |
| 6 | Ja, Tabelle unten. |
| 7 | Ja, sobald die jeweils genannten Festlegungen freigegeben sind. |
| 8 | Ja, Tabelle unten. |
| 9 | Ja. Alle Werte außerhalb der Produktspezifikation sind Vorschläge. |
| 10 | Nachweis erbracht für die exakte Bahn, Grenzen G1 bis G3 dokumentiert. |

**QA-Zuordnung (7.5).** 16 Prüfschritte sind mit den freigegebenen Produktregeln eindeutig, 24 noch nicht. „Vollständig spezifiziert“ heißt nicht, dass es schon etwas zu prüfen gibt; die Umsetzung fehlt.

| QA | Technische Regel | Stand | Fehlende Festlegung |
|---|---|---|---|
| QA-01 | road 4.1; ui 4.3 | vollständig spezifiziert | – |
| QA-02 | car 4.3, 4.4; ui 4.1 | vollständig spezifiziert | – |
| QA-03 | car 4.3, 4.4; ui 4.1 | vollständig spezifiziert | – |
| QA-04 | car 4.5; ui 4.1 | vollständig spezifiziert | – |
| QA-05 | car 4.3, 4.4 | noch nicht vollständig spezifiziert | Messwerte und Prüftoleranz (TV-08, TV-16) |
| QA-06 | car 4.3, 4.5 | noch nicht vollständig spezifiziert | Messwerte und Prüftoleranz (TV-08, TV-16) |
| QA-07 | car 4.3, 4.5 | noch nicht vollständig spezifiziert | Drehsinn rückwärts (TF-04) |
| QA-08 | car 4.3 | noch nicht vollständig spezifiziert | Messwerte und Prüftoleranz (TV-08, TV-16) |
| QA-09 | car 4.3, 4.4 | noch nicht vollständig spezifiziert | Messwerte und Prüftoleranz (TV-08, TV-16) |
| QA-10 | car 4.3, 4.4 | noch nicht vollständig spezifiziert | Messwerte und Prüftoleranz (TV-08, TV-16) |
| QA-11 | car 4.3, 4.4 | noch nicht vollständig spezifiziert | Messwerte und Prüftoleranz (TV-08, TV-16) |
| QA-12 | car 4.5 | noch nicht vollständig spezifiziert | Messwerte und Prüftoleranz (TV-08, TV-16) |
| QA-13 | car 4.5 | noch nicht vollständig spezifiziert | Drehsinn rückwärts (TF-04) |
| QA-14 | car 4.5 | noch nicht vollständig spezifiziert | Messwerte und Prüftoleranz (TV-08, TV-16) |
| QA-15 | road 4.2; ui 4.3 | vollständig spezifiziert | – |
| QA-16 | road 4.2; ui 4.3 | vollständig spezifiziert | – |
| QA-17 | road 4.3 | noch nicht vollständig spezifiziert | Maße (TF-03); Ablesen von `offRoad` (TV-16, TF-11) |
| QA-18 | road 4.3 | noch nicht vollständig spezifiziert | wie QA-17 |
| QA-19 | simulation 4.3 | vollständig spezifiziert | – |
| QA-20 | road 4.4; simulation 4.5, 4.8; ui 4.5 | noch nicht vollständig spezifiziert | Maße (TF-03), Toleranzen (TV-08), Prüfstart (TF-08) |
| QA-21 | simulation 4.2, 4.6; ui 4.4 | vollständig spezifiziert | – |
| QA-22 | simulation 4.2, 4.6 | vollständig spezifiziert | – |
| QA-23 | simulation 4.2, 4.7 | vollständig spezifiziert | – |
| QA-24 | simulation 4.6 | noch nicht vollständig spezifiziert | Startwerte und Zustandsfelder (TV-16, TV-20) |
| QA-25 | simulation 4.7; ui 4.2 | vollständig spezifiziert | – |
| QA-26 | ui 4.3, 4.4 | noch nicht vollständig spezifiziert | Bedeutung von 1280 × 720 (TF-12) |
| QA-27 | ui 4.3, 4.8 | noch nicht vollständig spezifiziert | Bedeutung von 1280 × 720 (TF-12) |
| QA-28 | ui 4.4 | vollständig spezifiziert | – |
| QA-29 | ui 4.6 | noch nicht vollständig spezifiziert | Vorzeichen und Rundung (TF-09) |
| QA-30 | ui 4.7 | vollständig spezifiziert | – |
| QA-31 | road 4.3; ui 4.5 | noch nicht vollständig spezifiziert | Maße (TF-03): Ob vollständiges Verlassen möglich ist, hängt von der Breite ab |
| QA-32 | ui 4.3, 4.4 | vollständig spezifiziert | – |
| QA-33 | car 4.3, 4.4 | noch nicht vollständig spezifiziert | Messwerte und Prüftoleranz (TV-08, TV-16) |
| QA-34 | car 4.3, 4.4 | noch nicht vollständig spezifiziert | Messwerte und Prüftoleranz (TV-08, TV-16) |
| QA-35 | ui 4.1 | vollständig spezifiziert | – |
| QA-36 | simulation 4.2, 4.7; ui 4.2 | vollständig spezifiziert | – |
| QA-37 | simulation 5.2; ui 4.6, 4.7, 4.9 | noch nicht vollständig spezifiziert | Vergleichswert im Browser (TF-11), Rundung (TF-09) |
| QA-38 | product 6.3, 6.4; ui 4.8 | noch nicht vollständig spezifiziert | Zeitschritt und Eingabe je Schritt (TV-04, TV-16) |
| QA-39 | car 4.6; simulation 4.5, 7 | noch nicht vollständig spezifiziert | Toleranzen (TV-08), Bahn (TV-15), Verfahren (TV-19), Prüfstart (TF-08) |
| QA-40 | car 4.2, 4.6 | noch nicht vollständig spezifiziert | Maße (TF-03), Zustandsfelder (TV-16), Toleranz (TV-08) |

### Rückfragen und Folgeentscheidungen

Offene Fragen (7.4). Alle sind vor der Freigabe der genannten Datei zu klären; TF-02 bis TF-06 und TF-09 bis TF-12 betreffen sichtbares oder fühlbares Verhalten.

1. **TF-01 – `product.md`:** Sollen der technische Rahmen der README und D1 bis D26 in `docs/decisions.md` eingetragen werden?
2. **TF-02 – `road.md`:** Ist `offRoad` bei exakter Berührung `true` oder `false`? Vorschlag: `false`.
3. **TF-03 – `car.md`, `road.md`:** Werden 4,50 m × 1,75 m und 3,50 m Spurbreite übernommen?
4. **TF-04 – `car.md`:** Stimmt die Lesart der Rückwärtslenkung? Bei Linkseingabe dreht die Front nach rechts, das Fahrzeug verlagert sich rückwärts zur linken Straßenseite.
5. **TF-05 – `simulation.md`:** Wirken gehaltene Tasten nach Start, Fortsetzen und Neustart sofort? Vorschlag: ja.
6. **TF-06 – `simulation.md`, `ui.md`:** Zeigt die Anzeige nach Pause und Abbruch das letzte Tempo oder 0 km/h? Vorschlag: das letzte Tempo.
7. **TF-07 – `simulation.md`:** Ist die Grenze von 10⁻⁹ m bei bloßer Berührung der Abbruchgrenze akzeptabel?
8. **TF-08 – `simulation.md`:** Darf es einen Prüfstart für QA geben?
9. **TF-09 – `ui.md`:** Ganze km/h und sichtbares Pluszeichen?
10. **TF-10 – `ui.md`:** Darf die Simulation auf zu langsamen Rechnern verlangsamt laufen?
11. **TF-11 – `ui.md`:** Darf es den lesenden Prüfzugang für QA geben?
12. **TF-12 – `ui.md`:** Meint 1280 × 720 die Fläche im Browserfenster oder den Bildschirm?

### Änderungsbedarf an bestehenden Dateien

Nur Vorschläge; keine dieser Dateien wurde geändert.

- `README.md`, Freigabetabelle: `specs/ui.md` steht dort als „noch nicht angelegt“ und braucht nach der Zusammenführung Version 0.1, Entwurf. Die übrigen vier Zeilen passen bereits.
- `docs/decisions.md`: nach Entscheidung die Einträge aus 7.7.
- `specs/product-stufe-1.1.md`: kein Änderungsbedarf.

### Testergebnisse

Keine Tests implementiert oder ausgeführt. Zur Prüfung der Formeln hat der Product Manager außerhalb des Repositorys Vergleichsrechnungen durchgeführt: 40.000 zufällige Zeitschritte nahe der Abbruchgrenze ohne übersehenen Übertritt und die Sollwerte der Prüffälle mit einem zweiten Rechenverfahren. Das sind rechnerische Belege, keine Testergebnisse der Anwendung und kein Ersatz für die Prüfung durch QA.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur im eigenen Schreibbereich geschrieben, verbindliche Dateien von `main` gelesen: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt.
4. Neue Spezifikationen als Entwurf gekennzeichnet: erfüllt.
5. Bestehende Spezifikationen unverändert: erfüllt.
6. Widersprüche, Lücken und offene Fragen dokumentiert: erfüllt.
7. Entscheidungen nur vorgeschlagen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt. Abweichung: Er wurde erst nach den fünf Entwürfen angelegt, nicht zu Sitzungsbeginn. Der Stand wurde nach jeder Datei committet.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: von `agent/product-manager` nach `main` eröffnet.

## 2027-01-02_12-36_product-manager_antworten-tf-einarbeiten

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: Entwürfe `specs/product.md`, `road.md`, `car.md`, `simulation.md`, `ui.md` (Version 0.1) in Pull Request #9; `specs/product-stufe-1.1.md` (Version 1.1, freigegeben); `main`, Commit `d10e390`. Wortlaut des Projektinhabers:

> Zusammenfassung der getroffenen Entscheidungen
>
> | Punkt | Ergebnis |
> |---|---|
> | TF-01 | D1–D26 zusätzlich in docs/decisions.md; README-Technikrahmen für Stufe 1 verbindlich |
> | TF-02 | offRoad erst bei tatsächlichem Herausragen des Fahrzeugrechtecks |
> | TF-03 | Fahrzeug- und Spurmaße als Vorschlag des Product-Managers |
> | TF-04 | Rückwärtslenkung relativ zur Fahrtrichtung |
> | TF-05 | Gehaltener Richtungswechsel nach vollständigem Abbremsen |
> | TF-06 | Geschwindigkeit bei Pause und Abbruch erhalten |
> | TF-07 | Vollständiger Nachweis der 2-m-Regel; andernfalls Forschungsmeilenstein und projektübergreifendes Learning |
> | TF-08 | Eindeutige QA-Ausgangsbedingungen |
> | TF-09 | Vorzeichenbehaftete Geschwindigkeit; Blau für negativ, Gelb für positiv |
> | TF-10 | Fester Simulationszeitschritt von 1/60 s |
> | TF-11 | QA-Agenten erhalten lesenden Zugriff, keine Entscheidungsbefugnis |
> | TF-12 | Mindestauflösung 1280 × 720 Pixel |

Der Koordinator des Projekts hat gebeten, die Antworten in die Entwürfe in Pull Request #9 einzuarbeiten.

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- Antworten mit Version 1.1 abgeglichen: kein Widerspruch.
- Alle fünf Entwürfe angepasst. Antworten sind mit `[E: TF-nn]` gekennzeichnet.
- Nachweis zur 2-Meter-Regel ergänzt: Rechenfehler hergeleitet, Verfahren für die berechnete Bahn vollständig bewiesen, Reichweite benannt (`simulation.md`, 4.5; `car.md`, 4.6).
- Ausgangsbedingungen für QA-05, QA-06, QA-08 bis QA-14, QA-20, QA-33 und QA-34 ergänzt (`simulation.md`, 7).
- Eintragstext für `docs/decisions.md` mit D1 bis D26, technischem Rahmen und neuen Entscheidungen erstellt. Er liegt in der Projektbibliothek als `docs/entscheidungen-d1-bis-d26-und-stufe-1.md`.
- Geänderte Dateien im Repository: die fünf Entwürfe und diese Berichtsdatei.

### Besprochen und entschieden

- **Entscheidung TF-01 bis TF-04, TF-06, TF-08 bis TF-12:** wie im Wortlaut, eingearbeitet.
- **Entscheidung TF-05:** Der gehaltene Richtungswechsel ist beantwortet. Die gestellte Frage nach Tasten, die beim Klick auf „Start“, „Fortsetzen“ oder „Neustart“ schon gedrückt sind, ist es nicht.
- **Entscheidung TF-07:** Verlangt ist ein vollständiger Nachweis, sonst ein Forschungsmeilenstein und ein projektübergreifendes Learning. Ob der vorgelegte Nachweis genügt, bewertet der Projektinhaber.

### Annahmen und Vorschläge

- **Annahme zur Zuständigkeit:** Die Entwürfe in einem offenen, nicht zusammengeführten Pull Request dürfen überarbeitet werden. Nach der Zusammenführung ändert sie nur der Projektinhaber. Die Version bleibt 0.1, weil sie noch nie auf `main` stand.
- **Annahme zu TF-03:** Die vorgeschlagenen Maße werden übernommen.
- **Annahme zu TF-04:** „Relativ zur Fahrtrichtung“ entspricht TV-14. Eine Linkseingabe ergibt rückwärts in Fahrtrichtung gesehen eine Rechtskurve. Die umgekehrte Lesart widerspräche 5.5, Punkt 3 der Produktspezifikation.
- **Annahme zu TF-09:** Blau und Gelb gelten für die Zahl in der Geschwindigkeitsanzeige, nicht für das Fahrzeug. Das Fahrzeug ist deshalb im Normalfall jetzt weiß statt blau.
- **Vorschläge zu TF-09:** Rundung auf ganze km/h und Weiß für 0 km/h; dazu enthält die Antwort nichts.
- **Vorschlag zu TF-10:** Auf zu langsamen Rechnern läuft die Simulation langsamer. Das folgt nicht zwingend aus der Antwort, passt aber zum festen Zeitschritt.
- **Vorschlag zu TF-12:** Die Oberfläche muss schon ab einer Fensterfläche von 1280 × 560 vollständig bedienbar sein. Damit gilt die Zusage auch auf einem Bildschirm mit 1280 × 720, auf dem Browser und Betriebssystem Platz belegen.

**Ergebnis zu TF-07.** Bewiesen ist: Für die Bahn, die die Simulation berechnet, findet das Verfahren den ersten Zeitpunkt des Übertritts auf einem Zeitraster von rund 1,6 · 10⁻⁸ s oder stellt richtig fest, dass es keinen gibt. Nicht erreichbar ist eine fehlerfreie Aussage über die gedachte, unendlich genaue Bahn, wenn deren höchster Wert weniger als 2 · 10⁻¹² m von 2,00 m entfernt ist. Der Nachweis setzt voraus, dass Sinus und Kosinus der Laufzeitumgebung ausreichend genau sind (A4); das ist je Browser zu prüfen. Der Product Manager hält den Nachweis für ausreichend, weil D28 sich auf die berechnete Bewegungstrajektorie bezieht.

**Vorsorglicher Textvorschlag, falls der Nachweis nicht genügt:**

> **Forschungsmeilenstein F1 – Nachweis an der Abbruchgrenze.** Frage: Lässt sich auch für Bahnen, die 2,00 m im Abstand von weniger als 2 · 10⁻¹² m berühren, ein fehlerfreier Abbruch nachweisen? Ansätze: Rechnen mit gesicherten Schranken (Intervallarithmetik), höhere Genauigkeit oder eine Regel für den nicht entscheidbaren Bereich. Ergebnis: Bericht mit Empfehlung. Bis dahin gilt die Rechentoleranz von 10⁻⁹ m.

> **Learning, projektübergreifend.** Eine Produktregel mit exakter Zahlengrenze braucht von Anfang an drei Angaben: auf welche berechnete Größe sie sich bezieht, wie genau gerechnet wird und welche Abweichung die Prüfung akzeptiert. Ohne diese Angaben ist „exakt“ am Computer nicht prüfbar.

Das Learning gehört in den Bericht des Assistenten und wird dort nicht vom Product Manager eingetragen.

### Offene Punkte

- TF-05 (Restfrage) und die Bewertung zu TF-07 sind offen.
- Alle fünf Dateien bleiben Entwürfe. Die Tabelle der Vorschläge und die QA-Zuordnung im vorigen Eintrag geben den Stand vor den Antworten wieder. Seitdem sind die dort unter TF-02 bis TF-04, TF-06 und TF-08 bis TF-12 genannten Festlegungen beantwortet. Kein Prüfschritt ist mehr durch eine offene Frage blockiert; ausführbar werden sie mit der Freigabe der Dateien.
- Nächster Schritt: Restfragen beantworten, `docs/decisions.md` ergänzen, Pull Request #9 prüfen und die fünf Dateien freigeben. Danach folgt der Auftrag für `docs/architecture.md`.

### Rückfragen und Folgeentscheidungen

1. **Zu klären – `simulation.md`, TF-05:** Wirkt eine Taste sofort, die beim Klick auf „Start“, „Fortsetzen“ oder „Neustart“ schon gedrückt ist? Vorschlag: ja.
2. **Zu klären – `simulation.md`, TF-07:** Genügt der Nachweis für die berechnete Bahn, oder soll der Forschungsmeilenstein angelegt werden? Vorschlag: genügt.

### Änderungsbedarf an bestehenden Dateien

Nur Vorschläge; keine dieser Dateien wurde geändert.

- `docs/decisions.md`: Eintragstext aus der Projektbibliothek am Ende anfügen.
- `README.md`: Der Abschnitt „Technischer Rahmen“ trägt den Status Vorschlag. Nach dem Eintrag in `docs/decisions.md` passt „Verbindlich für Ausbaustufe 1“.
- `README.md`, Freigabetabelle: nach Freigabe die fünf Dateien mit Version, Status und Datum eintragen.

### Testergebnisse

Keine Tests implementiert oder ausgeführt. Die neuen Ausgangslagen für QA-20 und die Zahlen der Fehlerabschätzung wurden außerhalb des Repositorys nachgerechnet.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur im eigenen Schreibbereich geschrieben: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt; seit dem vorigen Eintrag unverändert.
4. Neue Spezifikationen als Entwurf gekennzeichnet: erfüllt.
5. Bestehende Spezifikationen auf `main` unverändert: erfüllt; zu den Entwürfen siehe Annahme.
6. Widersprüche, Lücken und offene Fragen dokumentiert: erfüllt.
7. Entscheidungen nur vorgeschlagen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt. Er wurde nach der Überarbeitung angelegt, nicht zu Sitzungsbeginn.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: #9 enthält die Überarbeitung.

## 2027-01-02_12-41_product-manager_restfragen-tf-05-tf-07

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: Rückfragen 1 und 2 des vorigen Eintrags, Pull Request #9. Der Projektinhaber hat auf die Frage „Genügt dir dieser Nachweis der 2-Meter-Regel?“ gewählt:

> Ja, der Nachweis genügt

Auf die Frage „Soll eine beim Klick auf ‚Start‘ schon gehaltene Taste sofort wirken?“ hat er gewählt:

> Ja, sofort

**Abbruchgrund und nächster Schritt:** Entfällt.

### Erledigt

- TF-07 in `specs/simulation.md` und `specs/product.md` als beantwortet eingetragen, Eintragstext für `docs/decisions.md` um D40 (vorgeschlagene Nummer) ergänzt.
- TF-05 ebenso eingetragen, Eintragstext um D41 ergänzt.

### Besprochen und entschieden

- **Entscheidung TF-07:** Der Nachweis für die berechnete Bewegungsbahn genügt. Forschungsmeilenstein und Learning entfallen.
- **Entscheidung TF-05:** Eine beim Klick auf „Start“ schon gehaltene Taste wirkt sofort.

### Annahmen und Vorschläge

- Die Auswahl zu TF-05 nannte auch „Fortsetzen“ und den Start nach einem Neustart sowie den Fokusverlust. D41 gibt das so wieder.

### Offene Punkte

- Keine offenen Fragen mehr zu TF-01 bis TF-12. Technische Vorschläge ohne Kennzeichnung `[E: …]` werden mit der Freigabe der jeweiligen Datei bestätigt.
- Nächster Schritt: `docs/decisions.md` ergänzen, Pull Request #9 zusammenführen, die fünf Dateien in der README-Tabelle freigeben. Danach Auftrag für `docs/architecture.md`.

### Rückfragen und Folgeentscheidungen

Keine.

### Änderungsbedarf an bestehenden Dateien

- Wie im vorigen Eintrag; der Eintragstext für `docs/decisions.md` enthält jetzt D40 und D41.

### Testergebnisse

Keine Tests ausgeführt; reine Dokumentationsaufgabe.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur im eigenen Schreibbereich geschrieben: erfüllt.
3. `main` gemergt: erfüllt; seit dem vorigen Eintrag unverändert.
4. Neue Spezifikationen als Entwurf gekennzeichnet: erfüllt.
5. Bestehende Spezifikationen auf `main` unverändert: erfüllt.
6. Widersprüche und offene Fragen dokumentiert: erfüllt.
7. Keine Entscheidung getroffen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: #9 enthält die Änderungen.

## 2027-01-02_12-57_product-manager_nachbesserung-technische-spezifikationen

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: Pull Request #9. Tabellen und Formeln sind in Markdown übertragen.

> Arbeitsauftrag: Nachbesserung der technischen Spezifikationen
> Adressat: Product-Manager
> Projekt: DriveSim / SSM
> Branch: agent/product-manager
> Referenz: Bestehender Pull Request #9
> Status: Ergänzender Arbeitsauftrag – keine Freigabe zur Zusammenführung
>
> **1. Ziel und Ausgangslage**
>
> Die bisherige technische Ausarbeitung ist grundsätzlich weiterzuverwenden. Es sind vier gezielte Nachbesserungen erforderlich.
>
> Die bestehenden Entwürfe müssen unverändert erhalten bleiben. Die überarbeiteten Spezifikationen werden unter neuen Dateinamen angelegt.
>
> Die vier Aufgaben sind:
> 1. Fünf überarbeitete Spezifikationen unter den vereinbarten neuen Dateinamen anlegen.
> 2. Die Geschwindigkeitsanzeige mit gelber beziehungsweise blauer Hinterlegung umsetzen.
> 3. Die QA-Matrix vollständig aktualisieren und die Ausgangsbedingungen aller 40 QA-Fälle nachvollziehbar dokumentieren.
> 4. Den Nachweis der 2-Meter-Abbruchregel präzise als numerischen Nachweis einschließlich seiner anerkannten Genauigkeitsgrenze dokumentieren.
>
> **2. Aufgabe 1: Fünf neue Spezifikationsdateien anlegen**
>
> Die fünf überarbeiteten technischen Spezifikationen sind unter folgenden Dateinamen neu anzulegen:
>
> | Bestehender Entwurf | Neue Spezifikation |
> |---|---|
> | specs/product.md | specs/product-entwurf-2.md |
> | specs/road.md | specs/road-entwurf-2.md |
> | specs/car.md | specs/car-entwurf-2.md |
> | specs/simulation.md | specs/simulation-entwurf-2.md |
> | specs/ui.md | specs/ui-entwurf-2.md |
>
> Verbindliche Vorgaben:
> - Die bisherigen fünf Dateien bleiben vollständig unverändert erhalten.
> - Die neuen Dateien enthalten die überarbeiteten Fassungen.
> - Bereits erarbeitete technische Inhalte und Begründungen sollen übernommen werden.
> - Offene technische Fragen und noch nicht freigegebene Vorschläge müssen eindeutig als solche gekennzeichnet bleiben.
> - Es dürfen keine Produktentscheidungen eigenständig getroffen oder als freigegeben dargestellt werden.
>
> Die neuen Spezifikationen sind weiterhin Entwürfe und benötigen die anschließende Prüfung und Freigabe durch den Projekteigentümer.
>
> **3. Aufgabe 2: Geschwindigkeitsanzeige korrigieren**
>
> Die bisherige Umsetzung verwendet eine Änderung der Schriftfarbe. Das entspricht nicht der getroffenen Entscheidung.
>
> Die Anzeige muss stattdessen eine farbige Hinterlegung erhalten.
>
> | Fahrzustand | Geschwindigkeit | Hintergrund |
> |---|---|---|
> | Vorwärtsfahrt | Positiv | Gelb |
> | Rückwärtsfahrt | Negativ | Blau |
> | Stillstand | 0 | Keine verpflichtende farbige Hinterlegung |
>
> Weitere Vorgaben:
> - Die Hintergrundfarbe muss den jeweiligen Fahrzustand eindeutig anzeigen.
> - Die Ziffern müssen auf beiden Hintergründen gut lesbar bleiben.
> - Die Geschwindigkeit bleibt vorzeichenbehaftet: positiv für Vorwärtsfahrt, negativ für Rückwärtsfahrt.
> - Während einer Pause bleibt die zuletzt angezeigte Geschwindigkeit erhalten.
> - Beim Abbruch wird die Geschwindigkeit zum exakten Abbruchzeitpunkt angezeigt.
> - Es erfolgt kein automatisches Zurücksetzen der Anzeige auf null.
>
> Die technische Umsetzung und die relevanten Anforderungen sind in der neuen UI-Spezifikation zu dokumentieren.
>
> **4. Aufgabe 3: QA-Matrix vollständig aktualisieren**
>
> Die QA-Matrix muss sämtliche 40 vorgesehenen Testfälle enthalten:
>
> QA-01 bis QA-40.
>
> Für jeden einzelnen Testfall sind die Ausgangsbedingungen und die Durchführung so zu dokumentieren, dass ein QA-Agent den Test nachvollziehbar und reproduzierbar ausführen kann.
>
> Mindestens folgende Informationen sind je nach Relevanz aufzunehmen:
>
> | Information | Beschreibung |
> |---|---|
> | QA-ID | Eindeutige Kennung QA-01 bis QA-40 |
> | Zugehörige Anforderung | Verknüpfung mit der entsprechenden Produktanforderung oder Regel |
> | Testziel | Was soll überprüft werden? |
> | Ausgangsposition | Position des Fahrzeugs |
> | Ausrichtung | Orientierung des Fahrzeugs |
> | Geschwindigkeit | Anfangsgeschwindigkeit einschließlich Vorzeichen |
> | Tastenstatus | Welche Eingaben sind zu Beginn aktiv? |
> | Simulationszeit | Ausgangszeitpunkt beziehungsweise relevante Zeitbedingungen |
> | Simulationszustand | Beispielsweise laufend, pausiert oder abgebrochen |
> | Zufalls-Seed | Falls für den Test relevant |
> | Testdurchführung | Konkrete Eingaben und deren Reihenfolge |
> | Erwartetes Ergebnis | Beobachtbares Sollverhalten |
> | Bestehenskriterium | Eindeutige Bedingung für bestanden oder nicht bestanden |
>
> Nicht jede Information muss für jeden Testfall relevant sein. In diesem Fall ist die Angabe entsprechend als nicht relevant zu kennzeichnen.
>
> Besonders wichtig:
> - Fehlende Produktentscheidungen dürfen nicht eigenständig ergänzt oder erfunden werden.
> - Wenn eine Ausgangsbedingung aufgrund einer offenen Entscheidung noch nicht eindeutig festgelegt werden kann, muss dies ausdrücklich dokumentiert werden.
> - Die Testfälle müssen untereinander widerspruchsfrei sein.
> - Die QA-Matrix muss vollständig mit den Produktanforderungen und technischen Spezifikationen abgeglichen werden.
>
> Der Bericht muss außerdem eine nachvollziehbare Übersicht enthalten:
> - Anzahl vollständig spezifizierter Testfälle
> - Anzahl teilweise spezifizierter Testfälle
> - Anzahl noch offener Testfälle
> - Konkrete Gründe für verbleibende Lücken
>
> Die bisherige pauschale Aussage, dass 24 von 40 Testfällen nicht vollständig spezifiziert seien, reicht nicht aus. Die tatsächliche Situation muss anhand der überarbeiteten Matrix neu bewertet werden.
>
> **5. Aufgabe 4: Numerischen Nachweis der 2-Meter-Abbruchregel dokumentieren**
>
> Die technische Spezifikation muss den entwickelten numerischen Ansatz zur Erkennung der 2-Meter-Abbruchgrenze präzise dokumentieren.
>
> Ausgangspunkt ist die verbindliche Produktentscheidung:
>
> Das Fahrzeug muss die Simulation abbrechen, sobald der maximale geometrische Abstand einer seiner vier Fahrzeugecken zur jeweiligen äußeren Fahrbahngrenze mindestens 2,00 Meter erreicht:
>
> `d_{\max}(t) \geq 2{,}00\,m`
>
> Dabei gelten die bereits festgelegten geometrischen und zeitlichen Regeln:
> - Das Fahrzeug wird als Rechteck betrachtet.
> - Der geometrische Fahrzeugmittelpunkt ist der Bezugspunkt für Translation und Rotation.
> - Die Abbruchgrenze wird anhand aller vier Fahrzeugecken bestimmt.
> - Die Messung erfolgt senkrecht zur jeweiligen äußeren Fahrbahngrenze.
> - Maßgeblich ist die erste Überschreitung beziehungsweise das erste Erreichen der Abbruchgrenze innerhalb eines Simulationsschritts.
> - Der Abbruch erfolgt zum ermittelten Zeitpunkt entlang der berechneten Fahrzeugtrajektorie. Eine nachträgliche Positionskorrektur ist nicht zulässig.
>
> **5.1 Dokumentation des numerischen Verfahrens**
>
> Beschreibe nachvollziehbar:
> 1. Den verwendeten mathematischen Ansatz.
> 2. Die numerische Such- beziehungsweise Prüfstrategie.
> 3. Die verwendete zeitliche Auflösung.
> 4. Die Herleitung der angegebenen Genauigkeitsgrenze.
> 5. Den Zusammenhang zwischen zeitlicher Auflösung und räumlichem Fehler.
> 6. Die Behandlung von Rundungsfehlern.
> 7. Die Behandlung des exakten Grenzkontakts.
> 8. Die bekannten Einschränkungen und möglichen Grenzfälle.
>
> **5.2 Genauigkeitsgrenze ausdrücklich anerkennen**
>
> In der bisherigen Ausarbeitung wurden unter anderem folgende Größen genannt:
> - Zeitliche Auflösung: ungefähr `1{,}6 \times 10^{-8}` Sekunden
> - Abgeleitete räumliche Fehlergrenze: ungefähr `2 \times 10^{-12}` Meter
>
> Diese Werte müssen mathematisch und technisch eingeordnet werden.
>
> Insbesondere ist zu unterscheiden zwischen:
> - einem mathematisch exakten Nachweis,
> - einem numerischen Nachweis mit begrenzter und hergeleiteter Fehlergrenze,
> - und nicht vollständig abgesicherten Sonder- oder Grenzfällen.
>
> Es darf keine universelle Garantie behauptet werden, wenn diese durch das Verfahren nicht tatsächlich nachgewiesen wurde.
>
> Auch die Frage, ob ein exakter Grenzkontakt zwischen zwei numerischen Prüfzeitpunkten zuverlässig erkannt wird, muss ausdrücklich behandelt werden.
>
> **5.3 Umgang mit verbleibenden Unsicherheiten**
>
> Sollte ein vollständiger mathematischer Nachweis nicht möglich sein, ist das Ergebnis nicht als gescheiterte Arbeit zu bewerten.
>
> In diesem Fall muss der Bericht festhalten:
> - Welche Lösungsansätze untersucht wurden.
> - Welche Ergebnisse erzielt wurden.
> - Welche Genauigkeit nachgewiesen werden konnte.
> - Welche Einschränkungen bestehen.
> - Welche Fragen offenbleiben.
> - Warum eine vollständige Garantie mit dem untersuchten Verfahren nicht erbracht werden kann.
>
> Wichtige übergreifende Erkenntnis:
>
> Falls kein vollständiger Nachweis möglich ist, handelt es sich um einen Forschungsmeilenstein. Diese Erkenntnis muss ausdrücklich als projektübergreifendes Learning für zukünftige Projekte dokumentiert werden.
>
> Sie darf nicht als projektspezifisches DriveSim-Learning missverstanden werden.
>
> **6. Einschränkungen und Arbeitsregeln**
>
> Für diesen Auftrag gelten folgende verbindliche Einschränkungen:
> - Keine Änderungen an der README.md.
> - Keine Änderungen an docs/decisions.md.
> - Keine Änderungen an bereits freigegebenen Produktspezifikationen.
> - Keine Änderungen an bestehenden Entwurfsdateien.
> - Keine Änderungen am Simulationscode oder an Tests.
> - Keine Änderungen an Berichten anderer Agenten.
> - Keine Löschung oder Überschreibung bestehender Dateien.
> - Keine eigenständigen Produktentscheidungen.
> - Keine Zusammenführung des Pull Requests.
>
> Die Arbeit beschränkt sich auf die fünf neuen Spezifikationsdateien sowie eine Ergänzung des eigenen Arbeitsberichts.
>
> **7. Definition of Done**
>
> Der Auftrag gilt als abgeschlossen, wenn alle folgenden Bedingungen erfüllt sind:
> - [ ] Fünf neue Spezifikationsdateien mit den vereinbarten Dateinamen wurden angelegt.
> - [ ] Die fünf bisherigen Entwurfsdateien sind unverändert geblieben.
> - [ ] Die Geschwindigkeitsanzeige verwendet gelbe beziehungsweise blaue Hintergrundflächen entsprechend der Fahrtrichtung.
> - [ ] Alle 40 QA-Fälle sind einzeln dokumentiert.
> - [ ] Die Ausgangsbedingungen der QA-Fälle sind nachvollziehbar und reproduzierbar beschrieben.
> - [ ] Offene Produktentscheidungen und fehlende Voraussetzungen sind eindeutig gekennzeichnet.
> - [ ] Der numerische Nachweis der 2-Meter-Regel ist einschließlich seiner Genauigkeitsgrenze dokumentiert.
> - [ ] Nicht nachgewiesene Garantien werden ausdrücklich als solche kenntlich gemacht.
> - [ ] Ein gegebenenfalls verbleibendes Forschungsproblem wird als projektübergreifendes Learning dokumentiert.
> - [ ] Der Arbeitsbericht wurde aktualisiert.
> - [ ] Der bestehende Pull Request wurde mit den neuen Dateien und Korrekturen aktualisiert.
> - [ ] Der Pull Request bleibt offen und wird nicht eigenständig zusammengeführt.
>
> **8. Abschließender Bericht**
>
> Bitte ergänze deinen Arbeitsbericht um einen neuen, eindeutig datierten Abschnitt.
>
> Dieser muss enthalten:
> 1. Eine Übersicht aller angelegten Dateien.
> 2. Eine Bestätigung, dass die bisherigen Entwürfe unverändert geblieben sind.
> 3. Eine Beschreibung der korrigierten Geschwindigkeitsanzeige.
> 4. Eine vollständige Statusübersicht der 40 QA-Fälle.
> 5. Eine präzise Darstellung des numerischen Nachweises einschließlich seiner Grenzen.
> 6. Eine Dokumentation der gegebenenfalls gewonnenen projektübergreifenden Erkenntnisse.
> 7. Eine Auflistung aller noch offenen Punkte.
>
> Abschließende Anweisung:
>
> Nutze deine bisherige Arbeit als Grundlage und führe ausschließlich die beschriebenen Nachbesserungen durch. Vermeide eine vollständige Neuentwicklung der bereits erarbeiteten technischen Lösungen.
>
> Die Ergebnisse sind dem Projekteigentümer zur Prüfung und anschließenden Freigabe vorzulegen.

**Abbruchgrund und nächster Schritt:** Entfällt. Nächster Schritt ist die Prüfung durch den Projektinhaber.

### Erledigt

**1. Angelegte Dateien** (alle Version 0.2, ENTWURF, NICHT FREIGEGEBEN)

| Datei | Änderung gegenüber dem Vorgänger |
|---|---|
| `specs/product-entwurf-2.md` | neue QA-Matrix in Abschnitt 9, Bezug auf D1 bis D41, Grenze der Zusicherung in 6.7 |
| `specs/road-entwurf-2.md` | nur Verweise, Bezug auf Entscheidungen und Kennzeichnung unbestätigter Vorschläge |
| `specs/car-entwurf-2.md` | wie `road` |
| `specs/simulation-entwurf-2.md` | Abbruchprüfung in 4.5 nach den acht Punkten des Auftrags gegliedert und eingeordnet; Startlagen jetzt zentral in der QA-Matrix |
| `specs/ui-entwurf-2.md` | Geschwindigkeitsanzeige in 4.6 mit Hinterlegung, drei neue Fragen |

**2. Bisherige Entwürfe unverändert**

`specs/product.md`, `road.md`, `car.md`, `simulation.md` und `ui.md` sind auf dieser Branch byteweise gleich geblieben. Geprüft über die Git-Prüfsummen vor und nach der Arbeit.

**3. Korrigierte Geschwindigkeitsanzeige** (`ui-entwurf-2.md`, 4.6)

- Vorwärts gelbe, rückwärts blaue Fläche hinter der Zahl, im Stillstand keine Farbe.
- Vorschlag für die Farben: Gelb `#FFD60A` mit fast schwarzer Schrift, Blau `#1E6FD9` mit weißer Schrift. Kontrast 13,4 : 1 und 4,8 : 1.
- Zahl mit Vorzeichen. In der Pause bleibt sie stehen, beim Abbruch zeigt sie das Tempo zum Abbruchzeitpunkt. Nur ein Neustart führt zu 0.
- Dokumentiert ist die Anforderung. Programmcode gibt es noch nicht.

**4. Status der 40 QA-Fälle** (`product-entwurf-2.md`, 9)

| Stand | Anzahl | Fälle |
|---|---:|---|
| vollständig spezifiziert | 37 | alle übrigen |
| teilweise spezifiziert | 3 | QA-31, QA-35, QA-38 |
| offen | 0 | – |

Gründe für die Lücken:

- **QA-31:** Vollständig außerhalb stehendes Fahrzeug lässt sich im Browser nicht reproduzierbar herstellen: Die Oberfläche bietet keinen Prüfstart, und das Zeitfenster ist von Hand nicht gezielt zu treffen (TF-13).
- **QA-35:** Die Produktspezifikation nennt kein messbares Kriterium für „verständlich“ und nicht, wer prüft (TF-14).
- **QA-38:** Wechselnde Eingaben treffen im Browser nicht im selben Schritt ein; eine schrittgenaue Eingabe gibt es dort nicht (TF-13).

Die frühere Aussage „24 von 40“ ist damit überholt. Sie galt vor den Antworten vom 02.01.2027 und unterschied nicht nach Fällen. „Vollständig spezifiziert“ heißt: Ausgangslage, Ablauf, Sollwert und Kriterium sind festgelegt. Es heißt nicht, dass der Fall ausgeführt oder bestanden ist. Die Sollwerte beruhen auf technischen Vorschlägen, die noch freizugeben sind.

| QA-ID | Titel | Stand |
|---|---|---|
| QA-01 | Straße und Fahrzeug | vollständig |
| QA-02 | Vorwärtsfahrt mit W und ↑ | vollständig |
| QA-03 | Rückwärtsfahrt mit S und ↓ | vollständig |
| QA-04 | Lenktasten sind gleichwertig | vollständig |
| QA-05 | Bremsen mit der Leertaste | vollständig |
| QA-06 | Gegensätzliche Eingaben | vollständig |
| QA-07 | Fahren und Lenken zugleich | vollständig |
| QA-08 | Bremse hat Vorrang | vollständig |
| QA-09 | Beschleunigen vorwärts | vollständig |
| QA-10 | Beschleunigen rückwärts | vollständig |
| QA-11 | Ausrollen und Bremsen im Vergleich | vollständig |
| QA-12 | Lenken im Stillstand und vorwärts | vollständig |
| QA-13 | Lenken rückwärts | vollständig |
| QA-14 | Drehrate nach Tempo | vollständig |
| QA-15 | Fünf Minuten vorwärts | vollständig |
| QA-16 | Fünf Minuten rückwärts | vollständig |
| QA-17 | `offRoad` an Außengrenze und Markierung | vollständig |
| QA-18 | Rückkehr auf die Fahrbahn | vollständig |
| QA-19 | Steuerbar neben der Fahrbahn | vollständig |
| QA-20 | Abbruchgrenze bei 0°, 30°, 45° und 90° | vollständig |
| QA-21 | Nach dem Abbruch | vollständig |
| QA-22 | Kein Start durch Tasten | vollständig |
| QA-23 | Pause und Fortsetzen | vollständig |
| QA-24 | Neustart stellt den Ausgangszustand her | vollständig |
| QA-25 | Fokusverlust während der Fahrt | vollständig |
| QA-26 | Browser und Mindestauflösung | vollständig |
| QA-27 | Fenstergröße während der Fahrt | vollständig |
| QA-28 | Sprache und Maus | vollständig |
| QA-29 | Geschwindigkeitsanzeige | vollständig |
| QA-30 | Richtungsanzeige | vollständig |
| QA-31 | Rote Markierung beim Verlassen und Zurückkehren | teilweise |
| QA-32 | Ausgeschlossene Funktionen | vollständig |
| QA-33 | Richtungswechsel | vollständig |
| QA-34 | Zweite Fahrtaste hinzunehmen | vollständig |
| QA-35 | Tastenbelegung ist verständlich | teilweise |
| QA-36 | Fokusverlust in den übrigen Zuständen | vollständig |
| QA-37 | Anzeige stimmt mit der Simulation überein | vollständig |
| QA-38 | Unabhängig von der Bildrate | teilweise |
| QA-39 | Abbruch innerhalb eines Schritts | vollständig |
| QA-40 | Drehung um den Mittelpunkt | vollständig |

**5. Numerischer Nachweis der 2-Meter-Regel** (`simulation-entwurf-2.md`, 4.5)

Ergebnis: Ein numerischer Nachweis mit hergeleiteter Fehlergrenze liegt vor. Ein vollständiger mathematischer Nachweis für alle denkbaren Bahnen liegt nicht vor.

- **Untersuchte Ansätze:** a) Prüfung nur am Schrittende: bis rund 0,34 m zu spät und blind für kurze Übertritte. b) Zusätzliche feste Messpunkte: lassen Lücken. c) Halbierung mit Schranke für die seitliche Eckenbeschleunigung: gewählt. d) Feinere Halbierung: verkleinert den Anteil zwischen den Rasterpunkten, nicht den Rechenfehler. Intervallrechnung und Rechnen mit höherer Genauigkeit wurden nur als Ideen benannt, nicht untersucht.
- **Nachgewiesene Genauigkeit:** Jeder Übertritt von mehr als 2 · 10⁻¹² m wird je Schritt erkannt. Die Halteposition liegt höchstens 10⁻¹² m über 2,00 m.
- **Einordnung der Werte:** 1,6 · 10⁻⁸ s ist der Abstand der Rasterpunkte, keine Fehlergrenze. 2 · 10⁻¹² m ist die Höhe, ab der ein Übertritt sicher erkannt wird. Sie stammt fast ganz aus dem Rechenfehler (5 · 10⁻¹³ m); der Anteil zwischen den Rasterpunkten beträgt rund 10⁻¹⁵ m.
- **Exakter Grenzkontakt zwischen zwei Prüfzeitpunkten:** wird **nicht** zuverlässig erkannt, wenn die Ecke 2,00 m nur berührt und sofort umkehrt.
- **Weitere Einschränkungen:** gerade Straße, feste Eingabe je Schritt, angenommene Genauigkeit von Sinus und Kosinus. Keine einheitliche Schranke für den Zeitpunkt bei fast paralleler Annäherung. Keine hergeleitete Schranke für die angesammelte Abweichung ganzer Fahrten. Nachgewiesen ist das Verfahren, nicht ein Programm.
- **Warum keine vollständige Garantie möglich ist:** Liegt der höchste Wert näher an 2,00 m als der Rechenfehler, kann die Rechnung „genau erreicht“ und „knapp verfehlt“ nicht unterscheiden. Mehr Genauigkeit verkleinert diesen Bereich, beseitigt ihn aber nicht.

**Forschungsmeilenstein FM-1 – Entscheidung an einer exakten Grenze**

- **Frage:** Lässt sich für jede berechenbare Bahn sicher entscheiden, ob sie einen Grenzwert genau erreicht, auch bei bloßer Berührung?
- **Erreicht:** sichere Entscheidung außerhalb eines Bandes von 2 · 10⁻¹² m.
- **Offen:** das Band selbst. Mögliche Wege sind Intervallrechnung, höhere Rechengenauigkeit für unklare Fälle oder eine ausdrückliche Regel für unentscheidbare Fälle.
- **Bewertung:** Das Ergebnis ist ein Erkenntnisgewinn, kein gescheiterter Auftrag.

**6. Projektübergreifendes Learning**

Dieses Learning gilt für **alle zukünftigen Projekte**, in denen ein Programm einen berechneten Wert mit einer exakten Grenze vergleicht. Es ist **kein** DriveSim-spezifisches Learning; DriveSim war nur der Anlass.

- **Erkenntnis:** Eine Regel „ab genau X“ lässt sich für berechnete Werte nur bis zu einer Rechengenauigkeit garantieren. Für den Bereich unmittelbar an der Grenze gibt es mit gewöhnlichen Computerzahlen keinen vollständigen Nachweis.
- **Folge für die Planung:** Eine solche Regel braucht von Anfang an drei Angaben: welche berechnete Größe gilt, wie genau sie berechnet wird und welche Abweichung ein Test akzeptiert.
- **Folge für Berichte:** Exakter Beweis, numerischer Nachweis mit Fehlergrenze und nicht abgesicherte Grenzfälle werden getrennt benannt. Eine große Zahl bestandener Stichproben ist kein Beweis.

### Besprochen und entschieden

- Die Anzeige wird farbig hinterlegt, nicht in farbiger Schrift dargestellt (Arbeitsauftrag, Abschnitt 3).
- Neue Fassungen entstehen unter neuen Dateinamen, bestehende Entwürfe bleiben unverändert (Abschnitt 2).
- Keine eigene Produktentscheidung getroffen.

### Annahmen und Vorschläge

- Die Matrix steht in `product-entwurf-2.md`, weil sie alle Bereiche betrifft und der Auftrag keine weitere Datei vorsieht.
- Zwei Prüfebenen: genaue Zahlen direkt an der Simulation, Anzeige und Bedienung im Browser (TV-31).
- Farbtöne, Schriftgröße und Rundung sind Vorschläge (TV-27).
- FM-1 hält die Umsetzung der Stufe 1 nach meinem Verständnis nicht auf. Das bestätigt der Projektinhaber.

### Offene Punkte

1. **TF-13:** Ausgangslage und schrittgenaue Eingaben für QA im Browser? Betrifft QA-31 und QA-38.
2. **TF-14:** Messbares Kriterium für „verständlich“ in QA-35?
3. **TF-15:** Anzeige unter 0,5 km/h bei rollendem Fahrzeug. Betrifft keinen QA-Fall.
4. Wortlaut von D37 und D40 (siehe Änderungsbedarf).
5. Freigabe der fünf Dateien. Dabei festlegen, ob die neuen Dateinamen gelten; README und `docs/decisions.md` nennen die bisherigen.
6. Forschungsmeilenstein FM-1.
7. Genauigkeit von Sinus und Kosinus je unterstütztem Browser prüfen, sobald es ein Programm gibt.
8. `docs/architecture.md` ist noch leer und braucht einen eigenen Auftrag.

### Rückfragen und Folgeentscheidungen

- TF-13 bis TF-15 sowie D40, siehe oben.

### Änderungsbedarf an bestehenden Dateien

Keine dieser Änderungen wurde vorgenommen.

**`docs/decisions.md`, D37, Spalte mit der Entscheidung.** Der Eintrag nennt nur „blau“ und „gelb“ und lässt offen, ob Schrift oder Hintergrund gemeint ist. Vorschlag:

> Die Geschwindigkeit wird mit Vorzeichen angezeigt. Die Anzeige ist bei positiven Werten gelb und bei negativen Werten blau hinterlegt. Im Stillstand ist keine farbige Hinterlegung vorgeschrieben.

**`docs/decisions.md`, D40, Spalte mit der Entscheidung.** Der zweite Satz „Ein Forschungsmeilenstein entfällt“ widerspricht Abschnitt 5.3 des neuen Auftrags. Vorschlag:

> Der numerische Nachweis mit hergeleiteter Fehlergrenze für die berechnete Bewegungsbahn genügt für Ausbaustufe 1. Die offene Frage zum exakten Grenzkontakt ist Forschungsmeilenstein FM-1 und ein projektübergreifendes Learning. Sie hält die Umsetzung nicht auf.

**Verweise.** D31 bis D41 und die README nennen `specs/product.md`, `road.md`, `car.md`, `simulation.md` und `ui.md`. Werden die neuen Dateien freigegeben, sind Verweise oder Dateinamen anzugleichen.

### Testergebnisse

Keine Produkttests ausgeführt, weil es noch keine Anwendung gibt. Geprüft wurden die Dokumente:

- Abgleich per Skript: 40 QA-Fälle, 26 Anforderungen und D1 bis D41 sind abgedeckt, Querverweise und Tabellen stimmen. Die Zuordnung der Anforderungen entspricht der Produktspezifikation, 8.2.
- Sollwerte mit einem Rechenmodell außerhalb des Repositorys berechnet. Die Bahnen mit Lenkung (QA-07, QA-12, QA-13, QA-17 bis QA-19, QA-24, QA-38) wurden mit einem zweiten Rechenverfahren auf sechs Nachkommastellen bestätigt, die Werte aus QA-33 und QA-34 von Hand nachgerechnet.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur fünf neue Dateien und dieser Bericht geändert: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt (Stand `31bb595`).
4. Neue Spezifikationen als Entwurf gekennzeichnet: erfüllt.
5. Bestehende Entwürfe und freigegebene Spezifikationen unverändert: erfüllt.
6. Widersprüche und offene Fragen dokumentiert: erfüllt.
7. Keine Produktentscheidung getroffen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht zu Sitzungsbeginn angelegt, vollständig und committet: erfüllt.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: #9 enthält die Änderungen, bleibt offen und wurde nicht zusammengeführt.

## 2027-01-02_13-21_product-manager_entscheidungen-tf-13-bis-tf-15

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: Rückfragen TF-13 bis TF-15 des vorigen Eintrags, Pull Request #9.

> Danke für die Rückfragen. Hier sind meine Entscheidungen:
> 1. Schrittgenaue Vorgabe von Startlage und Eingaben im Browser
> Nein. Der Browser muss QA keine schrittgenaue Vorgabe von Startlage und Eingaben ermöglichen. Die betroffenen Aspekte von QA-31 und QA-38 werden direkt an der Simulation geprüft.
> Die Ausgangsbedingungen der QA-Fälle müssen trotzdem vollständig und nachvollziehbar dokumentiert sein. Eine geeignete technische Test-Schnittstelle kann zur Herstellung dieser Bedingungen verwendet werden.
> 2. Verständlichkeit der Tastenbelegung bei QA-35
> Das Kriterium wird objektiviert. Maßgeblich ist die vollständige Sichtbarkeit des festgelegten Textes zur Tastenbelegung.
> Konkret: Der vollständige Text muss bei der Mindestauflösung von 1280 × 720 Pixeln sichtbar sein und darf weder abgeschnitten noch verdeckt werden. Eine subjektive Bewertung der Verständlichkeit ist nicht erforderlich.
> 3. Farbige Hinterlegung bei angezeigten 0 km/h
> Ja. Die farbige Hinterlegung richtet sich nach der tatsächlichen Geschwindigkeit, nicht nach dem gerundeten Anzeigewert.
> Es gilt:
>
> * Positive tatsächliche Geschwindigkeit: gelbe Hinterlegung.
> * Negative tatsächliche Geschwindigkeit: blaue Hinterlegung.
> * Tatsächlicher Stillstand: keine verpflichtende farbige Hinterlegung.
>
> Daher darf beispielsweise `0 km/h` angezeigt werden, während das Fahrzeug noch langsam rollt. In diesem Fall bleibt die entsprechende gelbe oder blaue Hinterlegung bestehen.
> Bitte arbeite diese drei Entscheidungen in den betreffenden Entwürfen und QA-Fällen ein. Bestehende freigegebene Spezifikationen und Entscheidungen bleiben unverändert. Dokumentiere notwendige Änderungen als neue Entwurfsstände und weise die betroffenen Stellen nachvollziehbar aus.
>
> D37 und D40 habe ich ebenfalls überarbeitet.

**Abbruchgrund und nächster Schritt:** Entfällt. Nächster Schritt ist die Prüfung durch den Projektinhaber.

### Erledigt

Drei neue Entwurfsstände angelegt (Version 0.3, NICHT FREIGEGEBEN). Jede Datei beginnt mit einer Tabelle „Änderungen gegenüber Version 0.2“.

| Datei | Betroffene Stellen |
|---|---|
| `specs/product-entwurf-3.md` | 2, 3, 8, 9.1, 9.2 (QA-29, QA-31, QA-35, QA-38), 9.4 |
| `specs/simulation-entwurf-3.md` | 4.8, 8 |
| `specs/ui-entwurf-3.md` | 4.1, 4.6, 4.9, 8 |

**Maßgebliche Entwürfe ab jetzt:** `product-entwurf-3.md`, `road-entwurf-2.md`, `car-entwurf-2.md`, `simulation-entwurf-3.md`, `ui-entwurf-3.md`. `road` und `car` sind nicht betroffen. Alle älteren Entwürfe sind byteweise unverändert.

**Stand der QA-Fälle:** 40 vollständig spezifiziert, 0 teilweise, 0 offen. QA-31, QA-35 und QA-38 sind durch die Entscheidungen vollständig geworden. Freigabe der Entwürfe und Anwendung fehlen weiterhin; ausgeführt wurde kein Fall.

**Abgleich mit `docs/decisions.md`** (Stand `7fd5c4e`):

| Eintrag | Ergebnis |
|---|---|
| D37 | stimmt mit `ui-entwurf-3.md`, 4.6 überein |
| D40 | stimmt mit `simulation-entwurf-3.md`, 4.5 und 8 überein |
| D41 | **Abweichung:** Die Spalte mit der Frage nennt jetzt TF-13. Der Inhalt gehört zu TF-05, wie zuvor eingetragen. TF-13 ist die Frage zur Startlage im Browser. |

### Besprochen und entschieden

Entscheidungen des Projektinhabers:

- **TF-13:** Keine schrittgenaue Vorgabe von Startlage und Eingaben im Browser. Die betroffenen Teile von QA-31 und QA-38 werden an der Simulation geprüft. Eine technische Test-Schnittstelle ist zulässig.
- **TF-14:** QA-35 prüft, ob der festgelegte Text bei 1280 × 720 vollständig sichtbar ist, weder abgeschnitten noch verdeckt.
- **TF-15:** Die Hinterlegung richtet sich nach der tatsächlichen Geschwindigkeit.

### Annahmen und Vorschläge

- „Neue Entwurfsstände“ heißt: eine neue Datei nur für tatsächlich betroffene Spezifikationen.
- Die technische Test-Schnittstelle ist der Prüfstart beim direkten Aufruf der Simulation (TV-22).
- QA-35 prüft die Sichtbarkeit in allen vier Zuständen, weil Meldungen den Text verdecken könnten.
- QA-29 wurde um zwei Abläufe für langsames Rollen ergänzt, damit TF-15 geprüft wird.

### Offene Punkte

1. Freigabe der fünf maßgeblichen Entwürfe und Umgang mit den Dateinamen.
2. Korrektur in D41 und Eintrag der drei neuen Entscheidungen (siehe Änderungsbedarf).
3. Forschungsmeilenstein FM-1.
4. Genauigkeit von Sinus und Kosinus je Browser prüfen, sobald es ein Programm gibt.
5. Auftrag für `docs/architecture.md`.

### Rückfragen und Folgeentscheidungen

Keine neuen Fragen.

### Änderungsbedarf an bestehenden Dateien

Nicht vorgenommen. Vorschläge für `docs/decisions.md`:

- D41, Spalte mit der Frage: `TF-05` statt `TF-13`.
- Neue Zeilen; die Nummern sind Vorschläge:

```text
| D42 | TF-13 | Startlage und Eingaben im Browser | Der Browser muss QA keine schrittgenaue Vorgabe von Startlage und Eingaben ermöglichen. Die betroffenen Aspekte von QA-31 und QA-38 werden direkt an der Simulation geprüft. Eine technische Test-Schnittstelle darf die Ausgangsbedingungen herstellen. | `specs/simulation-entwurf-3.md`, 4.8; `specs/ui-entwurf-3.md`, 4.9 |
| D43 | TF-14 | Kriterium für QA-35 | Maßgeblich ist, dass der festgelegte Text zur Tastenbelegung bei 1280 × 720 Pixeln vollständig sichtbar und weder abgeschnitten noch verdeckt ist. Die Verständlichkeit wird nicht subjektiv bewertet. | `specs/ui-entwurf-3.md`, 4.1 |
| D44 | TF-15 | Hinterlegung bei angezeigten 0 km/h | Die farbige Hinterlegung richtet sich nach der tatsächlichen Geschwindigkeit, nicht nach dem gerundeten Anzeigewert. Im tatsächlichen Stillstand ist keine Hinterlegung vorgeschrieben. | `specs/ui-entwurf-3.md`, 4.6 |
```

- D31 bis D41 nennen weiter die Dateinamen der Version 0.1. Bei der Freigabe angleichen.

### Testergebnisse

Keine Produkttests, weil es keine Anwendung gibt. Der Abgleich per Skript (40 QA-Fälle, 26 Anforderungen, D1 bis D41, Querverweise, Tabellen) ergab keine Lücke. Die Sollwerte sind unverändert.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur drei neue Dateien und dieser Bericht geändert: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt (Stand `7fd5c4e`).
4. Neue Spezifikationen als Entwurf gekennzeichnet: erfüllt.
5. Bestehende Entwürfe, freigegebene Spezifikationen und Entscheidungen unverändert: erfüllt.
6. Abweichungen dokumentiert: erfüllt (D41).
7. Keine Produktentscheidung getroffen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht zu Sitzungsbeginn angelegt, vollständig und committet: erfüllt.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: #9 enthält die Änderungen, bleibt offen.

## 2027-01-02_13-33_product-manager_pruefung-decisions-tf-zuordnung

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: `docs/decisions.md` auf `main`, Stand `1c9bfa9`; Pull Request #9. Tabelle in Markdown übertragen.

> Prüfe Decisions.md auf der Main. Hier haben wir aktuell Herausforderungen. Das ist mein Vorschlag:
>
> Meine empfohlene Zuordnung
>
> | Kennung | Eindeutiger Sachverhalt | Entscheidung |
> |---|---|---|
> | TF-05 | Gehaltener Richtungswechsel | D34 |
> | TF-07 | Numerischer Nachweis der 2-Meter-Regel | D40 |
> | TF-13 | Gehaltene Tasten beim Start und Fortsetzen | D41 |
> | TF-14 | Prüfstart ausschließlich an der Simulation, nicht im Browser | D42 |
> | TF-15 | Objektives Sichtbarkeitskriterium für QA-35 | D43 |
> | TF-16 | Farbige Hinterlegung bei gerundet 0 km/h richtet sich nach tatsächlicher Geschwindigkeit | D44 |

**Abbruchgrund und nächster Schritt:** Entfällt. Der Projektinhaber passt `docs/decisions.md` an. Danach können die Entwürfe angeglichen werden.

### Erledigt

**Prüfung von `docs/decisions.md`**

| Prüfpunkt | Ergebnis |
|---|---|
| D1 bis D44 | alle vorhanden, keine doppelt |
| Tabellen | keine kaputte Zeile, Spaltenzahl überall gleich |
| TF-Kennungen | **TF-13 doppelt** (D41 und D42). TF-01 und TF-12 stehen ohne eigene Nummer im Text, alle übrigen genau einmal |
| Einleitungssatz | veraltet: nennt nur D31 bis D41 |
| Dateiverweise D31 bis D41 | zeigen auf die Entwürfe der Version 0.1. Bei D37 und D40 widersprechen diese Dateien der heutigen Fassung der Entscheidung |
| Dateiverweise D42 bis D44 | richtig, aber erst nach dem Zusammenführen von Pull Request #9 auf `main` vorhanden |
| D36 | die Ausgangsbedingungen stehen inzwischen in `product-entwurf-3.md`, 9 |
| D39 | „lesender Zugriff“ gilt für den Browser; D42 erlaubt daneben eine Test-Schnittstelle an der Simulation. Kein Widerspruch, wenn D39 so gelesen wird |

**Prüfung des Vorschlags:** widerspruchsfrei. Jede Kennung steht für genau einen Sachverhalt. TF-05 umfasste ursprünglich zwei Sachverhalte; der Vorschlag trennt sie.

**Korrektur:** Im vorigen Eintrag habe ich TF-13 bei D41 als Fehler gemeldet und TF-05 empfohlen. Nach dem Vorschlag ist TF-13 dort richtig. Die Dopplung entstand durch meine Vorlage für D42, die ebenfalls TF-13 nannte.

**Anpassungsbedarf in den maßgeblichen Entwürfen** (nicht geändert):

| Datei | Bisher | Künftig | Stellen |
|---|---|---|---|
| `simulation-entwurf-3.md` | TF-05 | TF-13 | 4.3 (TV-17); in 8 den zweiten Teil von TF-05 abtrennen |
| `simulation-entwurf-3.md` | TF-13 | TF-14 | Änderungstabelle, 4.8, 8 |
| `product-entwurf-3.md` | TF-05 | TF-13 | 9.1 (Abbruchfahrt) |
| `product-entwurf-3.md` | TF-13 | TF-14 | Änderungstabelle, 9.1, QA-31, QA-38 |
| `product-entwurf-3.md` | TF-14 | TF-15 | Änderungstabelle, QA-35 |
| `product-entwurf-3.md` | TF-15 | TF-16 | Änderungstabelle |
| `product-entwurf-3.md` | TF-13 bis TF-15 | TF-13 bis TF-16 | 2, 3, 8; dort auch „noch nicht eingetragen“ streichen |
| `ui-entwurf-3.md` | TF-13 | TF-14 | Änderungstabelle, 4.9, 8 |
| `ui-entwurf-3.md` | TF-14 | TF-15 | Änderungstabelle, 4.1, 8 |
| `ui-entwurf-3.md` | TF-15 | TF-16 | Änderungstabelle, 4.6, 8 |
| `car-entwurf-2.md` | TF-05 | TF-05 | 4.3, bereits richtig |
| `road-entwurf-2.md` | – | – | nicht betroffen |

Inhaltlich ändert sich nichts. Frühere Einträge dieses Berichts und ältere Entwürfe behalten die damaligen Nummern. Für sie gilt: altes TF-13 ist neu TF-14, altes TF-14 ist neu TF-15, altes TF-15 ist neu TF-16, und TF-05 zu gehaltenen Tasten beim Start ist neu TF-13.

### Besprochen und entschieden

Die Zuordnung ist ein Vorschlag des Projektinhabers. Gültig wird sie mit dem Eintrag in `docs/decisions.md`.

### Annahmen und Vorschläge

- Die Spalte „Spezifikation“ nennt künftig keine Dateinamen, damit sie nicht mit jedem Entwurfsstand veraltet.
- Der Titel von D42 nennt neben dem Prüfstart auch die schrittgenauen Eingaben, weil die Entscheidung beides regelt.

### Offene Punkte

1. `docs/decisions.md` anpassen (Projektinhaber).
2. Danach drei neue Entwurfsstände mit den neuen Nummern anlegen, sobald beauftragt.
3. Die offenen Punkte 1 und 3 bis 5 des vorigen Eintrags bestehen weiter.

### Rückfragen und Folgeentscheidungen

- Sollen `product`, `simulation` und `ui` mit den neuen Nummern als `-entwurf-4.md` angelegt werden?

### Änderungsbedarf an bestehenden Dateien

`docs/decisions.md`: den Abschnitt „Entscheidungen zu den technischen Spezifikationen der Ausbaustufe 1“ bis vor „Entscheidungen zur 2-Meter-Abbruchgrenze“ durch diesen Text ersetzen. Die Entscheidungstexte selbst sind unverändert:

```text
# Entscheidungen zu den technischen Spezifikationen der Ausbaustufe 1

Der Projektinhaber hat diese Entscheidungen am 02.01.2027 getroffen. Status aller Einträge: beschlossen. Jede Frage (TF) gehört zu genau einer Entscheidung.

Die letzte Spalte nennt die technische Spezifikation und den Abschnitt ohne Dateinamen. Es gilt jeweils die freigegebene Fassung, vor der Freigabe der neueste Entwurf.

| ID | Frage | Titel | Entscheidung | Spezifikation |
|---|---|---|---|---|
| D31 | TF-02 | Berührung der Außengrenze | `offRoad` gilt erst bei tatsächlichem Herausragen des Fahrzeugrechtecks. Eine bloße Berührung genügt nicht. | Straße, 4.3 |
| D32 | TF-03 | Maße | Es gelten die Werte aus dem Vorschlag des Product Managers: Fahrzeug 4,50 m × 1,75 m, jede Spur 3,50 m breit. | Fahrzeug, 4.1; Straße, 4.1 |
| D33 | TF-04 | Rückwärtslenkung | Die Rückwärtslenkung ist relativ zur Fahrtrichtung zu verstehen. Eine Linkseingabe ergibt in Fahrtrichtung gesehen eine Rechtskurve, eine Rechtseingabe eine Linkskurve. | Fahrzeug, 4.5 |
| D34 | TF-05 | Gehaltener Richtungswechsel | Bleibt die Gegenrichtung gedrückt, beschleunigt das Fahrzeug nach vollständigem Abbremsen in die neue Richtung. | Fahrzeug, 4.3 |
| D35 | TF-06 | Tempo bei Pause und Abbruch | Die Geschwindigkeit bleibt bei Pause und Abbruch erhalten. | Simulation, 4.7 |
| D36 | TF-08 | Ausgangsbedingungen für QA | QA prüft mit eindeutigen Ausgangsbedingungen. | Simulation, 4.8; Übergreifende Grundlagen, 9 |
| D37 | TF-09 | Geschwindigkeitsanzeige | Die Geschwindigkeit wird mit Vorzeichen angezeigt. Die Anzeige ist bei positiven Werten gelb und bei negativen Werten blau hinterlegt. Im Stillstand ist keine farbige Hinterlegung vorgeschrieben. | Oberfläche, 4.6 |
| D38 | TF-10 | Zeitschritt | Die Simulation rechnet mit einem festen Zeitschritt von 1/60 Sekunde. | Übergreifende Grundlagen, 6.3 |
| D39 | TF-11 | Zugriff für QA | QA-Agenten erhalten lesenden Zugriff und keine Entscheidungsbefugnis. | Oberfläche, 4.9 |
| D40 | TF-07 | Numerischer Nachweis der 2-Meter-Regel | Der numerische Nachweis mit hergeleiteter Fehlergrenze für die berechnete Bewegungsbahn genügt für Ausbaustufe 1. Die offene Frage zum exakten Grenzkontakt ist Forschungsmeilenstein FM-1 und ein projektübergreifendes Learning. Sie hält die Umsetzung nicht auf. | Simulation, 4.5 |
| D41 | TF-13 | Gehaltene Tasten beim Start und Fortsetzen | Eine beim Klick auf „Start“ schon gehaltene Taste wirkt sofort. Das gilt ebenso bei „Fortsetzen“ und beim Start nach einem Neustart. Nach einem Fokusverlust muss neu gedrückt werden. | Simulation, 4.3 |
| D42 | TF-14 | Prüfstart und schrittgenaue Eingaben nur an der Simulation, nicht im Browser | Der Browser muss QA keine schrittgenaue Vorgabe von Startlage und Eingaben ermöglichen. Die betroffenen Aspekte von QA-31 und QA-38 werden direkt an der Simulation geprüft. Eine technische Test-Schnittstelle darf die Ausgangsbedingungen herstellen. | Simulation, 4.8; Oberfläche, 4.9 |
| D43 | TF-15 | Objektives Sichtbarkeitskriterium für QA-35 | Maßgeblich ist, dass der festgelegte Text zur Tastenbelegung bei 1280 × 720 Pixeln vollständig sichtbar und weder abgeschnitten noch verdeckt ist. Die Verständlichkeit wird nicht subjektiv bewertet. | Oberfläche, 4.1 |
| D44 | TF-16 | Farbige Hinterlegung bei gerundet 0 km/h | Die farbige Hinterlegung richtet sich nach der tatsächlichen Geschwindigkeit, nicht nach dem gerundeten Anzeigewert. Im tatsächlichen Stillstand ist keine Hinterlegung vorgeschrieben. | Oberfläche, 4.6 |

TF-01 ist im Abschnitt „Technischer Rahmen für Ausbaustufe 1“ beantwortet. TF-12 bestätigt die Mindestauflösung aus D11 und braucht keinen eigenen Eintrag.

Die Kennungen TF-13 bis TF-16 gelten in dieser Zuordnung. Ältere Entwürfe und Berichte nennen D41 noch TF-05, D42 TF-13, D43 TF-14 und D44 TF-15.
```

### Testergebnisse

Keine Produkttests. `docs/decisions.md` wurde per Skript auf Kennungen, Spaltenzahl und vorhandene Dateien geprüft.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur dieser Bericht geändert: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt (Stand `1c9bfa9`).
4. Neue Spezifikationen: keine angelegt.
5. Bestehende Spezifikationen und Entscheidungen unverändert: erfüllt.
6. Widersprüche dokumentiert: erfüllt.
7. Keine Produktentscheidung getroffen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt. Er wurde nach der Prüfung angelegt, nicht zu Sitzungsbeginn.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: #9 enthält diesen Eintrag.

## 2027-01-02_13-35_product-manager_entwuerfe-neue-tf-nummern

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: voriger Eintrag, Pull Request #9. Auftrag des Koordinators, **nicht** des Projektinhabers:

> Bitte setze deine Empfehlung jetzt um und warte nicht auf das Einfügen in docs/decisions.md: Lege die drei Entwürfe mit Hervys Nummern als -entwurf-4.md in PR 9 an, ohne inhaltliche Änderungen. Alle bisherigen Entwürfe bleiben unverändert, und der PR bleibt offen. Das ist meine Entscheidung als Koordinator, weil die Zuordnung Hervys eigener Vorschlag ist und der Schritt sich leicht zurücknehmen lässt.

**Abbruchgrund und nächster Schritt:** Entfällt. Nächster Schritt ist die Prüfung durch den Projektinhaber.

### Erledigt

- `specs/product-entwurf-4.md`, `specs/simulation-entwurf-4.md` und `specs/ui-entwurf-4.md` angelegt (Version 0.4, NICHT FREIGEGEBEN). Geändert sind nur TF-Nummern, Verweise und Angaben zum Entwurfsstand. `product-entwurf-4.md`, Abschnitt 3 stellt frühere und jetzige Nummern gegenüber.
- **Maßgebliche Entwürfe:** `product-entwurf-4.md`, `road-entwurf-2.md`, `car-entwurf-2.md`, `simulation-entwurf-4.md`, `ui-entwurf-4.md`.

### Besprochen und entschieden

Keine neue Entscheidung des Projektinhabers.

### Annahmen und Vorschläge

- Die Zuordnung ist der Vorschlag des Projektinhabers vom 02.01.2027. Weicht sein Eintrag in `docs/decisions.md` davon ab, sind die drei Dateien anzupassen.

### Offene Punkte

1. `docs/decisions.md` mit dem Text aus dem vorigen Eintrag anpassen (Projektinhaber).
2. Freigabe der fünf maßgeblichen Entwürfe und Umgang mit den Dateinamen.
3. Forschungsmeilenstein FM-1, Prüfung von Sinus und Kosinus je Browser, Auftrag für `docs/architecture.md`.

### Rückfragen und Folgeentscheidungen

Keine.

### Änderungsbedarf an bestehenden Dateien

Wie im vorigen Eintrag.

### Testergebnisse

Keine Produkttests. Ein Textvergleich der Versionen 0.3 und 0.4 ohne TF-Nummern und Dateistände zeigt nur die genannten Angaben. Regeln, Werte und die 40 QA-Fälle sind gleich. Der Abgleich der Verweise, Kennungen und Tabellen ergab keine Lücke.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur drei neue Dateien und dieser Bericht geändert: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt (Stand `1c9bfa9`, unverändert).
4. Neue Spezifikationen als Entwurf gekennzeichnet: erfüllt.
5. Bestehende Entwürfe, Spezifikationen und Entscheidungen unverändert: erfüllt.
6. Widersprüche dokumentiert: erfüllt.
7. Keine Produktentscheidung getroffen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt. Er wurde nach dem Anlegen der Dateien geschrieben, nicht zu Sitzungsbeginn.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: #9 enthält die Änderungen, bleibt offen.

## 2027-01-02_13-50_product-manager_letzte-korrekturen-spezifikationen

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: Pull Request #9.

> # Arbeitsauftrag: Letzte Korrekturen an den technischen Spezifikationsentwürfen
>
> **Adressat:** Product Manager  
> **Projekt:** DriveSim / SSM  
> **Branch:** `agent/product-manager`  
> **Ausgangsbasis:** Die fünf aktuellen Spezifikationsentwürfe auf der Branch des Product-Managers sowie `docs/decisions.md` auf `main`.
>
> ## 1. Ziel und Ausgangslage
>
> Die fünf technischen Spezifikationsentwürfe wurden geprüft. Sie sind weitgehend vollständig und inhaltlich abgestimmt, weisen jedoch noch einige letzte Mängel auf.
>
> Der Auftrag dient ausschließlich der Behebung dieser Mängel und der anschließenden Vorbereitung der fünf Spezifikationen zur Freigabe.
>
> Die folgenden Dateien sind die maßgeblichen Arbeitsdateien:
>
> - `specs/product-entwurf-4.md`
> - `specs/simulation-entwurf-4.md`
> - `specs/ui-entwurf-4.md`
> - `specs/road-entwurf-2.md`
> - `specs/car-entwurf-2.md`
>
> Die fünf bisherigen Entwürfe sind unverändert zu erhalten, sofern keine ausdrückliche Änderung beauftragt wird.
>
> ## 2. Verbindliche Grundlage
>
> Vor Beginn der Arbeiten ist der aktuelle Stand von `main` zu integrieren.
>
> Insbesondere ist `docs/decisions.md` auf `main` mit den Entscheidungen D1 bis D44 maßgeblich.
>
> Die Zuordnung der technischen Fragen lautet:
>
> | Technische Frage | Entscheidung |
> |---|---|
> | TF-05 | D34 |
> | TF-07 | D40 |
> | TF-13 | D41 |
> | TF-14 | D42 |
> | TF-15 | D43 |
> | TF-16 | D44 |
>
> Diese Zuordnung darf nicht verändert oder für andere Sachverhalte wiederverwendet werden.
>
> Alle bereits vom Projektinhaber getroffenen Produktentscheidungen bleiben unverändert. Der Product Manager darf keine neuen Produktentscheidungen treffen.
>
> ## 3. Aufgabe 1: UI-Mindestauflösung korrigieren
>
> Die verbindliche Mindestauflösung beträgt **1280 × 720 Pixel** (TF-12).
>
> Kleinere Fenstergrößen müssen nicht unterstützt werden.
>
> Daher sind folgende Stellen in `ui-entwurf-4.md` zu korrigieren:
>
> - Abschnitt 4.3
> - Abschnitt 7
> - sämtliche weiteren Stellen, an denen eine vollständige Nutzbarkeit bei 1280 × 560 Pixeln gefordert wird.
>
> Die zusätzliche Anforderung für 1280 × 560 Pixel ist ersatzlos zu entfernen.
>
> Auch die QA-Fälle sind entsprechend anzupassen:
>
> - **QA-26:** Den zusätzlichen Test bei 1280 × 560 Pixeln entfernen.
> - **QA-27:** Die Größenänderung auf 1280 × 560 Pixeln entfernen beziehungsweise durch eine Prüfung ersetzen, die innerhalb der verbindlichen Mindestauflösung bleibt.
>
> Die übrigen Prüfinhalte dieser QA-Fälle sind zu erhalten, soweit sie weiterhin sinnvoll sind.
>
> Die Anforderungen an die vollständige Sichtbarkeit der Tastenbelegung bei 1280 × 720 Pixeln (TF-15) bleiben unverändert bestehen.
>
> ## 4. Aufgabe 2: Veralteten Hinweis in der Produktspezifikation korrigieren
>
> In `product-entwurf-4.md` enthält Abschnitt 3 noch einen Hinweis, wonach der Projektinhaber die Zuordnung von TF-13 bis TF-16 in `docs/decisions.md` übertragen müsse.
>
> Diese Übertragung ist bereits erfolgt.
>
> Der veraltete Hinweis ist daher zu entfernen oder durch eine sachlich korrekte Formulierung zu ersetzen.
>
> Die darunterstehende Zuordnungstabelle ist auf Konsistenz mit `docs/decisions.md` zu prüfen.
>
> Es dürfen keine bereits festgelegten Zuordnungen verändert werden.
>
> ## 5. Aufgabe 3: Numerische Toleranz der 2-Meter-Abbruchregel präzisieren
>
> Der Projektinhaber hat folgende Entscheidung getroffen:
>
> **Die mögliche vorzeitige Abbruchauslösung innerhalb der vom Simulations-Agenten hergeleiteten numerischen Fehlertoleranz wird akzeptiert.**
>
> Diese Akzeptanz gilt unter folgenden Bedingungen:
>
> 1. Die maximale vorzeitige Abweichung muss mathematisch beziehungsweise numerisch nachvollziehbar hergeleitet sein.
> 2. Es muss dokumentiert werden, auf welche Voraussetzungen und Grenzen sich der Nachweis stützt.
> 3. Es muss nachvollziehbar sein, dass die tatsächliche Abweichung die hergeleitete Grenze nicht überschreitet.
> 4. Die QA muss geeignete Prüfungen enthalten, mit denen die Einhaltung der Grenze überprüft wird.
> 5. Die vorzeitige Auslösung muss ausdrücklich von der weiterhin offenen Forschungsfrage der exakten Grenzberührung unterschieden werden.
>
> Die vom Simulations-Agenten angegebene Größenordnung von bis zu \(5 \cdot 10^{-13}\,\mathrm{m}\) unterhalb der tatsächlichen 2-Meter-Grenze ist dabei als zu prüfende und zu dokumentierende technische Aussage zu behandeln. Sie darf nicht ungeprüft als bewiesene obere Schranke übernommen werden.
>
> **Wichtige Abgrenzung:**
>
> - D30 bleibt unverändert: Abbruch bei \(d_{\max}(t) \geq 2{,}00\,\mathrm{m}\).
> - Die numerische Toleranz ist eine akzeptierte technische Einschränkung der Umsetzung und keine Änderung der Produktregel.
> - Die exakte Grenzberührung bleibt als Forschungsproblem gemäß D40 beziehungsweise FM-1 dokumentiert.
> - Die Akzeptanz der vorzeitigen Auslösung bedeutet nicht, dass beliebige numerische Abweichungen zulässig sind.
>
> Der Simulationsentwurf muss diese Abgrenzung eindeutig enthalten.
>
> Die bestehende Forschungsdokumentation ist entsprechend zu ergänzen, falls dies zur vollständigen Nachvollziehbarkeit erforderlich ist.
>
> ## 6. Aufgabe 4: Vollständige Konsistenzprüfung
>
> Nach den Korrekturen sind alle fünf Spezifikationen erneut gemeinsam zu prüfen.
>
> Insbesondere:
>
> - Stimmen alle Verweise auf D1 bis D44 mit `docs/decisions.md` überein?
> - Sind TF-13 bis TF-16 überall richtig zugeordnet?
> - Sind die Anforderungen an 1280 × 720 Pixel durchgängig konsistent?
> - Sind die QA-Fälle weiterhin vollständig und widerspruchsfrei?
> - Sind alle 40 QA-Fälle mit nachvollziehbaren Ausgangsbedingungen dokumentiert?
> - Stimmen Produkt-, Simulations-, UI-, Straßen- und Fahrzeugspezifikation untereinander überein?
> - Sind technische Vorschläge klar von verbindlichen Projektentscheidungen unterscheidbar?
> - Gibt es veraltete Verweise auf frühere Entwurfsfassungen, die zu Missverständnissen führen könnten?
>
> Die bereits abgestimmten Inhalte dürfen nicht unnötig umformuliert oder verändert werden.
>
> ## 7. Erlaubte Änderungen
>
> Der Product Manager darf:
>
> - die fünf genannten Spezifikationsentwürfe korrigieren;
> - erforderliche QA-Fälle anpassen;
> - die Dokumentation zur numerischen Toleranz ergänzen;
> - notwendige Verweise und Querverbindungen korrigieren;
> - einen Arbeitsbericht erstellen.
>
> Nicht erlaubt sind:
>
> - Änderungen an freigegebenen Produktspezifikationen;
> - Änderungen an bereits getroffenen Produktentscheidungen;
> - eigenständige neue Produktentscheidungen;
> - Löschung oder Überschreibung älterer Entwürfe;
> - Änderungen an `README.md`;
> - Änderungen außerhalb des beauftragten Umfangs ohne vorherige Zustimmung.
>
> `docs/decisions.md` auf `main` ist die verbindliche Entscheidungsgrundlage. Neue Einträge oder Änderungen an dieser Datei sind nicht Bestandteil dieses Auftrags.
>
> ## 8. Erwartete Ergebnisse
>
> Der Product Manager liefert:
>
> 1. Die korrigierte Fassung von `product-entwurf-4.md`.
> 2. Die korrigierte Fassung von `simulation-entwurf-4.md`.
> 3. Die korrigierte Fassung von `ui-entwurf-4.md`.
> 4. Eine Bestätigung, dass `road-entwurf-2.md` unverändert weiterhin konsistent ist, oder eine genaue Beschreibung notwendiger Korrekturen.
> 5. Eine Bestätigung, dass `car-entwurf-2.md` unverändert weiterhin konsistent ist, oder eine genaue Beschreibung notwendiger Korrekturen.
> 6. Eine aktualisierte QA-Matrix mit weiterhin vollständig nachvollziehbaren Ausgangsbedingungen für alle 40 QA-Fälle.
> 7. Einen Arbeitsbericht mit einer Übersicht aller vorgenommenen Änderungen und den jeweils betroffenen Abschnitten.
> 8. Eine ausdrückliche Erklärung, ob noch offene Punkte oder technische Einschränkungen bestehen.
>
> ## 9. Definition of Done
>
> Der Auftrag gilt erst als abgeschlossen, wenn:
>
> - alle festgestellten Mängel behoben sind;
> - die fünf Spezifikationen unter den vereinbarten Dateinamen vorliegen;
> - die QA-Matrix vollständig und widerspruchsfrei ist;
> - die numerische Toleranz nachvollziehbar dokumentiert und korrekt eingeordnet ist;
> - alle Verweise auf Entscheidungen und technische Fragen konsistent sind;
> - keine unbeauftragten Änderungen vorgenommen wurden;
> - der Arbeitsbericht vorliegt.
>
> Die Branch muss auf dem aktuellen Stand von `main` basieren. Anschließend ist der vollständige Diff gegenüber `main` erneut zu prüfen.
>
> **Der Product Manager meldet die Arbeit nach Abschluss zur erneuten Prüfung und Freigabe durch den Projektinhaber. Eine eigenständige Freigabe durch den Product Manager ist ausgeschlossen.**

**Abbruchgrund und nächster Schritt:** Entfällt. Nächster Schritt ist die erneute Prüfung und Freigabe durch den Projektinhaber.

### Erledigt

**1. Vorgenommene Änderungen** (Version 0.4.1, direkt in den drei beauftragten Dateien)

| Datei | Abschnitt | Änderung |
|---|---|---|
| `ui-entwurf-4.md` | 4.3 | Anforderung für 1280 × 560 entfernt, Messweise der Fensterfläche benannt |
| `ui-entwurf-4.md` | 7, Nr. 9 | Kriterium auf 1280 × 720 umgestellt |
| `product-entwurf-4.md` | 2 | Kennzeichnung `[E: Toleranz]` ergänzt |
| `product-entwurf-4.md` | 3 | veralteter Hinweis ersetzt; Tabelle stimmt mit `docs/decisions.md` überein |
| `product-entwurf-4.md` | 6.7, 9.1 | zulässige vorzeitige Auslösung und Genauigkeitsprüfung ergänzt |
| `product-entwurf-4.md` | QA-26 | nur noch 1280 × 720, drei statt sechs Durchläufe |
| `product-entwurf-4.md` | QA-27 | Größen 1280 × 720, 1600 × 900, 1440 × 720, 1280 × 720 |
| `product-entwurf-4.md` | QA-35 | Ausgangslage auf Fensterfläche 1280 × 720 präzisiert, Kriterium unverändert |
| `product-entwurf-4.md` | QA-39 | Teile d) bis h) zur Fehlergrenze ergänzt |
| `simulation-entwurf-4.md` | 4.5, Einordnung, Punkt 7 | vorzeitige Auslösung vom exakten Grenzkontakt getrennt |
| `simulation-entwurf-4.md` | 4.5, Punkt 9 | neu: Entscheidung, Herleitung, Voraussetzungen, Prüfung, Abgrenzung |
| `simulation-entwurf-4.md` | 7, 8 | Verweise ergänzt |

Jede der drei Dateien listet ihre Korrekturen am Anfang auf.

**2. `road-entwurf-2.md`:** unverändert und inhaltlich weiterhin konsistent.

**3. `car-entwurf-2.md`:** unverändert und inhaltlich weiterhin konsistent. Die Herleitung der Fehlerschranke in 4.6 wurde nachgerechnet.

Beide nennen in Verweisen noch `product-entwurf-2.md`, `simulation-entwurf-2.md` und `ui-entwurf-2.md`. Die Abschnittsnummern stimmen, und `product-entwurf-4.md`, Abschnitt 3 erklärt, dass die Fassungen `-entwurf-4.md` gemeint sind. Notwendig wird eine Korrektur, sobald die endgültigen Dateinamen feststehen: in `road` in Grundlage, 4.1, 4.4 und 5, in `car` in Grundlage, 4.7, 5 und 7.

**4. Fehlergrenze der vorzeitigen Auslösung**

- **Herkunft:** Die Angabe `5 · 10⁻¹³ m` stammt aus den Entwürfen des Product Managers. Der Bericht des Simulations-Agenten zu O1-001 enthält sie nicht.
- **Ergebnis:** als obere Schranke bestätigt, unter den genannten Voraussetzungen. Die hergeleitete Schranke ist `1,4 · 10⁻¹³ m`; `5 · 10⁻¹³ m` ist die nach oben gerundete Grenze.
- **Vergleich auf 34 Dezimalstellen:** größte beobachtete vorzeitige Abweichung `1,3 · 10⁻¹⁵ m` in 4.000 zufälligen Schritten und 1.800 Läufen um Umkehrpunkte. Das stützt die Herleitung, ersetzt sie aber nicht.
- **Voraussetzungen:** Zahlen doppelter Genauigkeit, Formeln aus `car-entwurf-2.md`, 4.6, Annahmen A1 bis A4, Betrachtung je Schritt.

**5. Ergänzung zum Forschungsmeilenstein FM-1**

- Die vorzeitige Auslösung gehört **nicht** zu FM-1. Sie ist begrenzt, prüfbar und akzeptiert.
- FM-1 umfasst nur den umgekehrten Fall: Der exakte Wert erreicht 2,00 m oder übersteigt es um höchstens `2 · 10⁻¹² m`, und es wird möglicherweise nicht abgebrochen.
- Die neue Vergleichsrechnung belegt, dass dieser Fall vorkommt: 2 der 1.800 Läufe wurden nicht abgebrochen, obwohl der exakte Wert um bis zu `1,8 · 10⁻¹⁶ m` über 2,00 m lag.

**6. Konsistenzprüfung**

| Frage aus dem Auftrag | Ergebnis |
|---|---|
| Verweise auf D1 bis D44 | stimmen |
| TF-13 bis TF-16 | überall nach der verbindlichen Zuordnung |
| 1280 × 720 | durchgängig; 1280 × 560 kommt in den maßgeblichen Dateien nicht mehr vor |
| QA-Fälle | 40 vollständig, 0 teilweise, 0 offen; alle 13 Angaben je Fall vorhanden |
| Ausgangsbedingungen | für alle 40 Fälle dokumentiert |
| Übereinstimmung der fünf Dateien | keine inhaltlichen Widersprüche gefunden |
| Vorschläge und Entscheidungen | unterscheidbar über `[TV]`, `[P]` und `[E]` |
| Veraltete Verweise | nur Dateinamen in `road` und `car`, siehe oben |

### Besprochen und entschieden

- **Entscheidung des Projektinhabers:** Eine vorzeitige Abbruchauslösung innerhalb der hergeleiteten Fehlergrenze wird unter fünf Bedingungen akzeptiert. D30 bleibt unverändert.
- Die Mindestauflösung ist 1280 × 720. Kleinere Fenstergrößen müssen nicht unterstützt werden.

### Annahmen und Vorschläge

- „1280 × 720“ wird an der Fensterfläche gemessen, in der die Seite erscheint. Folge: Auf einem Bildschirm mit genau 1280 × 720 ist diese Fläche kleiner, weil Browser und Betriebssystem Platz brauchen. Dafür gibt es dann keine Zusage.
- QA-35 wurde auf dieselbe Messweise umgestellt, sonst würde dort eine kleinere Fensterfläche verlangt.
- Die Korrekturen stehen direkt in den Dateien `-entwurf-4.md`, weil der Auftrag diese Dateien nennt.

### Offene Punkte

1. Freigabe der fünf Entwürfe und endgültige Dateinamen (Projektinhaber).
2. Bestätigung der Messweise für 1280 × 720 durch die Freigabe von TV-25.
3. Forschungsmeilenstein FM-1 bleibt offen und hält die Umsetzung nicht auf (D40).
4. Die Entscheidung zur Toleranz hat keine Nummer in `docs/decisions.md`.
5. `docs/architecture.md` ist noch leer.

**Technische Einschränkungen:** vorzeitiger Abbruch bis `5 · 10⁻¹³ m` unter 2,00 m möglich; exakter Grenzkontakt nicht zuverlässig erkannt; Genauigkeit von Sinus und Kosinus je Browser noch zu prüfen; keine Schranke für die angesammelte Abweichung ganzer Fahrten; nachgewiesen ist das Verfahren, nicht ein Programm.

### Rückfragen und Folgeentscheidungen

Keine, die die Freigabe aufhalten.

### Änderungsbedarf an bestehenden Dateien

- `docs/decisions.md` (Stand `b4db0f6`): keine Abweichung zu den Entwürfen gefunden.
- README: Dateinamen und Status der fünf Spezifikationen bei der Freigabe anpassen.

### Testergebnisse

Keine Produkttests, weil es keine Anwendung gibt. Geprüft wurden die Dokumente per Skript und die Fehlergrenze mit Rechenmodellen außerhalb des Repositorys.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur drei beauftragte Dateien und dieser Bericht geändert: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt (Stand `b4db0f6`).
4. Spezifikationen als Entwurf gekennzeichnet: erfüllt.
5. Ältere Entwürfe, freigegebene Spezifikationen, README und Entscheidungen unverändert: erfüllt.
6. Einschränkungen und offene Punkte dokumentiert: erfüllt.
7. Keine Produktentscheidung getroffen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht zu Sitzungsbeginn angelegt, vollständig und committet: erfüllt.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: #9 enthält die Änderungen, bleibt offen, keine eigene Freigabe.

## 2027-01-02_14-00_product-manager_pruefung-24-halbierungen

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: `simulation-entwurf-4.md`, 4.5; Pull Request #9.

> Arbeitsauftrag: Mathematische Prüfung der letzten 24 Halbierungen bei der 2-Meter-Abbruchregel
> Adressat: Product Manager
> Projekt: DriveSim / SSM
> Branch: `agent/product-manager`
> Betroffene Datei: `specs/simulation-entwurf-4.md`
> Betroffener Abschnitt: Abschnitt 4.5, insbesondere die Such- und Prüfstrategie zur Bestimmung des ersten Grenzübertritts.
>
> 1. Ausgangslage
> Die aktuelle Simulationsspezifikation beschreibt ein zweistufiges Verfahren:
>
> 1. Die Simulation sucht durch adaptive Unterteilung den ersten Rasterpunkt, an dem der berechnete Abstand mindestens 2,00 m beträgt.
> 2. Anschließend wird der Abbruchzeitpunkt durch 24 weitere Halbierungen zwischen einem Punkt unterhalb und einem Punkt oberhalb der Grenze eingegrenzt.
>
> Die mathematische Absicherung des ersten Schritts ist ausführlich dokumentiert.
> Bei der Prüfung ist jedoch eine offene Frage aufgefallen:
> Die letzten 24 Halbierungen setzen voraus, dass das Verfahren zuverlässig den ersten kontinuierlichen Grenzübertritt innerhalb des gefundenen Intervalls bestimmt.
> Eine mögliche Mehrfachüberschreitung innerhalb dieses Intervalls wurde bislang nicht ausdrücklich ausgeschlossen.
>
> 2. Prüfauftrag
> Untersuche ausschließlich diese offene mathematische Frage.
>
> Aufgabe A: Monotonie prüfen
> Untersuche, ob für die in DriveSim zulässigen Fahrzeugbewegungen innerhalb des kleinsten Suchintervalls garantiert werden kann, dass der relevante Abstand monoton über die 2-Meter-Grenze steigt.
> Berücksichtige insbesondere:
>
> * Beschleunigung und Bremsen;
> * Stillstand und Richtungswechsel;
> * Vorwärts- und Rückwärtsfahrt;
> * Lenken während der Fahrt;
> * wechselnde maßgebliche Fahrzeug-Ecken;
> * beide Außengrenzen der Fahrbahn.
>
> Eine bloße Annahme der Monotonie genügt nicht.
>
> Aufgabe B: Gegenbeispiele untersuchen
> Falls eine Monotoniegarantie nicht möglich ist, untersuche, ob innerhalb des kleinsten Suchintervalls mehrere Grenzübertritte auftreten können.
> Unterscheide dabei zwischen:
>
> * theoretisch denkbaren Verläufen;
> * Verläufen, die mit den tatsächlichen Bewegungsregeln von DriveSim vereinbar sind;
> * tatsächlich möglichen Mehrfachüberschreitungen innerhalb des Suchintervalls.
>
> Aufgabe C: Alternative Verfahren prüfen
> Falls die aktuelle Halbierung nicht hinreichend abgesichert werden kann, entwickle einen Vorschlag für eine mathematisch belastbare Alternative.
> Die Alternative muss insbesondere gewährleisten:
>
> * Bestimmung des ersten kontinuierlichen Grenzübertritts;
> * Einhaltung der akzeptierten numerischen Fehlertoleranz;
> * keine nachträgliche Korrektur der Fahrzeugposition;
> * Vereinbarkeit mit D28 und D30;
> * Berücksichtigung der bereits dokumentierten Grenzen und Voraussetzungen des numerischen Nachweises.
>
> Aufgabe D: Auswirkungen bewerten
> Bewerte, ob eine notwendige Änderung Auswirkungen auf folgende Punkte hat:
>
> * den bisherigen numerischen Nachweis;
> * die akzeptierte vorzeitige Abbruchauslösung;
> * die Genauigkeit der Halteposition;
> * die Laufzeit der Simulation;
> * die QA-Fälle, insbesondere QA-39.
>
> Unterscheide klar zwischen notwendigen Änderungen und bloßen Optimierungsvorschlägen.
>
> 3. Grenzen des Auftrags
>
> * Keine Änderungen an freigegebenen Produktspezifikationen.
> * Keine Änderungen an `docs/decisions.md`.
> * Keine Änderungen an den vier anderen technischen Spezifikationen.
> * Keine eigenständigen Produktentscheidungen.
> * Keine Änderung der akzeptierten numerischen Toleranz ohne gesonderte Zustimmung des Projektinhabers.
>
> Die bisherige Dokumentation darf nicht stillschweigend durch eine neue, unbelegte Behauptung ersetzt werden.
>
> 4. Erwartetes Ergebnis
> Erstelle einen Prüfbericht mit:
>
> 1. einer eindeutigen Aussage, ob die Monotonie mathematisch garantiert werden kann;
> 2. einer nachvollziehbaren Herleitung;
> 3. gegebenenfalls einem konkreten Gegenbeispiel;
> 4. einer Bewertung der aktuellen 24 Halbierungen;
> 5. gegebenenfalls einem mathematisch abgesicherten Alternativvorschlag;
> 6. einer Bewertung der Auswirkungen auf die bisherige Spezifikation und QA.
>
> Falls ein vollständiger Nachweis nicht möglich ist, dokumentiere ausdrücklich, welche Aussage bewiesen werden konnte, wo die Grenzen liegen und welche Frage offenbleibt.
> Auch ein nicht vollständig lösbares Ergebnis ist ein wertvoller Forschungsbefund und darf nicht als gescheiterte Arbeit behandelt werden.
>
> 5. Definition of Done
> Der Auftrag gilt als abgeschlossen, wenn der Prüfbericht vorliegt und die mathematische Frage nachvollziehbar beantwortet ist.
> Falls Änderungen an `simulation-entwurf-4.md` vorgeschlagen werden, sind sie zunächst als klar gekennzeichneter Änderungsvorschlag vorzulegen. Die bestehende Fassung bleibt bis zur Freigabe durch den Projektinhaber unverändert.
> Der Product Manager meldet das Ergebnis anschließend zur gemeinsamen Prüfung.

**Abbruchgrund und nächster Schritt:** Entfällt. Nächster Schritt ist die gemeinsame Prüfung mit dem Projektinhaber.

### Erledigt

- Frage geprüft, Ergebnis im Prüfbericht unten.
- `simulation-entwurf-4.md` und alle anderen Spezifikationen nicht verändert.

### Prüfbericht: die letzten 24 Halbierungen

Bezeichnungen wie in `simulation-entwurf-4.md`, 4.5: `G = 7,25 m`, `M = 32 m/s²`, `δ = Δt/2²⁰ ≈ 1,59 · 10⁻⁸ s`, `E = ρ/2 = 5 · 10⁻¹³ m` als Schranke für den Rechenfehler. `u_i` sind die acht exakten Funktionen, `u` ist ihr größter Wert, `U` der berechnete Wert. `[a, b]` ist der gefundene kleinste Bereich mit `U(a) < G` und `U(b) ≥ G`.

#### 1. Ergebnis

1. **Die Monotonie ist nicht garantiert.** Es gibt Gegenbeispiele, die alle Bewegungsregeln von DriveSim einhalten.
2. **Mehrere Grenzübertritte innerhalb eines kleinsten Bereichs sind möglich.** Die 24 Halbierungen können dann einen späteren statt des ersten Übertritts liefern.
3. **Der Abbruch bleibt trotzdem innerhalb der hergeleiteten räumlichen Grenzen.** Ein übergangener früherer Übertritt ist höchstens `5,01 · 10⁻¹³ m` hoch. Das wird unten ohne Monotonie bewiesen.
4. **Das Verfahren muss nicht geändert werden, die Spezifikation muss ergänzt werden.** Sie darf nicht den Eindruck erwecken, dass die Halbierungen immer den ersten exakten Übertritt liefern.

#### 2. Aufgabe A: Monotonie

**Bedingte Garantie (bewiesen).** Steigt eine Ecke irgendwo im kleinsten Bereich mit mindestens `M · δ ≈ 5,1 · 10⁻⁷ m/s` nach außen, steigt sie im ganzen Bereich streng.

*Beweis.* `u_i'` ist stetig (E1) und ändert sich wegen `|u_i''| ≤ M` (E2) innerhalb der Länge `δ` um weniger als `M · δ`, außer `|u_i''|` wäre durchgehend gleich `M`. Das ist ausgeschlossen, weil die Schranken in E2 mit 30,5 und 31,5 unter 32 liegen. ∎

Gilt das für alle Ecken, die im Bereich die Grenze erreichen, gibt es genau einen Übertritt: Jede dieser Ecken bleibt nach ihrem Übertritt draußen. Mehrfache Übertritte sind also nur bei fast streifender Annäherung möglich.

**Ohne Lenkung (bewiesen).** Dann ist `θ` fest und `u_i' = ± v · sin θ`. Das Vorzeichen wechselt nur beim Wechsel der Fahrtrichtung. In jedem Abschnitt zwischen solchen Wechseln ist jede Ecke monoton.

**Allgemein ist keine Garantie möglich:**

| Bewegung | Befund |
|---|---|
| Beschleunigen, Bremsen | ohne Lenkung monoton; mit Lenkung kann sich die seitliche Richtung einer Ecke umkehren |
| Stillstand, Richtungswechsel | `u_i'` ist im Stillstand null. Mit Lenkung kann unmittelbar davor ein weiterer Umkehrpunkt liegen, siehe Beispiel 1 |
| Vorwärts, rückwärts | gleiche Aussage; die Schranke `M` deckt beide ab |
| Lenken während der Fahrt | notwendige Voraussetzung für Umkehrpunkte außerhalb des Stillstands |
| Wechsel der maßgeblichen Ecke | eine Ecke kann zurückgehen, während eine andere nach außen läuft, siehe Beispiel 2 |
| Beide Außengrenzen | spiegelbildlich gleich. Beide zugleich sind nicht möglich, weil das Fahrzeug kürzer ist als der Abstand der Abbruchgrenzen |

#### 3. Aufgabe B: Gegenbeispiele

| Stufe | Ergebnis |
|---|---|
| theoretisch denkbar | ja. Jede Funktion, deren zweite Ableitung betragsmäßig höchstens `M` ist, darf mehrfach kreuzen. Zwischen zwei Übertritten mit Werten unter `G` an den Enden ist die Überschreitung höchstens `M · δ²/8 ≈ 1,0 · 10⁻¹⁵ m` |
| mit den Bewegungsregeln vereinbar | ja, Beispiele 1 und 2 |
| tatsächlich möglich | in der exakten Bahn ja, sogar mit Startwerten, die als Zahlen doppelter Genauigkeit speicherbar sind (Beispiel 1). Ob eine normale Fahrt ab dem Ausgangszustand in so eine Lage führt, ist nicht gezeigt |

**Beispiel 1: eine Ecke, speicherbare Startwerte**

Prüfstart `x = 0`, `y = 5,6375124344646625`, `θ = 0,3605346511299`, `v = 0,0009000351122819189`, Eingabe rückwärts und rechts. Das Fahrzeug bremst, steht nach rund `1,0 · 10⁻⁴ s` und fährt dann rückwärts. Maßgeblich ist immer die vordere linke Ecke. Im kleinsten Bereich Nummer 6291, also ab `a = 6291 · δ`:

| Zeitpunkt, Anteil von `δ` ab `a` | exaktes `u − G` | Bedeutung |
|---:|---:|---|
| 0 | −8,0 · 10⁻²⁶ m | unter der Grenze |
| 0,0805 | 0 | **erster Übertritt nach außen** |
| rund 0,25 | +5,7 · 10⁻²⁶ m | größte Überschreitung |
| 0,4783 | 0 | zurück unter die Grenze |
| 0,7015 | 0 | **zweiter Übertritt nach außen** |
| 1 | +6,0 · 10⁻¹⁷ m | über der Grenze |

Vor diesem Bereich liegt die Ecke im ganzen Schritt unter der Grenze und steigt. In exakter Rechnung liefern die 24 Halbierungen den zweiten Übertritt, also `9,9 · 10⁻⁹ s` nach dem ersten.

**Beispiel 2: Wechsel der maßgeblichen Ecke**

Das Fahrzeug steht fast parallel, `θ ≈ 9,0 · 10⁻¹⁷ rad`, rollt mit `v ≈ 4,3 · 10⁻⁸ m/s` vorwärts und erhält die Eingabe rückwärts und links. Der Mittelpunkt liegt bei `y = 6,375 − 2,25 · 10⁻¹⁶ m`. Im ersten kleinsten Bereich kreuzt zuerst die vordere linke Ecke bei `0,088 · δ` nach außen, geht bei `0,442 · δ` zurück, und bei `0,951 · δ` kreuzt die hintere linke Ecke. Die Überschreitung ist `2,3 · 10⁻¹⁷ m`. Auch hier liefern die Halbierungen den späteren Übertritt, `1,4 · 10⁻⁸ s` nach dem ersten. Dieses `y` ist nicht als Zahl doppelter Genauigkeit speicherbar; das Beispiel gilt also für reelle Zahlen.

**Technische Bedeutung.** Die Überschreitungen sind viel kleiner als der Abstand zweier benachbarter Computerzahlen bei 7,25 (`8,9 · 10⁻¹⁶ m`). Das berechnete `U` kann sie nicht darstellen. In Beispiel 1 bricht das Rechenmodell deshalb schon `1,3 · 10⁻⁵ s` früher ab, `1,2 · 10⁻¹⁵ m` unter der Grenze. Das ist die bereits akzeptierte vorzeitige Auslösung.

#### 4. Bewertung der 24 Halbierungen

**Satz (neu, ohne Monotonie).** Das Verfahren liefere `τ* > 0`, und `w` sei der letzte Punkt der Halbierungen mit `U(w) < G`. Dann gilt:

- a) Bei `τ*` liegt der exakte Wert mindestens bei `G − E`.
- b) Bis `w` liegt der exakte Wert höchstens bei `G + η` mit `η = E + M · δ²/8 ≈ 5,01 · 10⁻¹³ m`.
- c) `τ*` liegt höchstens `δ/2²⁴ ≈ 9,5 · 10⁻¹⁶ s` nach `w`.

*Beweis.* a) `U(τ*) ≥ G`, und `U` weicht höchstens um `E` ab. c) Nach 24 Halbierungen ist der Abstand `δ/2²⁴`. b) Als „frei“ ausgeschlossene Bereiche liegen nach dem Hilfssatz unter `G`. In übersprungenen kleinsten Bereichen und im Bereich `[a, w]` ist `U` an beiden Enden kleiner als `G`, der exakte Wert dort also kleiner als `G + E`. Die Länge ist höchstens `δ`. Der Hilfssatz gilt für jede der acht Funktionen und ergibt dazwischen höchstens `G + E + M · δ²/8`. ∎

**In Worten:** Der Abbruch liegt nie vor dem ersten Erreichen von 2,00 m minus `5 · 10⁻¹³ m`. Er liegt höchstens `9,5 · 10⁻¹⁶ s` nach dem ersten Überschreiten von 2,00 m plus `5,01 · 10⁻¹³ m`. Ein Vorzeichenwechsel genügt für die Halbierungen, Monotonie ist nicht nötig.

**Was nicht garantiert ist:** dass `τ*` der erste exakte Übertritt ist. Liegt ein früherer Übertritt im selben kleinsten Bereich, beträgt die Verspätung weniger als `δ`. In dieser Zeit fährt das Fahrzeug höchstens `3,2 · 10⁻⁷ m`. Liegt er in einem früheren, übersprungenen Bereich, ist die Verspätung zeitlich nicht begrenzt. Das ist der schon bekannte Fall des exakten Grenzkontakts (FM-1).

#### 5. Aufgabe C: Alternativen

Für die räumliche Aussage ist keine Alternative nötig. Für den ersten kontinuierlichen Übertritt wurden vier Wege geprüft:

| Weg | Bewertung |
|---|---|
| **Gesichertes Vorwärtsschreiten** | mathematisch belastbar, Vorschlag unten |
| dieselbe Suche „links zuerst“ bis zur Tiefe 44 | verkleinert nur die Lücken zwischen Prüfpunkten, nicht den Rechenfehler; bei streifender Annäherung sehr viele Prüfpunkte |
| Halt am Rasterpunkt ohne Halbierungen | eindeutig, aber bis `3,5 · 10⁻⁷ m` über der Grenze; verletzt `ε_sim = 10⁻⁹ m` |
| höhere Rechengenauigkeit | verkleinert das unsichere Band, entscheidet die exakte Berührung aber nicht immer |

**Gesichertes Vorwärtsschreiten.** Ab einem Zeitpunkt `t` mit `u(t) < G` wird für jede der acht Funktionen der größte Schritt berechnet, der sicher keinen Übertritt enthält:

```text
h_i = ( −u_i'(t) + √( u_i'(t)² + 2 · M · (G − u_i(t)) ) ) / M
t  →  t + kleinstes h_i
```

**Satz.** In exakter Rechnung überspringt dieses Vorgehen nie einen Übertritt und nähert sich dem ersten Erreichen von `G` beliebig genau, auch bei bloßer Berührung und bei mehreren Übertritten.

*Beweis.* Aus E1 und E2 folgt `u_i(t + s) ≤ u_i(t) + u_i'(t) · s + M · s²/2`. Die rechte Seite bleibt für `s < h_i` unter `G`, solange `h_i` ihre erste positive Nullstelle zu `G` ist. Also liegt vor `t + h` kein Übertritt. Die Zeitpunkte wachsen und bleiben höchstens beim ersten Erreichen von `G`. Lägen sie im Grenzwert davor, bliebe `G − u` größer als null und `h` damit über einer festen positiven Länge; das widerspricht der Annäherung. ∎

Mit Computerzahlen endet das Vorgehen, sobald `G − U` höchstens `ρ` ist. Es liefert dann einen Zeitpunkt `t_L`, vor dem sicher kein exakter Übertritt liegt. Zwischen `t_L` und dem Übertritt bleibt das bekannte unsichere Band. Der Abbruch darf nicht schon bei `t_L` erfolgen, weil der exakte Wert dort bis zu `1,5 · 10⁻¹² m` unter 2,00 m liegen kann. Das wäre mehr als akzeptiert. Nach `t_L` folgt daher die bisherige Suche.

| Anforderung an die Alternative | Erfüllt? |
|---|---|
| erster kontinuierlicher Übertritt | in exakter Rechnung ja, als Grenzwert. Mit Computerzahlen nur bis auf das unsichere Band |
| akzeptierte Fehlertoleranz | ja, unverändert, wenn die bisherige Suche ab `t_L` folgt |
| keine Korrektur der Position | ja, die Lage bleibt auf der berechneten Bahn |
| D28 und D30 | vereinbar, im selben Umfang wie bisher |
| dokumentierte Grenzen A1 bis A4, FM-1 | gelten unverändert |

**Bewertung:** Die Alternative liefert eine zusätzliche gesicherte Untergrenze. Sie beseitigt die offene Frage FM-1 nicht. Sie ist deshalb eine mögliche Verbesserung und keine notwendige Änderung.

#### 6. Aufgabe D: Auswirkungen

| Punkt | Auswirkung |
|---|---|
| bisheriger numerischer Nachweis | bleibt gültig. N1, N2 und N3 verwenden keine Monotonie. Der neue Satz schließt die Lücke in der Beschreibung |
| akzeptierte vorzeitige Auslösung | unverändert höchstens `5 · 10⁻¹³ m` |
| Genauigkeit der Halteposition | `d_max` unverändert. Bei mehreren Übertritten im selben Bereich kann die Lage in Längsrichtung bis `3,2 · 10⁻⁷ m` weiter sein; das liegt unter der Prüftoleranz von `10⁻⁶ m` |
| Laufzeit | durch die notwendige Ergänzung unverändert |
| QA-39 und andere QA-Fälle | keine Änderung nötig. Die Unterschiede aus den Beispielen sind kleiner als die Zahlenauflösung und mit der Anwendung nicht prüfbar. Teil g) prüft weiter die Grenzen nach a) |

**Notwendig** ist nur die Ergänzung der Spezifikation (Änderungsvorschlag 1).

**Optimierungsvorschläge, nicht notwendig:**

- **O1, gesichertes Vorwärtsschreiten.** In 2.004 zufälligen Schritten nahe der Grenze brauchte es im Mittel (Median) 7 und höchstens 77 zusätzliche Lageberechnungen; die bisherige Suche brauchte 46 und höchstens 123. Kein gefundener Abbruch lag vor `t_L`.
- **O2, Laufzeit bei paralleler Fahrt.** Dieser Befund betrifft nicht die 24 Halbierungen, sondern die Suche davor. Fährt das Fahrzeug exakt parallel und liegt `d_max` weniger als `10⁻¹² m` unter 2,00 m, kann kein Bereich ausgeschlossen werden. Ein Schritt braucht dann 1.048.577 Lageberechnungen; im Rechenmodell dauerte das rund 0,18 s statt höchstens 1/60 s. Praktisch ist das nur mit einem gezielten Prüfstart zu erwarten. Ohne Lenkung ließe es sich vermeiden, weil dort nach Abschnitt 2 die Prüfung der Abschnittsenden genügt.

#### 7. Änderungsvorschlag 1 für `simulation-entwurf-4.md`

**VORSCHLAG, NICHT UMGESETZT, NICHT FREIGEGEBEN.** Die Datei ist unverändert.

**4.5, Punkt 2, Schritt 3.** Anfügen nach „`τ*` ist der zuletzt gefundene Punkt mit `U ≥ G`.“:

> Die Halbierungen setzen nur voraus, dass am Anfang `U < G` und am Ende `U ≥ G` gilt. Sie setzen nicht voraus, dass der Abstand dazwischen durchgehend steigt. Gibt es im kleinsten Bereich mehrere Übertritte, kann `τ*` ein späterer sein.

**4.5, Punkt 2.** Nach dem Beweis des Satzes einfügen:

> **Satz zur Halteposition (Art A, sofern die Fehlerschranke aus Punkt 6 gilt).** Vor dem letzten Punkt der Halbierungen mit `U < G` liegt der exakte Wert höchstens `5,01 · 10⁻¹³ m` über 2,00 m. Bei `τ*` liegt er höchstens `5 · 10⁻¹³ m` darunter. Ein übergangener früherer Übertritt ist also höchstens `5,01 · 10⁻¹³ m` hoch. *Beweis:* Arbeitsbericht des Product Managers vom 02.01.2027, Prüfbericht zu den 24 Halbierungen, Abschnitt 4.

**4.5, Punkt 7.** Der Tabelle hinzufügen:

> | mehrere Übertritte innerhalb eines kleinsten Bereichs | **Der Abbruch erfolgt, aber nicht zuverlässig beim ersten.** Die Verspätung ist kleiner als `δ`, der übergangene Übertritt höchstens `5,01 · 10⁻¹³ m` hoch |

**4.5, Punkt 8.** Den Grenzfall ergänzen:

> **G4 – Erster exakter Übertritt.** Dass `τ*` der erste exakte Übertritt ist, ist nicht garantiert. Es gibt Gegenbeispiele, die alle Bewegungsregeln einhalten. Garantiert ist der erste Übertritt nur im Rahmen der räumlichen Grenzen aus Punkt 2.

#### 8. Was bewiesen ist, wo die Grenzen liegen, was offenbleibt

- **Bewiesen:** keine allgemeine Monotonie; Monotonie bei einer seitlichen Geschwindigkeit ab `5,1 · 10⁻⁷ m/s` und abschnittsweise ohne Lenkung; räumliche Grenzen des Abbruchs ohne Monotonie; Vorwärtsschreiten findet in exakter Rechnung den ersten Übertritt.
- **Grenzen:** Die Aussagen gelten je Schritt ab dem gespeicherten Zustand und unter A1 bis A4. Die Beispiele wurden mit 70 bis 90 Dezimalstellen berechnet. Beispiel 1 wurde zusätzlich mit einem zweiten Verfahren (Runge-Kutta) an fünf Zeitpunkten bestätigt.
- **Offen:** ob mit Computerzahlen in jedem Fall der erste exakte Übertritt bestimmbar ist. Das ist dieselbe Frage wie FM-1, nun auch für mehrere Übertritte. Offen ist auch, ob eine Fahrt ab dem normalen Ausgangszustand eine solche Lage erreichen kann.

### Besprochen und entschieden

Keine neue Entscheidung.

### Annahmen und Vorschläge

- Änderungsvorschlag 1 (notwendig), O1 und O2 (Optimierungen), alle im Prüfbericht.
- FM-1 umfasst nach Ansicht des Product Managers auch den Fall mehrerer Übertritte, weil die Ursache dieselbe ist. Das ist zu bestätigen.

### Offene Punkte

1. Entscheidung über Änderungsvorschlag 1.
2. Entscheidung, ob O1 oder O2 weiterverfolgt wird.
3. Die offenen Punkte des vorigen Eintrags bestehen weiter.

### Rückfragen und Folgeentscheidungen

- Soll Änderungsvorschlag 1 in `simulation-entwurf-4.md` übernommen werden?

### Änderungsbedarf an bestehenden Dateien

- `specs/simulation-entwurf-4.md`, 4.5: siehe Prüfbericht, Abschnitt 7.

### Testergebnisse

Keine Produkttests. Die Rechnungen liefen mit Modellen außerhalb des Repositorys.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur dieser Bericht geändert: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt (Stand `b4db0f6`, unverändert).
4. Vorschläge gekennzeichnet: erfüllt.
5. Spezifikationen und Entscheidungen unverändert: erfüllt.
6. Grenzen und offene Fragen dokumentiert: erfüllt.
7. Keine Produktentscheidung getroffen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt. Er wurde nach den Rechnungen angelegt, nicht zu Sitzungsbeginn.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: #9 enthält den Prüfbericht, bleibt offen.

## 2027-01-02_14-21_product-manager_pruefbericht-abbruch-praezisieren

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: Eintrag `2027-01-02_14-00_product-manager_pruefung-24-halbierungen`; `simulation-entwurf-4.md`, 4.5; Pull Request #9.

> Arbeitsauftrag: Prüfbericht und Änderungsvorschlag zur 2-Meter-Abbruchprüfung präzisieren
> Adressat: Product-Manager
> Projekt: DriveSim / SSM
> Branch: `agent/product-manager`
> Grundlage: Prüfbericht „die letzten 24 Halbierungen“ vom 02.01.2027
> Betroffene Datei: `specs/simulation-entwurf-4.md`
> Status: Korrekturauftrag – keine Freigabe der technischen Spezifikation
> 1. Ausgangslage und Ziel
> Der vorgelegte Prüfbericht hat gezeigt:
>
> * Die Monotonie der acht Abstandsfunktionen ist nicht allgemein garantiert.
> * Mehrere Grenzübertritte innerhalb eines kleinsten Suchbereichs sind möglich.
> * Die 24 abschließenden Halbierungen finden deshalb nicht zwingend den ersten kontinuierlichen Grenzübertritt.
> * Die räumliche Abweichung lässt sich nach dem vorgelegten Nachweis dennoch ohne Monotonie beschränken.
>
> Die Analyse ist grundsätzlich überzeugend. Der Bericht und der darin enthaltene Änderungsvorschlag müssen jedoch eine wichtige Unterscheidung noch deutlicher herausarbeiten:
> Ein räumlich sehr kleiner Fehler ist keine Garantie für eine zeitlich begrenzte Verzögerung gegenüber dem ersten kontinuierlichen Grenzübertritt.
> Ziel dieses Auftrags ist, diese Unterscheidung mathematisch und sprachlich eindeutig zu dokumentieren.
> 2. Aufgabe A: Die beiden Fälle zeitlich unterscheiden
> Überarbeite den Prüfbericht so, dass die folgenden Fälle klar getrennt und vollständig beschrieben werden.
> Fall 1: Mehrere Übertritte innerhalb desselben kleinsten Suchbereichs
>
> * Die 24 abschließenden Halbierungen können einen späteren statt des ersten Übertritts finden.
> * Die zeitliche Verzögerung gegenüber dem ersten Übertritt innerhalb dieses Bereichs bleibt kleiner als die Länge des kleinsten Suchbereichs `δ`.
> * Die räumliche Abweichung ist gesondert zu bewerten.
>
> Fall 2: Ein früherer Übertritt in einem zuvor als frei eingestuften kleinsten Suchbereich
>
> * Ein extrem kleiner Übertritt kann zwischen zwei Rasterpunkten liegen und unentdeckt bleiben.
> * Ein späterer erkannter Übertritt kann deshalb zeitlich deutlich nach dem ersten kontinuierlichen Übertritt liegen.
> * Für diese zeitliche Verzögerung darf keine allgemeine Schranke von `δ` behauptet werden.
> * Die räumliche Schranke aus dem Nachweis ist davon getrennt zu behandeln.
>
> Prüfe ausdrücklich, ob die im Bericht hergeleitete räumliche Schranke von ungefähr `5,01 · 10⁻¹³ m` auch für diesen zweiten Fall gilt. Begründe die Antwort anhand des bestehenden Hilfssatzes und der Suchstrategie.
> 3. Aufgabe B: Räumliche und zeitliche Garantien sauber trennen
> Stelle die nachgewiesenen Aussagen in einer übersichtlichen Tabelle gegenüber.
> Mindestens folgende Punkte müssen enthalten sein:
>
> 1. Vorzeitige Auslösung durch numerische Abweichung.
> 2. Räumliche Höhe eines übersehenen Übertritts.
> 3. Zeitliche Verzögerung bei mehreren Übertritten im selben kleinsten Suchbereich.
> 4. Zeitliche Verzögerung bei einem übersehenen Übertritt in einem früheren Suchbereich.
> 5. Erkennung eines späteren Übertritts.
> 6. Exakter Grenzkontakt zwischen zwei Rasterpunkten.
>
> Kennzeichne jede Aussage eindeutig als:
>
> * mathematisch bewiesen,
> * numerisch mit hergeleiteter Fehlergrenze abgesichert,
> * nicht allgemein garantiert,
> * oder weiterhin offen.
>
> Verwende keine stärkere Garantie, als der jeweilige Beweis tatsächlich trägt.
> 4. Aufgabe C: Änderungsvorschlag für Abschnitt 4.5 überarbeiten
> Überarbeite den bisherigen Änderungsvorschlag in Abschnitt 7 des Prüfberichts.
> Er muss mindestens folgende Punkte abdecken:
>
> * Die 24 Halbierungen setzen keine Monotonie voraus.
> * Sie finden nicht zwingend den ersten kontinuierlichen Grenzübertritt.
> * Die räumlichen Fehlergrenzen gelten unabhängig von dieser fehlenden Monotonie, sofern die Voraussetzungen des Nachweises erfüllt sind.
> * Eine zeitliche Verzögerung kleiner als `δ` gilt nur für mehrere Übertritte innerhalb desselben kleinsten Suchbereichs.
> * Bei einem übersehenen Übertritt in einem früheren Suchbereich ist die zeitliche Verzögerung nicht allgemein begrenzt.
> * Die offene Forschungsfrage FM-1 muss entsprechend präzisiert werden.
>
> Die Produktentscheidungen D28 und D30 bleiben unverändert. Der Änderungsvorschlag darf nicht den Eindruck erwecken, dass diese Entscheidungen durch eine technische Einschränkung stillschweigend geändert werden.
> 5. Aufgabe D: Mathematische Konsistenzprüfung
> Prüfe vor Abgabe nochmals ausdrücklich:
>
> 1. Ob der Beweis der räumlichen Schranke ohne Monotonie tatsächlich beide Fälle aus Aufgabe A abdeckt.
> 2. Ob die Aussage zur zeitlichen Verzögerung in jedem Fall korrekt begrenzt oder bewusst als unbegrenzt gekennzeichnet ist.
> 3. Ob die akzeptierte vorzeitige Auslösung von höchstens `5 · 10⁻¹³ m` unverändert bleibt.
> 4. Ob D28, D30 und D40 korrekt wiedergegeben werden.
> 5. Ob die Aussagen zu FM-1 mit den neuen Erkenntnissen übereinstimmen.
>
> Falls eine Aussage nicht vollständig bewiesen werden kann, kennzeichne sie ausdrücklich als offen. Ersetze fehlende Beweise nicht durch Plausibilitätsannahmen.
> 6. Grenzen des Auftrags
> Nicht erlaubt sind:
>
> * Änderungen an der freigegebenen Produktspezifikation `specs/product-stufe-1.1.md`.
> * Änderungen an `docs/decisions.md`.
> * Änderungen an den übrigen vier technischen Spezifikationen.
> * Änderungen an der bestehenden Suchstrategie oder am Simulationsverfahren.
> * Änderungen an der akzeptierten numerischen Toleranz.
> * Neue Produktentscheidungen oder eigenständige Änderungen an D28, D30 oder D40.
> * Änderungen am README.
> * Löschen oder Überschreiben älterer Entwürfe.
>
> Die alternative Methode des gesicherten Vorwärtsschreitens bleibt ein nicht verbindlicher Optimierungsvorschlag. Sie ist nicht Gegenstand einer Implementierung oder verbindlichen Spezifikationsänderung.
> Die bestehende Datei `specs/simulation-entwurf-4.md` darf im Rahmen dieses Auftrags noch nicht geändert werden. Zunächst ist ausschließlich der Prüfbericht einschließlich des überarbeiteten Änderungsvorschlags vorzulegen.
> 7. Erwartetes Ergebnis
> Der Product-Manager liefert:
>
> 1. Einen überarbeiteten vollständigen Prüfbericht.
> 2. Eine klare Gegenüberstellung der räumlichen und zeitlichen Garantien.
> 3. Einen korrigierten Änderungsvorschlag für Abschnitt 4.5.
> 4. Eine kurze Liste aller weiterhin offenen mathematischen Fragen.
> 5. Eine Bestätigung, dass keine der in Abschnitt 6 ausgeschlossenen Dateien oder Entscheidungen verändert wurde.
>
> 8. Definition of Done
> Der Auftrag ist erfüllt, wenn:
>
> * beide Fälle möglicher übersehener Grenzübertritte eindeutig unterschieden sind;
> * keine unbelegte zeitliche Schranke behauptet wird;
> * die räumliche Fehlergrenze für beide Fälle nachvollziehbar hergeleitet oder ihre Gültigkeit ausdrücklich offengelassen wird;
> * D28, D30 und D40 unverändert und korrekt berücksichtigt sind;
> * FM-1 präzise und vollständig beschrieben ist;
> * der Änderungsvorschlag ohne stillschweigende Produktentscheidung auskommt;
> * sämtliche Änderungen zunächst nur im Prüfbericht vorliegen.
>
> Abschließender Hinweis: Ein nicht vollständig lösbares mathematisches Problem ist kein gescheitertes Arbeitsergebnis. Falls eine vollständige Garantie nicht möglich ist, sind die bewiesenen Grenzen, die verbleibenden Unsicherheiten und die gewonnenen Erkenntnisse ausdrücklich als Forschungsfortschritt zu dokumentieren.

**Abbruchgrund und nächster Schritt:** Entfällt. Nächster Schritt ist die Prüfung durch den Projektinhaber.

### Erledigt

- Prüfbericht vollständig überarbeitet (Fassung 2, unten). Der frühere Eintrag ist unverändert.
- Änderungsvorschlag 1 neu geschrieben, nicht umgesetzt.
- **Bestätigung:** Nicht verändert wurden `specs/product-stufe-1.1.md`, `docs/decisions.md`, `README.md`, `specs/simulation-entwurf-4.md`, die vier anderen technischen Spezifikationen und alle älteren Entwürfe. Suchverfahren, Toleranz, D28, D30 und D40 sind ebenfalls unverändert.

### Prüfbericht: die letzten 24 Halbierungen, Fassung 2

Diese Fassung ersetzt inhaltlich Fassung 1 aus dem Eintrag `2027-01-02_14-00_product-manager_pruefung-24-halbierungen`. Fassung 1 bleibt unverändert stehen. Was sich geändert hat, steht in Abschnitt 11.

Bezeichnungen wie in `simulation-entwurf-4.md`, 4.5:

| Zeichen | Bedeutung |
|---|---|
| `G = 7,25 m` | Eckenlage, bei der `d_max = 2,00 m` erreicht ist |
| `M = 32 m/s²` | Schranke für die seitliche Eckenbeschleunigung |
| `δ = Δt/2²⁰ ≈ 1,59 · 10⁻⁸ s` | Länge eines kleinsten Suchbereichs |
| `E = ρ/2 = 5 · 10⁻¹³ m` | zugelassene Grenze für den Rechenfehler |
| `η = E + M · δ²/8 ≈ 5,01 · 10⁻¹³ m` | größte mögliche Höhe eines übersehenen Übertritts |
| `u_i`, `u`, `U` | die acht exakten Funktionen, ihr größter exakter Wert, der berechnete größte Wert |
| `[a, b]` | kleinster Bereich, in dem das Verfahren einen Übertritt findet: `U(a) < G`, `U(b) ≥ G` |
| `τ*` | gemeldeter Abbruchzeitpunkt |
| `t₁` | erster Zeitpunkt, zu dem der exakte Wert `G` erreicht |

#### 1. Ergebnis

1. **Die Monotonie ist nicht allgemein garantiert.** Die 24 Halbierungen brauchen sie auch nicht.
2. **Die räumliche Schranke gilt für beide Fälle.** Ein übersehener Übertritt ist höchstens `5,01 · 10⁻¹³ m` hoch, egal ob er im selben oder in einem früheren kleinsten Bereich liegt.
3. **Eine zeitliche Schranke von `δ` gilt nur im Fall 1,** also bei mehreren Übertritten im selben kleinsten Bereich.
4. **Im Fall 2 gibt es keine allgemeine zeitliche Schranke.** Liegt der Übertritt in einem früheren Bereich, kann der Abbruch beliebig viel später folgen oder ausbleiben. Das zeigt ein nachgerechnetes Beispiel.
5. **Neu bewiesen: Lange Verzögerungen sind nur bei fast streifender Annäherung möglich.** Überquert eine Ecke die Grenze mit mindestens `5,7 · 10⁻⁶ m/s`, folgt der Abbruch spätestens nach `1,8 · 10⁻⁷ s`, sofern der Schritt so lange dauert.

Ein räumlich sehr kleiner Fehler ist also keine Garantie für eine kurze Verzögerung.

#### 2. Monotonie (unverändert aus Fassung 1)

**Bedingte Garantie (bewiesen).** Steigt eine Ecke irgendwo im kleinsten Bereich mit mindestens `M · δ ≈ 5,1 · 10⁻⁷ m/s` nach außen, steigt sie im ganzen Bereich streng.

*Beweis.* `u_i'` ist stetig (E1) und ändert sich wegen `|u_i''| ≤ M` (E2) innerhalb der Länge `δ` um weniger als `M · δ`, außer `|u_i''|` wäre durchgehend gleich `M`. Das ist ausgeschlossen, weil die Schranken in E2 mit 30,5 und 31,5 unter 32 liegen. ∎

Gilt das für alle Ecken, die im Bereich die Grenze erreichen, gibt es genau einen Übertritt: Jede dieser Ecken bleibt nach ihrem Übertritt draußen. Mehrfache Übertritte sind also nur bei fast streifender Annäherung möglich.

**Ohne Lenkung (bewiesen).** Dann ist `θ` fest und `u_i' = ± v · sin θ`. Das Vorzeichen wechselt nur beim Wechsel der Fahrtrichtung. In jedem Abschnitt zwischen solchen Wechseln ist jede Ecke monoton.

**Allgemein ist keine Garantie möglich:**

| Bewegung | Befund |
|---|---|
| Beschleunigen, Bremsen | ohne Lenkung monoton; mit Lenkung kann sich die seitliche Richtung einer Ecke umkehren |
| Stillstand, Richtungswechsel | `u_i'` ist im Stillstand null. Mit Lenkung kann unmittelbar davor ein weiterer Umkehrpunkt liegen, siehe Beispiel 1 |
| Vorwärts, rückwärts | gleiche Aussage; die Schranke `M` deckt beide ab |
| Lenken während der Fahrt | notwendige Voraussetzung für Umkehrpunkte außerhalb des Stillstands |
| Wechsel der maßgeblichen Ecke | eine Ecke kann zurückgehen, während eine andere nach außen läuft, siehe Beispiel 2 |
| Beide Außengrenzen | spiegelbildlich gleich. Beide zugleich sind nicht möglich, weil das Fahrzeug kürzer ist als der Abstand der Abbruchgrenzen |

#### 3. Die zwei Fälle übersehener Übertritte

Die Suchstrategie schließt einen Bereich auf zwei verschiedene Arten aus. Für die Unterscheidung ist das entscheidend:

| Ausschluss | Bedingung | Was daraus folgt |
|---|---|---|
| **durch die Prüfung „Frei“** | `max(U(a), U(b)) + M · (b − a)²/8 + ρ < G` | Der exakte Wert bleibt unter `G − E`. Hier liegt sicher kein Übertritt |
| **ohne diesen Nachweis** | Bereich hat schon die Länge `δ`, „Frei“ ist nicht erfüllt, aber `U(b) < G` | Der Bereich **gilt** nur als frei. Ein sehr niedriger Übertritt ist möglich |

##### Fall 1: mehrere Übertritte im selben kleinsten Bereich

`t₁` liegt in `[a, b]`, hinter `a`. Die Halbierungen können einen späteren Übertritt liefern.

- **Zeit:** `t₁ > a` und `τ* ≤ b`, also `τ* − t₁ < b − a = δ`. Das ist reine Lage im selben Bereich und braucht keine Fehlerschranke.
- **Ort:** gesondert in Abschnitt 4. Das Fahrzeug fährt in dieser Zeit höchstens `20 m/s · δ ≈ 3,2 · 10⁻⁷ m`.
- **Vorzeichen:** Durch Rundung kann `τ*` auch vor `t₁` liegen. Das ist die akzeptierte vorzeitige Auslösung.
- **Abgrenzung:** Ist der exakte Wert schon bei `a` mindestens `G`, obwohl `U(a) < G` berechnet wurde, zählt der Übertritt zu Fall 2.

**Beispiel 1: eine Ecke, speicherbare Startwerte**

Prüfstart `x = 0`, `y = 5,6375124344646625`, `θ = 0,3605346511299`, `v = 0,0009000351122819189`, Eingabe rückwärts und rechts. Das Fahrzeug bremst, steht nach rund `1,0 · 10⁻⁴ s` und fährt dann rückwärts. Maßgeblich ist immer die vordere linke Ecke. Im kleinsten Bereich Nummer 6291, also ab `a = 6291 · δ`:

| Zeitpunkt, Anteil von `δ` ab `a` | exaktes `u − G` | Bedeutung |
|---:|---:|---|
| 0 | −8,0 · 10⁻²⁶ m | unter der Grenze |
| 0,0805 | 0 | **erster Übertritt nach außen** |
| rund 0,25 | +5,7 · 10⁻²⁶ m | größte Überschreitung |
| 0,4783 | 0 | zurück unter die Grenze |
| 0,7015 | 0 | **zweiter Übertritt nach außen** |
| 1 | +6,0 · 10⁻¹⁷ m | über der Grenze |

Vor diesem Bereich liegt die Ecke im ganzen Schritt unter der Grenze und steigt. In exakter Rechnung liefern die 24 Halbierungen den zweiten Übertritt, also `9,9 · 10⁻⁹ s` nach dem ersten.

**Beispiel 2: Wechsel der maßgeblichen Ecke**

Das Fahrzeug steht fast parallel, `θ ≈ 9,0 · 10⁻¹⁷ rad`, rollt mit `v ≈ 4,3 · 10⁻⁸ m/s` vorwärts und erhält die Eingabe rückwärts und links. Der Mittelpunkt liegt bei `y = 6,375 − 2,25 · 10⁻¹⁶ m`. Im ersten kleinsten Bereich kreuzt zuerst die vordere linke Ecke bei `0,088 · δ` nach außen, geht bei `0,442 · δ` zurück, und bei `0,951 · δ` kreuzt die hintere linke Ecke. Die Überschreitung ist `2,3 · 10⁻¹⁷ m`. Auch hier liefern die Halbierungen den späteren Übertritt, `1,4 · 10⁻⁸ s` nach dem ersten. Dieses `y` ist nicht als Zahl doppelter Genauigkeit speicherbar; das Beispiel gilt also für reelle Zahlen.

##### Fall 2: früherer Übertritt in einem nur als frei geltenden Bereich

`t₁` liegt in einem Bereich der zweiten Art, oder in einem früheren Zeitschritt. Zwei Ursachen sind möglich:

- **2a:** Der Übertritt liegt vollständig zwischen zwei Rasterpunkten. Das ist auch bei fehlerfreier Rechnung möglich, dann bis zur Höhe `M · δ²/8 ≈ 1,0 · 10⁻¹⁵ m`.
- **2b:** Der exakte Wert erreicht `G` auch an Rasterpunkten, der berechnete Wert liegt dort aber durch Rundung darunter. Ein solcher Übertritt kann sich über mehrere Bereiche erstrecken.

**Zeit:** Es gibt keine allgemeine Schranke. Innerhalb desselben Schritts ist die Verzögerung selbstverständlich kleiner als `Δt`. Über Schritte hinweg ist sie unbegrenzt.

**Beispiel 3: Übertritt zwischen zwei Rasterpunkten, Abbruch erst 10 s später**

Prüfstart `x = 0`, `y = 5,337883425177891`, `θ = −0,5427651807469095`, `v = −2,389351215720989`. Alle Werte sind speicherbar. Eingabe: Bremse und rechts.

| Zeitpunkt | Was geschieht |
|---:|---|
| 13,021311556 ms | exakter Wert erreicht `G`, bei Rasterstelle 819.230,087 |
| 13,021316663 ms | höchster Wert, `1,1 · 10⁻¹⁶ m` über `G` |
| Rasterstelle 819.230,730 | exakter Wert wieder unter `G` |
| Schrittende | Ecke `5,6 · 10⁻⁵ m` unter der Grenze; das Verfahren meldet richtig nach seinen Regeln keinen Abbruch |

Danach wird weiter gebremst und rechts gelenkt, das Fahrzeug steht nach 16 Schritten. Es wartet 600 Schritte ohne Eingabe. Dann fährt es rückwärts und links los. Der Abbruch erfolgt bei `10,42 s`, also rund `10,4 s` nach dem ersten exakten Übertritt.

**Warum es keine Schranke gibt:** Im Stillstand ohne Eingabe ändert sich der Zustand nicht. Die 600 Warteschritte lassen sich durch jede beliebige Zahl ersetzen. Damit wird die Verzögerung größer als jede vorgegebene Zeit. Fährt das Fahrzeug nie wieder los, folgt gar kein Abbruch. ∎

**Beispiel 4: Übertritt an einem Rasterpunkt, durch Rundung übersehen**

Prüfstart `x = 0`, `y = 5,261279979606965`, `θ = −0,5968407257765326`, `v = −2,0552638591207457`, Eingabe vorwärts und rechts. Der exakte Wert liegt von Rasterstelle 667.423,531 bis 667.424,411 über `G`, der höchste Wert `1,8 · 10⁻¹⁶ m` darüber. Der Rasterpunkt 667.424 liegt darin. Berechnet wird dort trotzdem ein Wert `8,9 · 10⁻¹⁶ m` unter `G`. Auch hier erfolgt kein Abbruch.

**Technische Bedeutung.** Die Höhen in allen Beispielen sind kleiner als der Abstand benachbarter Computerzahlen bei 7,25 (`8,9 · 10⁻¹⁶ m`).

#### 4. Räumliche Schranke ohne Monotonie, für beide Fälle

**Antwort auf die Prüffrage: Ja, `5,01 · 10⁻¹³ m` gilt auch für Fall 2.**

**Satz 1.** Meldet das Verfahren `τ* > 0`, und ist `w` der letzte Punkt der Halbierungen mit `U(w) < G`, dann gilt:

- a) Bei `τ*` liegt der exakte Wert mindestens bei `G − E`.
- b) Von Schrittbeginn bis `w` liegt der exakte Wert unter `G + η`.
- c) `τ* − w = δ/2²⁴ ≈ 9,5 · 10⁻¹⁶ s`.

Meldet das Verfahren keinen Abbruch, gilt b) für den ganzen Schritt.

*Beweis.* a) `U(τ*) ≥ G`, und `U` weicht höchstens um `E` ab. c) 24 Halbierungen eines Bereichs der Länge `δ`. Für b) wird der Weg bis `w` zerlegt:

1. **Durch „Frei“ ausgeschlossene Bereiche.** Nach dem Hilfssatz ist jede Funktion dort kleiner als `max(U(a), U(b)) + E + M · (b − a)²/8 < G − ρ + E = G − E`.
2. **Nur als frei geltende kleinste Bereiche (Fall 2).** Der rechte Rand wurde geprüft: `U < G`. Der linke Rand ist der Schrittbeginn mit `U(0) < G` oder der rechte Rand des Bereichs davor. Wegen der Reihenfolge „links zuerst“ ist dieser schon untersucht und hat ebenfalls `U < G`. An beiden Rändern ist deshalb jede exakte Funktion kleiner als `G + E`. Der Hilfssatz liefert dazwischen weniger als `G + E + M · δ²/8 = G + η`.
3. **Der Abschnitt `[a, w]` im gefundenen Bereich (Fall 1).** `U(a) < G` und `U(w) < G`, die Länge ist höchstens `δ`. Derselbe Schluss liefert weniger als `G + η`.

Der Hilfssatz wird auf jede der acht Funktionen einzeln angewendet. Er verlangt eine stetige erste Ableitung und `M` als Schranke der zweiten, aber keine Monotonie. ∎

**Was Satz 1 nicht sagt:** Er begrenzt nur die Höhe. Über die Zeit zwischen `t₁` und `τ*` sagt er nichts. In Fassung 1 stand, der Abbruch liege höchstens `9,5 · 10⁻¹⁶ s` „nach dem ersten Überschreiten von 2,00 m plus `5,01 · 10⁻¹³ m`“. Das bleibt richtig, bezieht sich aber auf die **erhöhte** Schwelle und nicht auf 2,00 m.

**Satz 2 (neu, nur mit Voraussetzung).** Erreicht eine Ecke die Grenze bei `t₁` mit einer seitlichen Geschwindigkeit `w₀ ≥ √(2 · M · η) ≈ 5,7 · 10⁻⁶ m/s` nach außen, und endet der Schritt nicht vor `t₁ + 2η/w₀`, dann gilt in beiden Fällen:

```text
τ* − t₁ ≤ 2 · η / w₀ + δ/2²⁴ ≤ 1,8 · 10⁻⁷ s
```

*Beweis.* Für diese Ecke gilt `u_i(t₁ + s) ≥ G + w₀ · s − M · s²/2`. Die rechte Seite erreicht `G + η` bei `s = (w₀ − √(w₀² − 2 · M · η))/M`, und das ist höchstens `2η/w₀`. Nach Satz 1 b) liegt `w` vor diesem Zeitpunkt, und ein Ausbleiben des Abbruchs wäre ein Widerspruch. Mit c) folgt die Behauptung. ∎

Lange Verzögerungen setzen also voraus, dass die Ecke die Grenze fast streift oder der Schritt unmittelbar danach endet. Für solche Fälle wird keine zeitliche Zusage gemacht.

#### 5. Räumliche und zeitliche Garantien im Vergleich

Einstufungen: **bewiesen** = mathematisch bewiesen; **numerisch abgesichert** = numerisch mit hergeleiteter Fehlergrenze, unter A1 bis A4; **nicht garantiert** = nicht allgemein garantiert; **offen** = weiterhin offen.

| Nr. | Aussage | Räumlich | Zeitlich |
|---:|---|---|---|
| 1 | Vorzeitige Auslösung durch Rechenfehler | höchstens `5 · 10⁻¹³ m` unter 2,00 m: **numerisch abgesichert**, akzeptiert | Wie viel früher: **nicht garantiert** |
| 2 | Höhe eines übersehenen Übertritts, Fall 1 und Fall 2 | höchstens `5,01 · 10⁻¹³ m` über 2,00 m: **numerisch abgesichert**. Ohne Rechenfehler höchstens `1,0 · 10⁻¹⁵ m`: **bewiesen** | folgt daraus nicht |
| 3 | Mehrere Übertritte im selben kleinsten Bereich (Fall 1) | wie Nr. 2 | Verzögerung kleiner als `δ`: **bewiesen** |
| 4 | Übersehener Übertritt in einem früheren Bereich (Fall 2) | wie Nr. 2 | begrenzte Verzögerung: **nicht garantiert**. Beispiel 3 zeigt, dass es keine allgemeine Schranke gibt |
| 5 | Erkennung eines späteren Übertritts | Erkannt wird er, wenn er mehr als `2 · 10⁻¹² m` über 2,00 m steigt (N1): **numerisch abgesichert**. Niedrigere: **nicht garantiert** | Abbruch spätestens `9,5 · 10⁻¹⁶ s` nach dem Erreichen von 2,00 m plus `5,01 · 10⁻¹³ m`: **numerisch abgesichert**. Gegenüber 2,00 m selbst nur mit Satz 2, sonst **nicht garantiert** |
| 6 | Exakter Grenzkontakt zwischen zwei Rasterpunkten ohne weiteren Anstieg | Erkennung: **nicht garantiert** | Zeitpunkt: **nicht garantiert** |
| 7 | Lässt sich der Fall aus Nr. 6 überhaupt immer entscheiden? | **offen** (FM-1) | **offen** (FM-1) |

Satz 2 ist wegen `η` ebenfalls **numerisch abgesichert**.

#### 6. Alternativen (nicht verbindlich)

Für die räumliche Aussage ist keine Alternative nötig. Für den ersten kontinuierlichen Übertritt wurden vier Wege geprüft:

| Weg | Bewertung |
|---|---|
| **Gesichertes Vorwärtsschreiten** | mathematisch belastbar, Vorschlag unten |
| dieselbe Suche „links zuerst“ bis zur Tiefe 44 | verkleinert nur die Lücken zwischen Prüfpunkten, nicht den Rechenfehler; bei streifender Annäherung sehr viele Prüfpunkte |
| Halt am Rasterpunkt ohne Halbierungen | eindeutig, aber bis `3,5 · 10⁻⁷ m` über der Grenze; verletzt `ε_sim = 10⁻⁹ m` |
| höhere Rechengenauigkeit | verkleinert das unsichere Band, entscheidet die exakte Berührung aber nicht immer |

**Gesichertes Vorwärtsschreiten.** Ab einem Zeitpunkt `t` mit `u(t) < G` wird für jede der acht Funktionen der größte Schritt berechnet, der sicher keinen Übertritt enthält:

```text
h_i = ( −u_i'(t) + √( u_i'(t)² + 2 · M · (G − u_i(t)) ) ) / M
t  →  t + kleinstes h_i
```

**Satz.** In exakter Rechnung überspringt dieses Vorgehen nie einen Übertritt und nähert sich dem ersten Erreichen von `G` beliebig genau, auch bei bloßer Berührung und bei mehreren Übertritten.

*Beweis.* Aus E1 und E2 folgt `u_i(t + s) ≤ u_i(t) + u_i'(t) · s + M · s²/2`. Die rechte Seite bleibt für `s < h_i` unter `G`, solange `h_i` ihre erste positive Nullstelle zu `G` ist. Also liegt vor `t + h` kein Übertritt. Die Zeitpunkte wachsen und bleiben höchstens beim ersten Erreichen von `G`. Lägen sie im Grenzwert davor, bliebe `G − u` größer als null und `h` damit über einer festen positiven Länge; das widerspricht der Annäherung. ∎

Mit Computerzahlen endet das Vorgehen, sobald `G − U` höchstens `ρ` ist. Es liefert dann einen Zeitpunkt `t_L`, vor dem sicher kein exakter Übertritt liegt. Zwischen `t_L` und dem Übertritt bleibt das bekannte unsichere Band. Der Abbruch darf nicht schon bei `t_L` erfolgen, weil der exakte Wert dort bis zu `1,5 · 10⁻¹² m` unter 2,00 m liegen kann. Das wäre mehr als akzeptiert. Nach `t_L` folgt daher die bisherige Suche.

| Anforderung an die Alternative | Erfüllt? |
|---|---|
| erster kontinuierlicher Übertritt | in exakter Rechnung ja, als Grenzwert. Mit Computerzahlen nur bis auf das unsichere Band |
| akzeptierte Fehlertoleranz | ja, unverändert, wenn die bisherige Suche ab `t_L` folgt |
| keine Korrektur der Position | ja, die Lage bleibt auf der berechneten Bahn |
| D28 und D30 | vereinbar, im selben Umfang wie bisher |
| dokumentierte Grenzen A1 bis A4, FM-1 | gelten unverändert |

**Einordnung:** Das Vorwärtsschreiten ist ein nicht verbindlicher Optimierungsvorschlag und kein Teil des Änderungsvorschlags. Es liefert eine zusätzliche gesicherte Untergrenze, beseitigt die offene Frage FM-1 aber nicht.

#### 7. Änderungsvorschlag 1, überarbeitet, für `simulation-entwurf-4.md`

**VORSCHLAG, NICHT UMGESETZT, NICHT FREIGEGEBEN.** Die Datei ist unverändert. Dieser Vorschlag ersetzt den aus Fassung 1. Verfahren und Toleranz ändern sich nicht.

**V1. Einordnung vorweg.** In der Tabelle nach der Zeile „C“ einfügen:

> | **zeitliche Aussagen** | Die Grenzen unter B sind räumlich. Eine Verzögerung kleiner als `δ` ist nur bei mehreren Übertritten im selben kleinsten Bereich bewiesen | sonst keine allgemeine Schranke, siehe Punkt 5 |

**V2. Punkt 2, Aufzählung „Kleinster Bereich“.** Bisher:

> Ist `U(b) ≥ G`, liegt der Übertritt in diesem Bereich. Sonst gilt er als frei.

Neu:

> Ist `U(b) ≥ G`, wird der Abbruch in diesem Bereich eingegrenzt. Sonst gilt er als frei. Anders als bei der Prüfung „Frei“ ist damit nicht bewiesen, dass er keinen Übertritt enthält. Ein Übertritt bis zur Höhe aus dem Satz zur räumlichen Schranke ist möglich.

**V3. Punkt 2, Schritt 3.** Anfügen nach:

> `τ*` ist der zuletzt gefundene Punkt mit `U ≥ G`.

Neuer Text:

> Die Halbierungen setzen nur `U < G` am Anfang und `U ≥ G` am Ende voraus. Sie setzen keine Monotonie voraus. Sie finden nicht zwingend den ersten kontinuierlichen Grenzübertritt.

**V4. Punkt 2, nach dem Beweis des bestehenden Satzes.** Einfügen:

> **Satz zur räumlichen Schranke (Art B, ohne Monotonie).** Sind die Voraussetzungen A1 bis A4 erfüllt, liegt der exakte Wert vor dem letzten Punkt der Halbierungen mit `U < G` weniger als `5,01 · 10⁻¹³ m` über 2,00 m. Ohne Abbruch gilt das für den ganzen Schritt. Bei `τ*` liegt er höchstens `5 · 10⁻¹³ m` unter 2,00 m.
>
> *Beweis.* In Bereichen, die durch „Frei“ ausgeschlossen sind, bleibt jeder exakte Wert unter `G`. In jedem anderen übergangenen kleinsten Bereich und vor dem letzten Punkt mit `U < G` im gefundenen Bereich ist `U` an beiden Rändern kleiner als `G`, der exakte Wert dort also kleiner als `G + ρ/2`. Nach dem Hilfssatz kommt dazwischen höchstens `M · δ²/8` hinzu. Der untere Wert folgt aus `U(τ*) ≥ G` und Punkt 6. ∎

**V5. Punkt 5, Absatz „Zeitpunkt“.** Der Absatz bleibt. Danach einfügen:

> **Verzögerung gegenüber dem ersten Übertritt.** Zwei Fälle sind zu trennen:
>
> | Fall | Räumliche Höhe des übergangenen Übertritts | Zeitliche Verzögerung |
> |---|---|---|
> | 1: mehrere Übertritte im selben kleinsten Bereich | unter `5,01 · 10⁻¹³ m` | kleiner als `δ` |
> | 2: früherer Übertritt in einem nur als frei geltenden kleinsten Bereich | unter `5,01 · 10⁻¹³ m` | **nicht allgemein begrenzt**; der Abbruch kann Schritte später folgen oder ausbleiben |
>
> Aus der kleinen räumlichen Höhe folgt keine kurze Verzögerung.

**V6. Punkt 7, Tabelle.** Eine Zeile hinzufügen:

> | übersteigt 2,00 m um höchstens `2 · 10⁻¹² m`, sinkt wieder und steigt später erneut darüber | Der erste Übertritt wird **nicht zuverlässig** erkannt. Der spätere wird erkannt, wenn er um mehr als `2 · 10⁻¹² m` steigt. Zur Verzögerung siehe Punkt 5 |

**V7. Punkt 8, nach G3.** Einfügen:

> - **G4 – Erster kontinuierlicher Übertritt.** Es ist nicht garantiert, dass `τ*` der erste exakte Übertritt ist. Das ist eine Grenze des Nachweises und keine Änderung der Produktregeln. D28 verlangt weiterhin den ersten Zeitpunkt, D30 weiterhin den Abbruch bei `d_max(t) ≥ 2,00 m`.

**V8. Punkt 8, Forschungsfrage.** Bisher:

> Lässt sich für alle Bahnen, auch bei exakter Berührung, entscheiden, ob 2,00 m erreicht wird? Der Arbeitsbericht führt sie als Forschungsmeilenstein FM-1.

Neu:

> Forschungsmeilenstein FM-1 umfasst zwei Teile:
>
> - **FM-1a – Ob:** Lässt sich für alle Bahnen, auch bei exakter Berührung, entscheiden, ob 2,00 m erreicht wird?
> - **FM-1b – Wann:** Lässt sich für alle Bahnen der erste Zeitpunkt bestimmen, zu dem 2,00 m erreicht wird, oder die Verzögerung des Abbruchs ihm gegenüber begrenzen? Für das beschriebene Verfahren ist die Antwort nein. Offen ist, ob ein anderes Verfahren das leisten kann.

**V9. Punkt 9, Tabelle zur Abgrenzung.** In der Spalte „Exakter Grenzkontakt (FM-1)“ bisher:

> möglicherweise kein Abbruch, obwohl der exakte Wert 2,00 m erreicht

Neu:

> möglicherweise kein Abbruch oder ein Abbruch erst bei einem späteren Übertritt, obwohl der exakte Wert 2,00 m schon erreicht hat; die Verzögerung ist nicht allgemein begrenzt

**Zusatz, nicht notwendig:** Satz 2 aus Abschnitt 4 könnte in Punkt 5 ergänzt werden. Er zeigt, dass lange Verzögerungen nur bei fast streifender Annäherung oder unmittelbar vor dem Schrittende möglich sind.

#### 8. Auswirkungen

| Punkt | Auswirkung |
|---|---|
| numerischer Nachweis N1 bis N3 | bleibt gültig, keine dieser Aussagen verwendet Monotonie |
| akzeptierte vorzeitige Auslösung | unverändert höchstens `5 · 10⁻¹³ m` |
| `d_max` an der Halteposition | unverändert |
| Lage auf der Bahn gegenüber dem ersten Übertritt | Fall 1: höchstens `3,2 · 10⁻⁷ m` weiter. **Fall 2: keine allgemeine Schranke** |
| Laufzeit | unverändert, das Verfahren ändert sich nicht |
| QA-39 | Die Sollwerte gelten weiter. Bei a) und b) überquert die Ecke die Grenze mit weit mehr als `5,7 · 10⁻⁶ m/s`. Teil g) prüft nur räumlich und passt dazu |
| Testziel von QA-39 | „am ersten Zeitpunkt“ ist für fast streifende Bahnen mehr, als das Verfahren garantiert. Ein Hinweis in `product-entwurf-4.md` wäre sinnvoll, ist aber nicht Teil dieses Auftrags |

Die Optimierungsvorschläge O1 (gesichertes Vorwärtsschreiten) und O2 (Laufzeit bei exakt paralleler Fahrt) aus Fassung 1 bleiben unverbindlich und sind nicht Teil des Änderungsvorschlags.

#### 9. Konsistenzprüfung

| Nr. | Frage | Ergebnis |
|---:|---|---|
| 1 | Deckt der Beweis der räumlichen Schranke beide Fälle ab? | **Ja.** Beweisteil 2 behandelt Fall 2, Teil 3 behandelt Fall 1 |
| 2 | Ist jede zeitliche Aussage richtig begrenzt oder als unbegrenzt gekennzeichnet? | **Ja.** `δ` nur im Fall 1, keine Schranke im Fall 2, Satz 2 nur mit seiner Voraussetzung |
| 3 | Bleibt die vorzeitige Auslösung bei höchstens `5 · 10⁻¹³ m`? | **Ja.** Sie hängt nur vom Wert bei `τ*` ab |
| 4 | Sind D28, D30 und D40 richtig wiedergegeben? | **Ja,** mit `docs/decisions.md` verglichen. Eine Auslegungsfrage zu D40 steht unten |
| 5 | Passt FM-1 zu den neuen Erkenntnissen? | **Erst mit V8.** Die bisherige Fassung fragt nur, ob 2,00 m erreicht wird, nicht wann |

**Verhältnis zu den Entscheidungen:**

- **D28** verlangt, den ersten Zeitpunkt zu erkennen. Das Verfahren leistet das nicht für jede Bahn. D28 wird dadurch nicht geändert.
- **D30** verlangt den Abbruch bei `d_max(t) ≥ 2,00 m`. Das bleibt die Regel. Auch die Abweichungen nach oben sind Grenzen des Nachweises, keine neue Schwelle.
- **D40** lässt den numerischen Nachweis mit hergeleiteter Fehlergrenze für Stufe 1 genügen und hält den exakten Grenzkontakt als FM-1 offen. Die unbegrenzte Verzögerung im Fall 2 nennt D40 nicht ausdrücklich.
- **Die akzeptierte Toleranz** betrifft nur die vorzeitige Auslösung. Sie deckt einen verspäteten Abbruch nicht ab.

**Auslegungsfrage an den Projektinhaber:** Gilt D40 auch für die zeitlich nicht begrenzte Verzögerung im Fall 2? Der Product Manager hält das für naheliegend, weil sie aus demselben Band um 2,00 m entsteht wie der exakte Grenzkontakt. Entschieden ist es nicht.

#### 10. Weiterhin offene mathematische Fragen

1. **FM-1a:** Lässt sich für alle Bahnen entscheiden, ob 2,00 m erreicht wird, auch bei exakter Berührung?
2. **FM-1b:** Kann ein Verfahren für alle Bahnen den ersten Zeitpunkt bestimmen oder die Verzögerung begrenzen?
3. **Erreichbarkeit:** Kann eine Fahrt ab dem normalen Ausgangszustand in eine Lage wie in den Beispielen 1, 3 oder 4 kommen? Gezeigt ist es nur mit Prüfstart. Beispiel 2 gilt nur für reelle Zahlen.
4. **Ganze Fahrten:** Wie stark weicht die berechnete Fahrt über viele Schritte von der gedachten exakten Fahrt ab (G2)?

**Forschungsfortschritt:** Die räumliche Schranke ist jetzt ohne Monotonie für beide Fälle bewiesen. Für das beschriebene Verfahren ist gezeigt, dass es keine allgemeine zeitliche Schranke gibt. Satz 2 grenzt ein, unter welcher Voraussetzung es doch eine gibt.

**Grenzen der Beispiele:** Die exakten Werte wurden mit 70 bis 90 Dezimalstellen berechnet. Beispiele 3 und 4 zeigen das Verhalten des Rechenmodells des Product Managers. Eine andere Umsetzung kann im Bereich der letzten Nachkommastelle anders runden.

#### 11. Änderungen gegenüber Fassung 1

- Fall 1 und Fall 2 sind getrennt, mit je eigener Aussage zu Ort und Zeit. Fassung 1 erwähnte Fall 2 nur in einem Satz, und der Änderungsvorschlag nannte ihn nicht.
- Die Auswirkung auf die Halteposition war unvollständig. `3,2 · 10⁻⁷ m` gilt nur im Fall 1.
- Neu sind Beispiele 3 und 4, Satz 2, die Vergleichstabelle, die Konsistenzprüfung und die Auslegungsfrage zu D40.
- G4 und FM-1 sind genauer gefasst. Der Änderungsvorschlag ist vollständig neu geschrieben.

### Besprochen und entschieden

Keine neue Entscheidung.

### Annahmen und Vorschläge

- Änderungsvorschlag 1 mit V1 bis V9.
- Aufteilung von FM-1 in FM-1a und FM-1b als Vorschlag.

### Offene Punkte

1. Freigabe von Änderungsvorschlag 1.
2. Auslegung von D40 für Fall 2.
3. Die mathematischen Fragen aus Abschnitt 10 des Prüfberichts.
4. Die offenen Punkte der vorigen Einträge bestehen weiter.

### Rückfragen und Folgeentscheidungen

- Gilt D40 auch für die zeitlich nicht begrenzte Verzögerung im Fall 2?
- Soll Änderungsvorschlag 1 in `simulation-entwurf-4.md` übernommen werden?

### Änderungsbedarf an bestehenden Dateien

- `specs/simulation-entwurf-4.md`, 4.5: V1 bis V9.
- `specs/product-entwurf-4.md`, QA-39, Testziel: Hinweis auf fast streifende Bahnen, nur als Anregung.

### Testergebnisse

Keine Produkttests. Beispiele 3 und 4 wurden mit dem Rechenmodell und mit einer zweiten Rechnung auf 70 Dezimalstellen bestimmt, beide außerhalb des Repositorys.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur dieser Bericht geändert: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt (Stand `b4db0f6`, unverändert).
4. Vorschläge gekennzeichnet: erfüllt.
5. Spezifikationen und Entscheidungen unverändert: erfüllt, mit `git` verglichen.
6. Grenzen und offene Fragen dokumentiert: erfüllt.
7. Keine Produktentscheidung getroffen: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt. Er wurde nach den Rechnungen angelegt, nicht zu Sitzungsbeginn.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: #9 enthält den Prüfbericht, bleibt offen.

## 2027-01-02_14-33_product-manager_abbruchverfahren-abschluss

**Status:** abgeschlossen  
**Arbeitsauftrag (Wortlaut) und Bezug:**  
Bezug: D45; Eintrag `2027-01-02_14-21_product-manager_pruefbericht-abbruch-praezisieren`; Pull Request #9.

> Arbeitsauftrag: 2-Meter-Abbruchverfahren für Ausbaustufe 1 abschließen
> Adressat: Product Manager
> Projekt: DriveSim / SSM
> Branch: `agent/product-manager`
> Entscheidungsgrundlage: `docs/decisions.md` auf `main`, insbesondere D28, D30, D40 und D45
> Status: Verbindlicher Arbeitsauftrag – keine Freigabe der technischen Spezifikationen
> 1. Ziel
> Die Untersuchung der numerischen 2-Meter-Abbruchregel wird für Ausbaustufe 1 abgeschlossen.
> Der Projektinhaber hat mit D45 entschieden:
>
> * Die nachgewiesene räumliche Genauigkeit des bestehenden Verfahrens ist für Ausbaustufe 1 ausreichend.
> * Die fehlende allgemeine zeitliche Verzögerungsgrenze im Fall 2 wird als bekannte technische Einschränkung akzeptiert.
> * Diese Einschränkung ist kein Implementierungsblocker.
> * Weitere mathematische Untersuchungen und alternative Suchverfahren sind keine Voraussetzung für die Fertigstellung von Ausbaustufe 1.
>
> 2. Prüfbericht Fassung 2 abschließen
>
> 1. Fassung 2 des Prüfberichts bleibt als maßgeblicher Forschungs- und Prüfstand erhalten.
> 2. Fassung 1 bleibt unverändert archiviert.
> 3. Die Ergebnisse und Grenzen aus Fassung 2 müssen nachvollziehbar dokumentiert bleiben.
> 4. Keine weitere mathematische Untersuchung der offenen Fragen ist im Rahmen dieses Auftrags erforderlich.
>
> Insbesondere sind keine weiteren Beweise zur Erreichbarkeit der konstruierten Prüfstarts, zur zeitlichen Verzögerung oder zu alternativen Suchverfahren anzufertigen.
> 3. Simulation-Spezifikation aktualisieren
> Überarbeite ausschließlich `specs/simulation-entwurf-4.md` auf deiner Branch.
> Berücksichtige dabei den Änderungsvorschlag V1–V9 aus Prüfbericht Fassung 2, soweit er mit D45 vereinbar ist.
> Die Spezifikation muss insbesondere eindeutig dokumentieren:
>
> * Die räumliche Fehlergrenze von höchstens etwa `5,01 · 10⁻¹³ m` gilt unter den dokumentierten Voraussetzungen und Fehlerannahmen.
> * Die räumliche Schranke gilt für beide beschriebenen Fälle übersehener Übertritte.
> * Eine zeitliche Verzögerung kleiner als `δ` ist nur für mehrere Übertritte innerhalb desselben kleinsten Suchbereichs nachgewiesen.
> * Bei einem Übertritt in einem früheren, nur als frei eingestuften Suchbereich gibt es keine allgemeine zeitliche Verzögerungsgrenze.
> * Der Abbruch kann in einem späteren Schritt erfolgen oder ausbleiben.
> * Diese Einschränkung ist für Ausbaustufe 1 akzeptiert und kein Implementierungsblocker.
> * FM-1 bleibt als Forschungsfrage für spätere Ausbaustufen beziehungsweise projektübergreifende Forschung dokumentiert.
>
> Die technische Spezifikation muss dabei klar zwischen Produktregel und technischer Garantie unterscheiden.
> 4. Unveränderte Vorgaben
> Folgende Punkte dürfen durch diese Überarbeitung nicht verändert werden:
>
> * D28: Der erste Zeitpunkt innerhalb eines Zeitschritts bleibt die Produktregel.
> * D30: Abbruchbedingung bleibt `d_max(t) >= 2.00 m`.
> * D40 und D45: Die numerische Lösung und ihre akzeptierte Einschränkung gelten für Ausbaustufe 1.
> * Das bestehende Suchverfahren und seine Toleranzen bleiben unverändert.
> * Es wird kein alternatives Suchverfahren implementiert.
> * Die freigegebene Produktspezifikation `specs/product-stufe-1.1.md` bleibt unverändert.
> * `docs/decisions.md` auf `main` bleibt unverändert.
> * Die übrigen technischen Spezifikationen bleiben unverändert.
> * Keine Änderungen an README.
> * Keine Löschung oder Überschreibung älterer Entwürfe oder Prüfberichte.
>
> 5. QA-Abgrenzung
> Prüfe, ob die bestehende Beschreibung von QA-39 mit der dokumentierten technischen Einschränkung vereinbar ist.
> Die vorhandenen Prüffälle und ihre Ausgangsbedingungen bleiben erhalten. Falls eine Klarstellung erforderlich ist, darf sie ausschließlich die Aussagekraft der konkreten Tests erläutern. Es dürfen keine neuen Produktanforderungen entstehen.
> 6. Erwartete Ergebnisse
>
> 1. Unveränderte Archivierung von Prüfbericht Fassung 1 und Fassung 2.
> 2. Überarbeitete `specs/simulation-entwurf-4.md`.
> 3. Kurzer Änderungsbericht mit den vorgenommenen Anpassungen.
> 4. Bestätigung, dass Suchverfahren und Toleranzen nicht verändert wurden.
> 5. Bestätigung, dass D28, D30, D40 und D45 korrekt berücksichtigt wurden.
> 6. Auflistung eventuell verbleibender redaktioneller oder technischer Unklarheiten.
>
> 7. Definition of Done
> Der Auftrag ist abgeschlossen, wenn:
>
> * die Grenzen des numerischen Verfahrens verständlich und widerspruchsfrei dokumentiert sind;
> * die räumliche Genauigkeit und die fehlende allgemeine Zeitgarantie klar voneinander getrennt sind;
> * die Einschränkung ausdrücklich als für Ausbaustufe 1 akzeptiert gekennzeichnet ist;
> * keine weitere mathematische Untersuchung als Voraussetzung offen bleibt;
> * keine geschützten oder freigegebenen Dateien verändert wurden;
> * die Änderungen auf der Branch des Product Managers nachvollziehbar vorliegen.
>
> Wichtig: Dieser Auftrag bedeutet weder die Freigabe der Simulation-Spezifikation noch die Freigabe der übrigen technischen Spezifikationen. Die abschließende Prüfung und Freigabe bleibt dem Projektinhaber vorbehalten.

**Abbruchgrund und nächster Schritt:** Entfällt. Nächster Schritt ist die Prüfung und Freigabe durch den Projektinhaber.

### Erledigt

D45 steht auf `main` (`d7abba1`) und stimmt mit dem Auftrag überein. `simulation-entwurf-4.md` hat jetzt Version 0.4.2, Status weiter ENTWURF.

**Änderungsbericht**

| Vorschlag | Umgesetzt in | Anpassung wegen D45 |
|---|---|---|
| V1 | 4.5, Einordnung | zusätzlich eine Tabelle, die Produktregel, technische Garantie und akzeptierte Einschränkung trennt |
| V2, V3 | 4.5, Punkt 2 | keine |
| V4 | 4.5, Punkt 2, Satz zur räumlichen Schranke | Start jenseits der Grenze ausdrücklich ausgenommen |
| V5 | 4.5, Punkt 5 | Einschränkung in Fall 2 als akzeptiert gekennzeichnet; Verweis auf Fassung 2 |
| V6 | 4.5, Punkt 7 | keine |
| V7 | 4.5, Punkt 8, G4 | als akzeptiert gekennzeichnet |
| V8 | 4.5, Punkt 8, FM-1a und FM-1b | für spätere Stufen oder übergreifende Forschung; keine Voraussetzung für Stufe 1 |
| V9 | 4.5, Punkt 9 | Stand nach D45 ergänzt |

Zusätzlich angepasst: 4.4, Schritt 3 (Verweis auf die Grenzen), 4.5, Punkt 4 (Verhältnis von `5,01 · 10⁻¹³ m` zu `2 · 10⁻¹² m`), Abschnitt 7 (Aussagekraft von QA-39), Abschnitt 8 und der Dokumentkopf.

**QA-39:** Die Beschreibung ist mit der Einschränkung vereinbar. Bei F1 bis F6 überquert die Ecke die Grenze mit mindestens 0,03 m/s, also nicht streifend. Erläutert wurde nur die Aussagekraft, in `simulation-entwurf-4.md`, Abschnitt 7.

**Bestätigungen**

- Suchverfahren und Toleranzen sind unverändert: Ablauf, 20 und 24 Halbierungen, `M`, `ρ`, `ε_sim`, N1 bis N3 sowie die Grenze der vorzeitigen Auslösung. Prüffälle F1 bis F10 und Sollwerte sind wortgleich.
- D28 und D30 bleiben die Produktregel. D40 und D45 sind als Grundlage des Nachweises und der akzeptierten Einschränkung eingetragen.
- Prüfbericht Fassung 1 und Fassung 2 sind unverändert erhalten.
- Nicht verändert: `product-stufe-1.1.md`, `docs/decisions.md`, README, die vier anderen technischen Spezifikationen, ältere Entwürfe.

### Besprochen und entschieden

- D45, vom Projektinhaber entschieden und selbst eingetragen. Sie beantwortet die Auslegungsfrage zu D40 aus dem vorigen Eintrag.

### Annahmen und Vorschläge

Keine neuen Vorschläge.

### Offene Punkte

Verbleibende Unklarheiten, keine davon ist eine mathematische Voraussetzung für Stufe 1:

1. **Redaktionell:** `product-entwurf-4.md` nennt als Grundlage D1 bis D44 und kennt die Kennzeichnung `[E: D45]` nicht. Sie ist deshalb in `simulation-entwurf-4.md` selbst erklärt.
2. **Redaktionell:** Das Testziel von QA-39 in `product-entwurf-4.md` sagt „am ersten Zeitpunkt“. Die Erläuterung dazu steht nur in `simulation-entwurf-4.md`.
3. **Technisch, Laufzeit:** Die Angabe „höchstens rund 1.000 Lageberechnungen“ in 4.5 gilt nur für die dortige Stichprobe. Bei exakt paralleler Fahrt weniger als `10⁻¹² m` unter der Grenze waren es im Rechenmodell 1.048.577, rund 0,18 s je Schritt. Praktisch ist das nur mit gezieltem Prüfstart zu erwarten.
4. **Redaktionell:** Der letzte Absatz zum rechnerischen Beleg in 4.5 lässt ein anderes, gleichwertig nachgewiesenes Verfahren zu. Er stammt aus einer früheren Fassung und wurde nicht geändert. Für Stufe 1 ist nach dem Auftrag kein anderes Verfahren vorgesehen.

Außerdem offen: Freigabe der fünf technischen Spezifikationen und ihre endgültigen Dateinamen.

### Rückfragen und Folgeentscheidungen

Keine, die die Umsetzung aufhält.

### Änderungsbedarf an bestehenden Dateien

- `specs/product-entwurf-4.md`: Punkte 1 und 2 oben, nur redaktionell.

### Testergebnisse

Keine Produkttests. Die Prüfung der Entwürfe auf Nummern, Verweise, Tabellen und Abdeckung ergab keine Abweichung.

### Selbstprüfung

1. Arbeitsauftrag im Bericht: erfüllt.
2. Nur `simulation-entwurf-4.md` und dieser Bericht geändert: erfüllt.
3. `main` zu Sitzungsbeginn gemergt: erfüllt (Stand `d7abba1`).
4. Vorschläge gekennzeichnet: erfüllt.
5. Geschützte Dateien unverändert: erfüllt, mit `git` verglichen.
6. Grenzen und offene Fragen dokumentiert: erfüllt.
7. Keine Produktentscheidung und keine Freigabe: erfüllt.
8. Fremde Rollenanweisungen: nicht gelesen.
9. Bericht vollständig und committet: erfüllt. Er wurde nach der Überarbeitung angelegt, nicht zu Sitzungsbeginn.
10. Folgesitzung kann ohne undokumentierten Kontext weiterarbeiten: erfüllt.
11. Pull Request: #9 aktualisiert, bleibt offen.
