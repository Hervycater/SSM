# Produktspezifikation – Ausbaustufe 1: Fahren

<small>**Status: ENTWURF – NICHT FREIGEGEBEN // vom Projektinhaber überarbeitet**</small>

**Dokument:** `specs/product-stufe-1-entwurf.md`  
**Geltungsbereich:** DriveSim, Ausbaustufe 1 „Fahren“  
**Referenzgrundlage:** `main`, README-Stand zum Sitzungsbeginn  
**Verbindlichkeit:** Dieser Entwurf ist eine Entscheidungsgrundlage. Er ist keine Freigabe und darf nicht als alleinige Implementierungsgrundlage verwendet werden.

## 1. Zweck und Leseschlüssel

Diese Spezifikation beschreibt den aus Nutzersicht sichtbaren Produktumfang der ersten Ausbaustufe. Sie grenzt ihn von späteren Ausbaustufen ab und formuliert beobachtbare Anforderungen für die spätere Konkretisierung, Umsetzung und unabhängige QA-Prüfung.

Jede Aussage ist einer der folgenden Kategorien zugeordnet:

- **[README-VORGABE]**: ausdrücklich in der README für Ausbaustufe 1 beschrieben.
- **[PRODUKTVORSCHLAG]**: Vorschlag des Product Managers zur Vervollständigung oder Prüfbarkeit. Er wird erst durch Entscheidung und Freigabe des Projektinhabers verbindlich.
- **[OFFENE ENTSCHEIDUNG]**: Die vorhandenen verbindlichen Unterlagen geben keine ausreichende Antwort. Der Projektinhaber muss entscheiden oder die Entscheidung ausdrücklich delegieren.

Eine offene Entscheidung darf weder von Simulation noch UI noch QA stillschweigend ersetzt werden. Entwurfsdateien anderer Art und Prüfaspekte aus Rollenanweisungen sind keine freigegebenen Produktanforderungen.

## 2. Produktziel und Nutzererlebnis

### 2.1 Produktziel

**[README-VORGABE]** Nach Abschluss von Ausbaustufe 1 kann der Projektinhaber DriveSim im Browser öffnen und ein einzelnes Fahrzeug auf einer dreispurigen, endlosen Straße manuell mit der Tastatur steuern. Das Fahrzeug kann vorwärts und rückwärts fahren, bremsen und lenken. Das Verlassen der Straße wird von der Simulation erkannt.

### 2.2 Erwartetes Erlebnis

**[PRODUKTVORSCHLAG]** Der Projektinhaber soll ohne Quellcodeänderung:

1. die Anwendung starten und eine eindeutig erkennbare dreispurige Straße mit genau einem steuerbaren Fahrzeug sehen;
2. die vorgesehenen Tastatureingaben ausführen und unmittelbar eine dazu passende Fahrzeugreaktion beobachten;
3. das Fahrzeug in Vorwärts- und Rückwärtsrichtung bewegen, abbremsen und seine Fahrtrichtung seitlich beeinflussen können;
4. erkennen können, dass die Straße auch bei fortgesetzter Fahrt nicht an einem sichtbaren Ende abbricht;
5. eine Fahrt so ausführen können, dass das Fahrzeug die Straße verlässt, und feststellen können, dass dieser Zustand tatsächlich erkannt wird.

Die konkrete Darstellung, die konkrete Tastenbelegung und die Form der Rückmeldung bei erkannter Straßenüberschreitung sind noch nicht festgelegt. Siehe Abschnitt 11.

### 2.3 Erfolg aus Produktsicht

**[PRODUKTVORSCHLAG]** Stufe 1 ist produktseitig erfolgreich, wenn sämtliche Muss-Anforderungen aus Abschnitt 5 erfüllt und die zugehörigen Abnahmekriterien aus Abschnitt 9 anhand einer freigegebenen Konkretisierung prüfbar bestanden sind. Eine bloß statische Darstellung von Straße und Fahrzeug reicht nicht aus: Die manuelle Steuerung und die Erkennung des Straßenverlassens müssen tatsächlich funktionieren.

Es gibt in der README kein zahlenbasiertes Erfolgskriterium für Stufe 1. Das dort vorgeschlagene Kriterium von mindestens 8 erfolgreichen Testfahrten aus 10 über jeweils 60 Sekunden gehört zum späteren Lernziel nach dem Training und ist ausdrücklich **kein** Abnahmekriterium für Stufe 1.

## 3. Umfang

### 3.1 Muss-Funktionen

| ID | Kategorie | Anforderung |
|---|---|---|
| P1-001 | README-VORGABE | Das Produkt stellt eine Straße mit genau drei Fahrspuren dar. |
| P1-002 | README-VORGABE | Die Straße ist in Fahrtrichtung endlos; während der vorgesehenen Fahrt darf kein Straßenende erreicht oder eingeblendet werden. |
| P1-003 | README-VORGABE | Das Produkt enthält genau ein vom Nutzer steuerbares Fahrzeug. |
| P1-004 | README-VORGABE | Das Fahrzeug kann durch Nutzereingabe vorwärts fahren. |
| P1-005 | README-VORGABE | Das Fahrzeug kann durch Nutzereingabe rückwärts fahren. |
| P1-006 | README-VORGABE | Das Fahrzeug kann durch Nutzereingabe bremsen. |
| P1-007 | README-VORGABE | Das Fahrzeug kann durch Nutzereingabe gelenkt werden. |
| P1-008 | README-VORGABE | Das Verlassen der Straße durch das gesteuerte Fahrzeug wird erkannt. |
| P1-009 | README-VORGABE | Die Stufe wird im Browser beurteilt; das Ergebnis muss dort ausführbar und beobachtbar sein. |

### 3.2 Produktvorschläge zur Konkretisierung

Die folgenden Punkte sind Vorschläge, keine bereits beschlossenen Anforderungen:

- **[PRODUKTVORSCHLAG]** Die Straße besitzt über die gesamte Fahrt eine gleichbleibende Anzahl von drei Spuren. Eine Änderung der Straßenbreite oder Spuranzahl ist nicht Teil der Stufe.
- **[PRODUKTVORSCHLAG]** Es gibt keine weiteren Verkehrsteilnehmer oder bewegten Fahrzeuge. Das einzige Fahrzeug ist das vom Nutzer gesteuerte Fahrzeug.
- **[PRODUKTVORSCHLAG]** Die Eingabe wirkt während der Fahrt und nicht nur als einmaliger Startbefehl. Das genaue Verhältnis von Tastendruckdauer und Fahrzeugreaktion wird in der UI- und Fahrzeugspezifikation festgelegt.
- **[PRODUKTVORSCHLAG]** Die Erkennung des Straßenverlassens wird als eigener, von der Simulation gelieferter Zustand oder als eindeutig abfragbares Ereignis bereitgestellt. Die UI darf diese Erkennung nicht selbst anhand einer Bildschätzung berechnen.
- **[PRODUKTVORSCHLAG]** Die Oberfläche zeigt die Erkennung so an, dass der Projektinhaber sie ohne Entwicklertools nachvollziehen kann. Form, Text und Dauer der Anzeige bleiben offen.

## 4. Nutzerinteraktionen

### 4.1 Erforderliche Interaktionsarten

**[README-VORGABE]** Der Nutzer muss die folgenden Aktionen über die Tastatur auslösen können:

- Vorwärtsfahren.
- Rückwärtsfahren.
- Bremsen.
- Lenken.

**[PRODUKTVORSCHLAG]** Für jede Aktion muss die UI eine eindeutige, dokumentierte Tasteneingabe bereitstellen. Die Eingabe muss an die Simulation weitergegeben werden; die Oberfläche darf die Fahrzeugbewegung nicht selbst berechnen.

### 4.2 Noch nicht festgelegte Interaktionsdetails

**[OFFENE ENTSCHEIDUNG]** Die README benennt keine konkreten Tasten. Zu entscheiden sind insbesondere:

- Welche Taste oder Tastenkombination löst Vorwärtsfahren aus?
- Welche Taste oder Tastenkombination löst Rückwärtsfahren aus?
- Welche Taste oder Tastenkombination löst Bremsen aus?
- Welche Taste oder Tastenkombination lenkt nach links beziehungsweise rechts?
- Sind gleichzeitige Eingaben zulässig, insbesondere Lenken plus Beschleunigen oder Bremsen?
- Was geschieht, wenn Vorwärts- und Rückwärtseingabe gleichzeitig anliegen?
- Wirkt eine Eingabe solange die Taste gehalten wird, oder wird ein einmaliger Befehl ausgelöst?
- Wie wird eine Eingabe beendet, wenn die Taste losgelassen wird?
- Was geschieht, wenn der Browser-Tab oder das Fenster während eines gehaltenen Tastendrucks den Fokus verliert?

**[OFFENE ENTSCHEIDUNG]** Die README fordert Tastatursteuerung, aber keine Maus- oder Touchsteuerung. Ob diese zusätzlich angeboten werden soll, ist nicht entschieden. Sie ist für den Mindestumfang nicht vorausgesetzt.

## 5. Erwartetes Produktverhalten

Die nachstehenden Aussagen unterscheiden zwischen belegtem Verhalten und den noch zu entscheidenden Details.

### 5.1 Straße und Spuren

- **[README-VORGABE]** Die Straße hat drei Fahrspuren.
- **[README-VORGABE]** Die Straße ist endlos.
- **[PRODUKTVORSCHLAG]** Eine fortgesetzte Vorwärts- oder Rückwärtsfahrt darf nicht dazu führen, dass das sichtbare Straßenstück erschöpft ist oder ein Straßenende erscheint.
- **[OFFENE ENTSCHEIDUNG]** Es ist festzulegen, wie die Straße relativ zum Fahrzeug dargestellt wird (zum Beispiel bewegte Straße oder bewegte Fahrzeugposition), welche Spurbreite und Straßenbreite gelten und wie die Fahrbahnbegrenzung visuell markiert wird.
- **[OFFENE ENTSCHEIDUNG]** Es ist zu entscheiden, ob die Straße ausschließlich gerade verläuft oder ob Kurven Teil der Stufe sind. Die README legt keine Kurven fest; daher werden Kurven hier nicht als Muss-Anforderung aufgenommen.

### 5.2 Fahrzeugbewegung und Lenkung

- **[README-VORGABE]** Das Fahrzeug kann vorwärts und rückwärts fahren, bremsen und lenken.
- **[PRODUKTVORSCHLAG]** Vorwärts- und Rückwärtseingabe müssen jeweils eine Bewegung in der entsprechenden Fahrtrichtung auslösen.
- **[PRODUKTVORSCHLAG]** Bremsen muss die vorhandene Fahrzeuggeschwindigkeit verringern. Die konkrete Verzögerung und das Verhalten bei Stillstand müssen als Fahrphysikwerte festgelegt werden.
- **[PRODUKTVORSCHLAG]** Lenken muss die seitliche Fahrbewegung beziehungsweise Fahrtrichtung des Fahrzeugs beeinflussen. Das Fahrzeug muss dadurch grundsätzlich die Möglichkeit haben, die Fahrbahn seitlich zu verlassen.
- **[OFFENE ENTSCHEIDUNG]** Höchstgeschwindigkeit, Beschleunigung, Verzögerung, Lenkgeschwindigkeit, Trägheit, Reibung und Verhalten im Stillstand sind nicht in der README festgelegt.
- **[OFFENE ENTSCHEIDUNG]** Es ist festzulegen, ob das Fahrzeug im Stand lenken kann und ob die Lenkung bei Rückwärtsfahrt gleich oder anders wirkt als bei Vorwärtsfahrt.
- **[OFFENE ENTSCHEIDUNG]** Es ist festzulegen, ob das Fahrzeug eine sichtbare Fahrzeugausrichtung (Drehung) hat und welche Bedeutung diese für die Bewegung hat.

### 5.3 Verlassen der Straße

- **[README-VORGABE]** Das Verlassen der Straße wird erkannt.
- **[PRODUKTVORSCHLAG]** Die Erkennung muss auf dem tatsächlichen Simulationszustand beruhen und darf nicht ausschließlich aus der gerenderten Darstellung abgeleitet werden.
- **[PRODUKTVORSCHLAG]** Die Erkennung muss für QA über den Simulationszustand oder ein eindeutig definiertes Ereignis prüfbar sein.
- **[OFFENE ENTSCHEIDUNG]** Die Fahrbahnbegrenzung ist noch zu definieren: zählt bereits das Überschreiten mit einem Teil des Fahrzeugs, erst das vollständige Verlassen oder eine andere geometrische Bedingung?
- **[OFFENE ENTSCHEIDUNG]** Es ist zu entscheiden, ob das Verlassen über den linken und rechten Fahrbahnrand gleichermaßen erkannt wird.
- **[OFFENE ENTSCHEIDUNG]** Es ist zu entscheiden, ob Rückwärtsfahrt über den Straßenrand ebenfalls als Verlassen gilt.
- **[OFFENE ENTSCHEIDUNG]** Es ist zu entscheiden, ob der Erkennungszustand dauerhaft bestehen bleibt, bei Rückkehr auf die Straße zurückgesetzt wird oder als einmaliges Ereignis gemeldet wird.
- **[OFFENE ENTSCHEIDUNG]** Es ist zu entscheiden, wie die Erkennung dem Nutzer angezeigt wird.
- **Wichtige Abgrenzung:** Die README fordert Erkennung, aber keine automatische Bremsung, kein Zurücksetzen, keinen Neustart und keinen Abbruch der Fahrt. Keine dieser Reaktionen wird daher als Anforderung aufgenommen.

### 5.4 Start, Ende und Unterbrechung einer Fahrt

- **[README-VORGABE]** Die Anwendung muss im Browser beurteilt werden können.
- **[OFFENE ENTSCHEIDUNG]** Die README definiert nicht, ob es einen Startknopf, Pauseknopf, Resetknopf oder eine automatische Startsequenz geben soll.
- **[OFFENE ENTSCHEIDUNG]** Die README definiert nicht, ob eine Fahrt nach erkanntem Straßenverlassen weiterläuft oder beendet wird.
- **[OFFENE ENTSCHEIDUNG]** Es ist festzulegen, ob und wie eine neue Fahrt begonnen wird.
- **[PRODUKTVORSCHLAG]** Ein Mindestablauf sollte ohne Entwicklertools möglich sein: Anwendung öffnen, Fahrt starten (falls nicht automatisch), Fahrzeug steuern und Straßenverlassen erkennen. Die genaue Start- und Neustartbedienung muss der Projektinhaber festlegen.

## 6. Nicht-Ziele und ausdrückliche Abgrenzung

Die folgenden Funktionen gehören **nicht** zu Ausbaustufe 1:

| Funktion | Abgrenzung |
|---|---|
| Zufälliger Verkehr und andere Fahrzeuge | Kein anderes Fahrzeug wird erzeugt oder bewegt. |
| Unfallerkennung zwischen Fahrzeugen | Es gibt keine anderen Fahrzeuge; Kollisionen zwischen Fahrzeugen sind nicht Teil dieser Stufe. |
| Sensorik und Sensorstrahlen | Das Fahrzeug misst keine Abstände und zeigt keine Sensorstrahlen. |
| Neuronales Netz | Es gibt keine automatische Steuerung durch ein neuronales Netz. |
| Automatisches Fahren und Training | Das Fahrzeug fährt ausschließlich durch manuelle Nutzereingaben. |
| Generationen, Fitness und Lernkurven | Es werden keine Kandidaten bewertet und keine Lernfortschritte berechnet oder angezeigt. |
| Speichern und Laden von Netzen | Es gibt keine Netzdateien und keine Netz-Import-/Exportfunktion. |

Weitere Abgrenzungen:

- **[PRODUKTVORSCHLAG]** Keine Gegner, Hindernisse, Gebäude, Dekorationselemente, Punkte, Missionen oder Level, sofern sie nicht für die Darstellung der Straße und des einen Fahrzeugs zwingend erforderlich sind.
- **[PRODUKTVORSCHLAG]** Keine Benutzerkonten, Cloud-Synchronisierung, Online-Mehrspielerfunktion oder Veröffentlichung/Hosting als Produktanforderung.
- **[PRODUKTVORSCHLAG]** Keine Leistungs- oder Lernzielbewertung nach dem in der README genannten Kriterium von 8/10 Testfahrten. Dieses Kriterium bezieht sich auf das spätere trainierte Fahrzeug.
- **[OFFENE ENTSCHEIDUNG]** Ob eine Anzeige von Geschwindigkeit oder Fahrtrichtung für die Beurteilung nötig ist, ist nicht festgelegt. Sie ist daher keine Muss-Funktion dieses Entwurfs.

## 7. Qualitäts- und Produktgrenzen

- **[README-VORGABE]** Die Anwendung wird im Browser beurteilt.
- **[PRODUKTVORSCHLAG]** Die UI zeigt Straße und Fahrzeug anhand des von der Simulation gelieferten Zustands. Sie erfindet oder korrigiert keine Simulationswerte.
- **[PRODUKTVORSCHLAG]** Die Simulation stellt Fahrzustand und Erkennung des Straßenverlassens so bereit, dass die UI diese Informationen darstellen kann, ohne selbst Fahrphysik oder Erkennungslogik zu implementieren.
- **[OFFENE ENTSCHEIDUNG]** Unterstützte Browser, Mindestauflösung, Skalierung, Sprache der Oberfläche und Verhalten bei Größenänderung des Browserfensters müssen festgelegt werden.
- **[OFFENE ENTSCHEIDUNG]** Die technische README nennt Canvas 2D und lokale Ausführung mit Node.js ab Version 22 als Vorschläge. Diese technischen Punkte sind noch nicht in `docs/decisions.md` entschieden und werden in dieser Produktspezifikation nicht als verbindliche Produktanforderungen festgeschrieben.

## 8. Abhängigkeiten zu anderen Spezifikationen

Die folgenden Abhängigkeiten beschreiben, welche Dokumente die Produktanforderungen später konkretisieren müssen. Sie erklären keine der derzeit leeren oder als Entwurf markierten Dateien für verbindlich.

| Spezifikation | Benötigte Konkretisierung für Stufe 1 | Produktanforderungen |
|---|---|---|
| `specs/simulation.md` | Simulationszustand, Befehle für Vorwärts-/Rückwärtsfahrt, Bremsen und Lenken; Darstellung des Straßenverlassens als Zustand/Ereignis; Zeit- und Zustandsübergänge; schreibgeschützte Übergabe an UI | P1-004 bis P1-008 |
| `specs/road.md` | Drei Spuren, Fahrbahngeometrie, Straßenränder, Definition der Endlosigkeit und Verhalten bei sehr langer Fahrt | P1-001, P1-002, P1-008 |
| `specs/car.md` | Fahrzeugzustand und Geometrie; Fahrtrichtung; Vorwärts-/Rückwärtsbewegung; Bremsen; Lenkung; relevante Grenzfälle; geometrische Grundlage für Straßenverlassen | P1-003 bis P1-008 |
| `specs/ui.md` | Browseransicht; Darstellung von Straße und Fahrzeug; Tastaturbelegung; Tastendruck und Loslassen; gleichzeitige Eingaben; Fokusverlust; Anzeige der Erkennung; Start-/Pause-/Reset-Verhalten, falls beschlossen | P1-003 bis P1-009 |
| `specs/product.md` | Falls als übergreifender Produktrahmen vorgesehen: Querschnittsregeln zu Einheiten, Zeitangaben und Zustandsbegriffen | alle betroffenen Schnittstellen |

**Reihenfolge und Schnittstellen:** Die README sieht vor, dass die Simulation zuerst in `main` verfügbar gemacht wird und die UI anschließend darauf aufbaut. Die Simulation/UI-Kommunikation erfolgt laut README ausschließlich über `app/simulation/index.mjs`; die genauen Namen, Felder und Einheiten gehören in `specs/simulation.md`. Diese technische Vorgabe ist bei der späteren Konkretisierung zu berücksichtigen, aber nicht durch diesen Produktentwurf zu implementieren.

## 9. Erfolgskriterien und Abnahmekriterien

### 9.1 Produkt-Erfolgskriterien

Stufe 1 erreicht ihr Produktziel erst, wenn:

1. die Browseranwendung eine dreispurige Straße und genau ein steuerbares Fahrzeug bereitstellt;
2. alle vier Fahrinteraktionen (vorwärts, rückwärts, bremsen, lenken) tatsächlich eine passende Reaktion in der Simulation auslösen;
3. die Straße während fortgesetzter Fahrt nicht sichtbar endet;
4. ein tatsächliches Verlassen der Straße von der Simulation erkannt wird;
5. der Projektinhaber die Funktionen im Browser ohne Änderung des Quellcodes bedienen und beurteilen kann.

Es werden keine numerischen Fahrleistungsziele vorgeschlagen, solange Geschwindigkeit, Beschleunigung, Lenkparameter, Testdauer und weitere dafür erforderliche Werte nicht entschieden sind.

### 9.2 Abnahmekriterien – Prüfschritte

Die folgenden Kriterien beschreiben den erforderlichen Prüfumfang. Kriterien mit noch offenen Sollwerten sind erst nach Entscheidung und Ergänzung der jeweiligen Schnittstellenspezifikation abschließend ausführbar.

| ID | Prüfschritt | Erwartetes beobachtbares Ergebnis | Status |
|---|---|---|---|
| AC1 | Anwendung gemäß dem freigegebenen Startverfahren öffnen | Die Anwendung wird im Browser ohne erforderliche Quellcodeänderung gestartet und zeigt die Fahransicht. | Teilweise prüfbar; Startverfahren offen |
| AC2 | Fahransicht vor einer Eingabe ansehen | Eine Straße mit genau drei Fahrspuren und genau einem steuerbaren Fahrzeug ist vorhanden. | Prüfvorschlag auf Basis P1-001 und P1-003 |
| AC3 | Vorwärts-Eingabe ausführen | Das Fahrzeug bewegt sich in Vorwärtsrichtung. | Tastenbelegung und Sollverhalten bei Eingabedauer offen |
| AC4 | Rückwärts-Eingabe ausführen | Das Fahrzeug bewegt sich in Rückwärtsrichtung. | Tastenbelegung und Sollverhalten bei Eingabedauer offen |
| AC5 | Bei vorhandener Bewegung bremsen | Die Fahrzeuggeschwindigkeit nimmt gemäß dem später festgelegten Bremsverhalten ab. | Bremsparameter und Testgrenzwerte offen |
| AC6 | Lenkeingabe nach links und rechts ausführen | Die Fahrzeugbewegung beziehungsweise Fahrtrichtung wird in die jeweils festgelegte Richtung beeinflusst. | Tastenbelegung und Lenkmodell offen |
| AC7 | Vorwärtsfahrt über die festgelegte Mindestprüfdauer oder Mindeststrecke ausführen | Es erscheint kein Straßenende; die dreispurige Straße bleibt kontinuierlich vorhanden. | Prüfdauer/-strecke und Endlosigkeitsnachweis offen |
| AC8 | Rückwärtsfahrt über die festgelegte Mindestprüfdauer oder Mindeststrecke ausführen | Es erscheint kein Straßenende; die Straße bleibt kontinuierlich vorhanden. | Prüfdauer/-strecke und Endlosigkeitsnachweis offen |
| AC9 | Fahrzeug kontrolliert über den festgelegten Fahrbahnrand bewegen | Die Simulation meldet das Straßenverlassen gemäß der festgelegten geometrischen Definition. | Grenze, Erkennungszeitpunkt und Ereignissemantik offen |
| AC10 | Erkennungszustand in der Browseransicht prüfen | Der Projektinhaber kann erkennen, dass das Straßenverlassen festgestellt wurde. | Anzeigeform und Rückmeldung offen |
| AC11 | Prüfen, ob weitere Fahrzeuge, Verkehr, Sensoren oder Lernfunktionen vorhanden sind | Keine dieser ausdrücklich ausgeschlossenen Funktionen ist Teil der Stufe. | Prüfvorschlag auf Basis Abschnitt 6 |

### 9.3 QA-Ausführbarkeit

QA kann die Muss-Anforderungen erst dann als verbindliche Abnahmetests formulieren, wenn die offenen Sollwerte und Verhaltensregeln in den dafür vorgesehenen Schnittstellenspezifikationen konkretisiert und durch den Projektinhaber freigegeben wurden.

Insbesondere darf QA ohne Entscheidung keine Grenzwerte für Geschwindigkeit, Bremsweg, Lenkreaktion, Straßenbegrenzung, Mindestdauer der Endlosigkeitsprüfung oder Erkennungsverzögerung erfinden. Solange diese Angaben fehlen, sind die betroffenen Tests als nicht vollständig spezifiziert beziehungsweise nicht ausführbar zu dokumentieren – nicht durch geschätzte Werte zu ersetzen.

## 10. Vorgeschlagene Abnahmeregel

**[PRODUKTVORSCHLAG – ENTSCHEIDUNG ERFORDERLICH]** Der Projektinhaber nimmt Ausbaustufe 1 erst ab, wenn:

- alle Muss-Anforderungen P1-001 bis P1-009 umgesetzt sind;
- alle nach Freigabe ausführbaren Abnahmekriterien AC1 bis AC11 bestanden sind;
- keine abnahmerelevanten QA-Befunde offen sind;
- die Browser-Vorführung die manuelle Steuerung und die Erkennung des Straßenverlassens nachvollziehbar zeigt;
- keine Funktion aus den Nicht-Zielen versehentlich als Bestandteil der Stufe eingeführt wurde.

Die Abnahmeentscheidung und die Freigabe trifft ausschließlich der Projektinhaber. Dieser Vorschlag nimmt die Entscheidung nicht vorweg.

## 11. Offene Produktentscheidungen des Projektinhabers

Die folgenden Fragen müssen vor einer vollständigen Freigabe beantwortet werden. Sie sind nummeriert, damit sie im Bericht referenziert werden können.

| Nr. | Priorität | Betroffene Spezifikation | Offene Entscheidung |
|---|---|---|---|
| D1 | Blockierend | `specs/ui.md` | Welche konkreten Tasten steuern Vorwärtsfahrt, Rückwärtsfahrt, Bremsen sowie Links-/Rechtslenken? |
| D2 | Blockierend | `specs/ui.md`, `specs/car.md` | Wirken Eingaben solange eine Taste gehalten wird? Wie werden Tastendruck, Loslassen und gleichzeitige Eingaben behandelt? |
| D3 | Blockierend | `specs/car.md` | Welche Fahrphysikwerte gelten (Beschleunigung, Höchstgeschwindigkeit, Bremswirkung, Lenkgeschwindigkeit, Trägheit)? |
| D4 | Blockierend | `specs/road.md`, `specs/car.md` | Wie sind Fahrbahnrand und Fahrzeuggeometrie definiert, und ab welchem geometrischen Zustand gilt die Straße als verlassen? |
| D5 | Blockierend | `specs/simulation.md`, `specs/ui.md` | Wird Straßenverlassen als fortbestehender Zustand oder einmaliges Ereignis gemeldet? Wann wird es zurückgesetzt? |
| D6 | Blockierend | `specs/ui.md` | Wie wird das erkannte Straßenverlassen für den Nutzer sichtbar? |
| D7 | Zu klären | `specs/simulation.md`, `specs/ui.md` | Läuft die Fahrt nach erkanntem Straßenverlassen weiter, wird sie angehalten oder wird eine andere Reaktion ausgelöst? Die README entscheidet das nicht. |
| D8 | Zu klären | `specs/ui.md` | Startet die Simulation automatisch oder über eine Startaktion? Sind Pause und Neustart Bestandteil der ersten Stufe? |
| D9 | Zu klären | `specs/road.md` | Ist die Straße in Stufe 1 ausschließlich gerade, oder sind Kurven vorgesehen? |
| D10 | Zu klären | `specs/road.md`, `specs/ui.md` | Welche Mindestdauer oder Mindeststrecke dient QA als endlicher Prüfnachweis für die endlose Straße? |
| D11 | Zu klären | `specs/ui.md` | Welche Browser, Bildschirmgrößen, Sprache und Eingabegeräte werden unterstützt? |
| D12 | Zu klären | `specs/ui.md` | Soll eine sichtbare Geschwindigkeits- oder Richtungsanzeige Bestandteil der ersten Stufe sein? |
| D13 | Zu klären | `specs/car.md` | Kann das Fahrzeug im Stillstand lenken? Wie wirkt Lenken bei Rückwärtsfahrt? |
| D14 | Zu klären | `specs/ui.md` | Wie reagiert die Steuerung bei Fokusverlust des Browserfensters, damit keine Eingabe unbeabsichtigt aktiv bleibt? |

### 11.1 Funktionen aus späteren Stufen

**[README-VORGABE]** Verkehr, Sensoren, Lernen und Speichern/Laden sind späteren Stufen zugeordnet. **[OFFENE ENTSCHEIDUNG]** Sollte der Projektinhaber entgegen der beschriebenen Stufenabgrenzung eine dieser Funktionen bereits in Stufe 1 wünschen, ist dafür ein ausdrücklicher Änderungsentscheid am Produktumfang erforderlich. Der Product Manager empfiehlt, keine davon als Voraussetzung für manuelles Fahren aufzunehmen.

## 12. Änderungs- und Freigaberegel

Dieser Text ist ein neuer Spezifikationsentwurf. Er ändert keine bestehende Spezifikation und ersetzt insbesondere nicht `specs/product.md`.

Entscheidungstabelle **Vom Projektinhaber beantwortet** – Ausbaustufe 1

**D1 – Tastatursteuerung**

Entschieden

Element	Festlegung
Primäre Steuerung	WASD
Alternative Steuerung	Pfeiltasten
Vorwärts	W oder ↑
Rückwärts	S oder ↓
Linkslenken	A oder ←
Rechtslenken	D oder →
Bremsen	Leertaste
Verbindliche Anforderungen:
- Beide Steuerungsmöglichkeiten müssen gleichwertig funktionieren.
- Der Nutzer kann zwischen WASD und Pfeiltasten wechseln, ohne Einstellungen verändern zu müssen.
- Die Leertaste ist unabhängig von der gewählten Steuerungsmethode die Bremse.
- Die Benutzeroberfläche muss die verfügbaren Steuerungsmöglichkeiten verständlich darstellen.

**D2 – Gleichzeitige Tastatureingaben**

Entschieden

Tastatureingaben bleiben aktiv, solange die jeweilige Taste gedrückt gehalten wird. Beim Loslassen endet die entsprechende Eingabe.

Mehrere Eingaben dürfen gleichzeitig verarbeitet werden. Dabei gelten folgende Regeln:
Gleichzeitige Eingaben	Verbindliches Verhalten
Vorwärts + Rückwärts	Beide Antriebsbefehle heben sich auf.
Links + Rechts	Beide Lenkbefehle heben sich auf.
Bremse + Vorwärts	Kein Antrieb; das Fahrzeug wird bis zum Stillstand gebremst.
Bremse + Rückwärts	Kein Antrieb; das Fahrzeug wird bis zum Stillstand gebremst.
Bremse + Vorwärts + Rückwärts	Fahrzeug wird bis zum Stillstand gebremst.
Vorwärts + Links	Vorwärtsfahrt und Linkskurvenfahrt.
Vorwärts + Rechts	Vorwärtsfahrt und Rechtskurvenfahrt.
Rückwärts + Links	Rückwärtsfahrt und entsprechende Lenkreaktion.
Rückwärts + Rechts	Rückwärtsfahrt und entsprechende Lenkreaktion.
Bremse allein	Fahrzeug wird entsprechend der Bremswirkung verzögert.
Zusätzliche Regeln:
- Eingaben aus WASD und Pfeiltasten werden zusammengeführt.
- Gegenläufige Eingaben derselben Funktion heben sich auf.
- Die Bremswirkung darf nicht durch gleichzeitig gedrückte Antriebstasten aufgehoben werden.
- Die Steuerung darf keine physikalisch unmöglichen Zustände erzeugen.
- Das Loslassen einer Taste beendet nur deren eigenen Steuerungsbefehl.
Physikalische Präzisierung: Die Bremsung erfolgt über die definierte Bremsverzögerung und nicht durch einen künstlichen sofortigen Geschwindigkeitssprung. Die Festlegung „Bremse + Vorwärts/Rückwärts = Stillstand“ bedeutet, dass kein Antrieb ausgeübt wird und das Fahrzeug bis zum Stillstand abgebremst wird.

**D3 – Grundlegende Fahrphysik**
  
Entschieden

Eigenschaft	Festgelegter Wert
Beschleunigung	5 m/s²
Höchstgeschwindigkeit vorwärts	20 m/s (72 km/h)
Höchstgeschwindigkeit rückwärts	5 m/s (18 km/h)
Bremsverzögerung	9 m/s²
Lenkverhalten	Abhängig von der Geschwindigkeit
Trägheit	Geschwindigkeit und Bewegungsrichtung ändern sich nicht augenblicklich.
Verbindliche Anforderungen:
- Das Fahrzeug darf nicht unmittelbar von Stillstand auf Höchstgeschwindigkeit wechseln.
- Beim Loslassen des Gaspedals bleibt die vorhandene Bewegung aufgrund der Trägheit zunächst bestehen.
- Das Fahrzeug muss entsprechend seiner physikalischen Eigenschaften abbremsen.
- Vorwärts- und Rückwärtsfahrt müssen unterschiedliche Höchstgeschwindigkeiten berücksichtigen.
- Die Lenkung muss sich abhängig von der Geschwindigkeit verhalten.
Die genaue mathematische Umsetzung der Fahrphysik wird in der technischen Spezifikation festgelegt.

**D4 – Fahrbahngeometrie und Verlassen der Fahrbahn**
  
Entschieden

Straßengeometrie:
- Die Straße besitzt drei Fahrspuren.
- Sie besitzt zwei eindeutig definierte äußere Fahrbahngrenzen.
- Das Fahrzeug wird geometrisch als Rechteck mit Länge und Breite abgebildet.
- Die inneren Fahrspurmarkierungen stellen keine äußeren Fahrbahngrenzen dar.
- Spurwechsel innerhalb der äußeren Fahrbahngrenzen sind erlaubt.
Erkennung des Verlassens:

Sobald irgendein Teil des Fahrzeugrechtecks außerhalb der äußeren Fahrbahngrenzen liegt, gilt die Fahrbahn als verlassen.

Toleranz außerhalb der Fahrbahn:

Das Fahrzeug darf die Fahrbahn verlassen und sich bis zu 2 Meter außerhalb der Fahrbahn bewegen.

Gemessen wird die größte Entfernung zwischen der äußeren Fahrbahngrenze und dem äußersten Punkt des Fahrzeugrechtecks.

Wird die Grenze von 2 Metern erreicht, wird die Simulation angehalten.

**D5 – Zustandserkennung außerhalb der Fahrbahn**

Entschieden

Das Verlassen der Fahrbahn wird als fortlaufender Simulationszustand erfasst.
Zustand	Bedingung
offRoad = false	Das gesamte Fahrzeug befindet sich innerhalb der Fahrbahngrenzen.
offRoad = true	Mindestens ein Teil des Fahrzeugrechtecks befindet sich außerhalb der Fahrbahngrenzen.
Verbindliche Anforderungen:
- Der Zustand wird bei jedem relevanten Simulationsschritt aktualisiert.
- Der Zustand bleibt aktiv, solange sich irgendein Teil des Fahrzeugs außerhalb der Fahrbahn befindet.
- Erst wenn das gesamte Fahrzeug wieder innerhalb der Fahrbahngrenzen liegt, wird offRoad auf false gesetzt.
- Bei Erreichen der 2-Meter-Abbruchgrenze wird die Simulation angehalten.

**D6 – Darstellung des Verlassens der Fahrbahn**

Entschieden

Situation	Darstellung
Fahrzeug vollständig auf der Fahrbahn	Normale Fahrzeugdarstellung
Fahrzeug teilweise außerhalb der Fahrbahn	Fahrzeug wird deutlich rot markiert
Fahrzeug außerhalb der Fahrbahn	Statusanzeige „Außerhalb der Fahrbahn“
2-Meter-Grenze erreicht	Simulation stoppt
Meldung bei Abbruch:

„Simulation beendet – Fahrbahnbegrenzung überschritten“

Architekturregel:
- Die Simulation berechnet und liefert den Zustand.
- Die Benutzeroberfläche zeigt diesen Zustand an.
- Die Benutzeroberfläche darf nicht selbst berechnen, ob das Fahrzeug die Fahrbahn verlassen hat.
D7 – Verhalten nach dem Verlassen der Fahrbahn
Entschieden
- Innerhalb der 2-Meter-Grenze läuft die Simulation normal weiter.
- Das Fahrzeug bleibt vollständig steuerbar.
- Beschleunigen, Bremsen und Lenken bleiben möglich.
- Es gibt keine automatische Rückführung auf die Fahrbahn.
- Es erfolgt keine automatische Korrektur der Fahrzeugposition oder Bewegungsrichtung.
- Bei Erreichen der 2-Meter-Grenze wird die Simulation angehalten.
- Die Simulation bleibt in diesem Zustand stehen.
- Eine Fortsetzung ist erst nach einem Neustart möglich.
Ziel: Das Verhalten des Fahrzeugs außerhalb der Fahrbahn soll in Ausbaustufe 1 ausdrücklich getestet werden können.

**D8 – Start, Pause, Fortsetzen und Neustart**

Entschieden

Aktion	Verhalten
Start	Startet die Simulation aus dem Bereitschaftszustand.
Pause	Hält die Simulation an.
Fortsetzen	Setzt eine regulär pausierte Simulation fort.
Neustart	Setzt Fahrzeug und Simulationszustand auf den definierten Anfangszustand zurück.
Abbruch durch Fahrbahnbegrenzung	Hält die Simulation an; Fortsetzung erst nach Neustart möglich.
Automatische Pause bei Fokusverlust	Hält die Simulation an; Fortsetzung nach bewusster Nutzeraktion.
Besonders wichtige Abgrenzung beim Neustart:

Ein Neustart setzt ausschließlich den Simulationszustand und den Fahrzeugzustand auf den definierten Anfangszustand zurück.

Ein Neustart darf ausdrücklich nicht:
- Projekteinstellungen verändern oder zurücksetzen.
- Technische Konfigurationen verändern oder zurücksetzen.
- Spezifikationen verändern.
- Gespeicherte Daten löschen oder überschreiben.
- Projektdateien verändern.
- Die Anwendung selbst zurücksetzen oder neu konfigurieren.
Der Neustart ist ausschließlich eine Aktion innerhalb der laufenden Simulation.
**D9 – Straßenverlauf**
  
Entschieden

- Die Straße verläuft in Ausbaustufe 1 ausschließlich gerade.
- Kurven sind nicht Bestandteil dieser Ausbaustufe.
- Die Straße besitzt weiterhin drei Fahrspuren.
- Die Straße muss in beide Fahrtrichtungen endlos befahrbar sein.
- Eine spätere Erweiterung um Kurven bleibt möglich, gehört aber nicht zum Umfang dieser Ausbaustufe.
Begründung: Zunächst sollen Fahrzeugsteuerung, Grundphysik und Fahrbahnverhalten unabhängig von zusätzlichen Anforderungen an Kurven getestet werden.

**D10 – Endlosigkeitstest**
  
Entschieden

Die Straße muss folgende Mindesttests bestehen:
Test	Mindestdauer	Erwartetes Ergebnis
Vorwärtsfahrt	5 Minuten	Kein sichtbares oder erreichbares Straßenende
Rückwärtsfahrt	5 Minuten	Kein sichtbares oder erreichbares Straßenende
Testbedingungen:
- Beide Tests laufen ununterbrochen.
- Während der Tests darf kein Neustart stattfinden.
- Die Simulation darf nicht pausiert werden.
- Die Zeitmessung beginnt erst, wenn die Simulation tatsächlich läuft.
- Die Tests werden getrennt voneinander durchgeführt.
Die Tests dienen als reproduzierbarer Nachweis der Endlosigkeit im festgelegten Testumfang.

**D11 – Browser, Bildschirmgrößen und Eingabegeräte**

Entschieden

Bereich	Festlegung
Browser 1	Google Chrome, aktuelle stabile Version
Browser 2	Mozilla Firefox, aktuelle stabile Version
Browser 3	Microsoft Edge, aktuelle stabile Version
Mindestauflösung	1280 × 720 Pixel
Darstellung	Anpassung an unterschiedliche Fenstergrößen innerhalb des unterstützten Bereichs
Tastatur	WASD und Pfeiltasten
Maus	Bedienung der Schaltflächen
Touchsteuerung	Nicht erforderlich
Oberflächensprache	Deutsch
Zusätzliche Anforderungen:
- Eine Änderung der Browserfenstergröße darf die Simulation nicht destabilisieren.
- Die Simulationsberechnung darf nicht von der Bildrate abhängig werden.
- Die Fahransicht muss innerhalb des unterstützten Auflösungsbereichs vollständig bedienbar bleiben.

**D12 – Geschwindigkeits- und Richtungsanzeige**

Entschieden

Geschwindigkeitsanzeige:
- Zeigt die aktuelle Fahrzeuggeschwindigkeit in km/h.
- Vorwärtsfahrt wird positiv dargestellt.
- Rückwärtsfahrt wird negativ dargestellt.
- Stillstand wird mit 0 km/h dargestellt.
- Die Anzeige aktualisiert sich fortlaufend anhand des Simulationszustands.
Richtungsanzeige:
- Zeigt die aktuelle Ausrichtung des Fahrzeugs.
- Unterscheidet zwischen Vorwärts- und Rückwärtsfahrt.
- Wird anhand des Simulationszustands aktualisiert.
Architekturregel:
Die Benutzeroberfläche darf keine eigene Geschwindigkeits- oder Bewegungsberechnung durchführen. Sie stellt ausschließlich die von der Simulation gelieferten Werte dar.

**D13 – Lenkverhalten**

Entschieden

Grundregeln:
1. Im Stillstand kann das Fahrzeug seine Ausrichtung durch Lenkeingaben nicht verändern.
2. Bei Vorwärtsfahrt lenkt das Fahrzeug entsprechend der Eingabe nach links oder rechts.
3. Bei Rückwärtsfahrt wirkt die Lenkung entsprechend der Rückwärtsbewegung entgegengesetzt auf die Kurvenbewegung.
4. Bei sehr geringer Geschwindigkeit nimmt die Lenkreaktion entsprechend ab.
5. Mit zunehmender Geschwindigkeit wird die Lenkempfindlichkeit deutlich reduziert.
Wichtige Ergänzung zur Höchstgeschwindigkeit:

Die Lenkempfindlichkeit wird dynamisch anhand der aktuellen Fahrzeuggeschwindigkeit und der jeweils im Projekt konfigurierten Höchstgeschwindigkeit bestimmt.

Die Regelung darf nicht auf die für Ausbaustufe 1 festgelegten 72 km/h beschränkt sein.

Beispiel:
- Bei einer Höchstgeschwindigkeit von 72 km/h nimmt die Lenkempfindlichkeit innerhalb dieses Geschwindigkeitsbereichs entsprechend ab.
- Wird die Höchstgeschwindigkeit später auf 180 km/h erhöht, muss die Lenkempfindlichkeit dynamisch auf den erweiterten Geschwindigkeitsbereich reagieren.
- Bei höheren Geschwindigkeiten muss die Lenkung deutlich schwieriger werden.
Zusätzliche Anforderungen:
- Die Lenkreaktion muss kontinuierlich und nachvollziehbar bleiben.
- Unkontrollierbare oder sprunghafte Richtungswechsel sind unzulässig.
- Das Lenkmodell muss später um weitere physikalische Faktoren erweitert werden können.
Die konkrete mathematische Funktion zur Berechnung der Lenkempfindlichkeit ist noch in der technischen Spezifikation festzulegen.

**D14 – Fokusverlust des Browserfensters**

Entschieden

Wenn das Browserfenster den Fokus verliert, der Browser-Tab gewechselt oder minimiert wird, gelten folgende Regeln:
1. Alle aktiven Tastatureingaben werden zurückgesetzt.
2. Das Fahrzeug erhält keine weiteren Antriebs- oder Lenkbefehle aus den zuvor gedrückten Tasten.
3. Die Simulation wird automatisch pausiert.
4. Die Simulation darf während des Fokusverlusts nicht unkontrolliert weiterlaufen.
5. Nach Rückkehr in das Browserfenster bleibt die Simulation pausiert.
6. Der Nutzer muss die Simulation bewusst über die Fortsetzen-Schaltfläche wieder starten.
Ziel: Verhindern, dass das Fahrzeug nach einem Fokusverlust unkontrolliert weiterfährt.
