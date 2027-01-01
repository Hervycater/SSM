# Produktspezifikation – Ausbaustufe 1: Fahren

<small>**Status: ENTWURF – NICHT FREIGEGEBEN**</small>

**Dokument:** `specs/product-stufe-1-entwurf2.md`  
**Geltungsbereich:** DriveSim, Ausbaustufe 1 „Fahren“  
**Ausgangsfassung:** `specs/product-stufe-1-entwurf.md` (unverändert)  
**Verbindlichkeit:** Dieser Entwurf konsolidiert README-Vorgaben und ausdrücklich getroffene Produktinhaberentscheidungen. Er ist keine Freigabe und darf nicht als alleinige Implementierungsgrundlage verwendet werden.

## 1. Zweck, Geltungsbereich und Leseschlüssel

Diese Fassung beschreibt den aus Nutzersicht sichtbaren Produktumfang der ersten Ausbaustufe. Sie übernimmt die Struktur und den fachlichen Ausgangspunkt der ursprünglichen Entwurfsfassung und integriert die inzwischen getroffenen Entscheidungen D1–D14 in die jeweils passenden Anforderungsabschnitte.

Die Spezifikation unterscheidet vier Aussagearten:

- **[README-VORGABE]**: Umfang oder Regel, die ausdrücklich in der README beschrieben ist.
- **[ENTSCHEIDUNG PROJEKTINHABER]**: ausdrücklich getroffene Produktentscheidung D1–D14. Sie wird in diesem Entwurf als verbindliche Vorgabe wiedergegeben und nicht durch einen Vorschlag ersetzt.
- **[PRODUKTVORSCHLAG]**: Vorschlag des Product Managers. Er ist nicht beschlossen und wird erst durch Entscheidung und Freigabe des Projektinhabers verbindlich.
- **[OFFEN – PROJEKTINHABER]**: eine fachliche Entscheidung, die noch nicht getroffen wurde.
- **[TECHNISCHE KONKRETISIERUNG OFFEN]**: Produktverhalten ist festgelegt, aber die technische Spezifikation muss noch eine Implementierungs- oder Schnittstellenfrage konkretisieren. Daraus darf keine abweichende Produktregel abgeleitet werden.

Eine Entwurfsdatei ist nicht freigegeben. Die Freigabetabelle der README bleibt maßgeblich. Die hier wiedergegebenen Entscheidungen D1–D14 ändern weder bestehende Spezifikationen noch die README oder `docs/decisions.md`.

## 2. Produktziel und Nutzererlebnis

### 2.1 Produktziel

**[README-VORGABE]** Nach Abschluss von Ausbaustufe 1 kann der Projektinhaber DriveSim im Browser öffnen und ein einzelnes Fahrzeug auf einer dreispurigen, endlosen Straße manuell mit der Tastatur steuern. Das Fahrzeug kann vorwärts und rückwärts fahren, bremsen und lenken. Das Verlassen der Straße wird von der Simulation erkannt.

**[ENTSCHEIDUNG PROJEKTINHABER – D9]** Die Straße verläuft in dieser Ausbaustufe ausschließlich gerade. Sie besitzt drei Fahrspuren und ist in beide Fahrtrichtungen endlos befahrbar. Kurven gehören nicht zu Ausbaustufe 1.

### 2.2 Erwartetes Erlebnis

Der Nutzer kann:

1. die Anwendung im unterstützten Browser öffnen und eine gerade, dreispurige Straße mit genau einem steuerbaren Fahrzeug sehen;
2. die Simulation ausdrücklich starten, pausieren, fortsetzen und innerhalb der Simulation neu starten;
3. das Fahrzeug mit WASD oder den Pfeiltasten steuern und mit der Leertaste bremsen;
4. Vorwärts- und Rückwärtsfahrt, Beschleunigung, Bremsen und Lenkung anhand der Fahrzeugbewegung beurteilen;
5. die Geschwindigkeit und die Ausrichtung beziehungsweise Fahrtrichtung des Fahrzeugs ablesen;
6. das Fahrzeug absichtlich teilweise oder vollständig über eine äußere Fahrbahngrenze hinaus bewegen und die Rückmeldung zum Zustand `offRoad` beobachten;
7. die Fahrt außerhalb der Fahrbahn fortsetzen, solange die festgelegte 2-Meter-Abbruchgrenze nicht erreicht ist;
8. erkennen, dass die Simulation bei Erreichen der 2-Meter-Abbruchgrenze beendet angehalten wird und erst nach einem Neustart wieder gestartet werden kann.

### 2.3 Erfolg aus Produktsicht

Stufe 1 erfüllt ihr Produktziel, wenn sämtliche Muss-Anforderungen aus Abschnitt 5 im Rahmen der später freigegebenen Schnittstellenspezifikationen umgesetzt und die zugeordneten Abnahmekriterien aus Abschnitt 9 prüfbar erfüllt sind. Eine statische Darstellung von Straße und Fahrzeug reicht nicht aus: Manuelle Steuerung, Fahrphysik, Zustandsanzeige und Erkennung des Straßenverlassens müssen tatsächlich funktionieren.

Die README enthält kein zahlenbasiertes Erfolgskriterium für Stufe 1. Das dort vorgeschlagene Kriterium von mindestens 8 erfolgreichen Testfahrten aus 10 über jeweils 60 Sekunden betrifft das spätere Lernziel nach dem Training und ist kein Abnahmekriterium für Stufe 1.

## 3. Umfang und Muss-Anforderungen

### 3.1 Muss-Funktionen

| ID | Quelle | Anforderung |
|---|---|---|
| P1-001 | README-VORGABE | Das Produkt stellt eine Straße mit genau drei Fahrspuren dar. |
| P1-002 | README-VORGABE; D9 | Die Straße verläuft gerade und ist in Vorwärts- und Rückwärtsrichtung endlos befahrbar. |
| P1-003 | README-VORGABE | Das Produkt enthält genau ein vom Nutzer steuerbares Fahrzeug. |
| P1-004 | README-VORGABE; D1–D3 | Das Fahrzeug kann manuell vorwärts und rückwärts fahren. Die Tastenbelegung und Eingaberegeln sind in Abschnitt 4 festgelegt. |
| P1-005 | README-VORGABE; D3 | Das Fahrzeug beschleunigt und erreicht die festgelegten Höchstgeschwindigkeiten nicht augenblicklich. |
| P1-006 | README-VORGABE; D2–D3 | Das Fahrzeug kann mit der Leertaste bremsen; die Bremswirkung folgt der festgelegten Bremsverzögerung. |
| P1-007 | README-VORGABE; D3, D13 | Das Fahrzeug kann während der Fahrt gelenkt werden. Die Lenkreaktion hängt von der Geschwindigkeit relativ zur jeweils konfigurierten Höchstgeschwindigkeit ab. |
| P1-008 | README-VORGABE; D4–D7 | Das Verlassen der äußeren Fahrbahngrenzen wird anhand des Fahrzeugrechtecks als fortlaufender Simulationszustand erkannt. |
| P1-009 | D4, D7 | Das Fahrzeug darf außerhalb der Fahrbahn weiterfahren und bleibt bis zum Erreichen der 2-Meter-Abbruchgrenze steuerbar. |
| P1-010 | D4, D7, D8 | Bei Erreichen der 2-Meter-Abbruchgrenze wird die Simulation angehalten; Fortsetzen ist erst nach einem Neustart möglich. |
| P1-011 | D6 | Der Zustand außerhalb der Fahrbahn wird in der Oberfläche sichtbar dargestellt; die 2-Meter-Abbruchgrenze löst die festgelegte Meldung aus. |
| P1-012 | D8 | Die Anwendung startet im Bereitschaftszustand und bietet Start, Pause, Fortsetzen und Neustart der Simulation. |
| P1-013 | D8 | Neustart setzt ausschließlich den Fahrzeug- und Simulationszustand zurück, nicht Projekteinstellungen, technische Konfiguration, gespeicherte Daten oder Projektdateien. |
| P1-014 | D11 | Die Anwendung unterstützt aktuelle stabile Versionen von Chrome, Firefox und Edge sowie mindestens 1280 × 720 Pixel. |
| P1-015 | D11 | Die Oberfläche ist deutschsprachig; Schaltflächen sind mit der Maus bedienbar. Touchsteuerung ist nicht erforderlich. |
| P1-016 | D12 | Die Oberfläche zeigt die aktuelle Geschwindigkeit in km/h mit positivem Vorzeichen vorwärts, negativem Vorzeichen rückwärts und 0 km/h im Stillstand an. |
| P1-017 | D12 | Die Oberfläche zeigt die Fahrzeugausrichtung und unterscheidet die Vorwärts- von der Rückwärtsfahrt. |
| P1-018 | D14 | Bei Verlust des Browserfokus werden aktive Tastatureingaben zurückgesetzt und die Simulation automatisch pausiert. Nach Rückkehr bleibt sie pausiert, bis der Nutzer bewusst fortsetzt. |
| P1-019 | D10 | Die Straße besteht getrennte ununterbrochene fünfminütige Vorwärts- und Rückwärtsfahrtests ohne sichtbares oder erreichbares Straßenende. |
| P1-020 | README-VORGABE | Die Stufe ist im Browser ausführbar und vom Projektinhaber beurteilbar. |

### 3.2 Nicht-Ziele und ausdrückliche Abgrenzung

Die folgenden Funktionen gehören nicht zu Ausbaustufe 1:

| Funktion | Abgrenzung |
|---|---|
| Zufälliger Verkehr und weitere Fahrzeuge | Es wird kein weiteres Fahrzeug erzeugt oder bewegt. |
| Unfallerkennung zwischen Fahrzeugen | Es gibt keine anderen Fahrzeuge; Kollisionen zwischen Fahrzeugen sind nicht Teil dieser Stufe. |
| Sensorik und Sensorstrahlen | Das Fahrzeug misst keine Abstände und zeigt keine Sensorstrahlen. |
| Neuronales Netz | Es gibt keine automatische Steuerung durch ein neuronales Netz. |
| Automatisches Fahren und Training | Das Fahrzeug fährt ausschließlich durch manuelle Nutzereingaben. |
| Generationen, Fitness und Lernkurven | Es werden keine Kandidaten bewertet und keine Lernfortschritte berechnet oder angezeigt. |
| Speichern und Laden von Netzen | Es gibt keine Netzdateien und keine Netz-Import-/Exportfunktion. |
| Kurven | Die Straße verläuft in Stufe 1 ausschließlich gerade. |
| Touchsteuerung | Eine Bedienung über Touch ist nicht erforderlich. |

Weitere Funktionen wie Gegner, Missionen, Punkte, Benutzerkonten, Cloud-Synchronisierung oder Online-Mehrspielerbetrieb sind keine Anforderungen dieser Ausbaustufe.

## 4. Nutzerinteraktionen und Steuerung

### 4.1 Tastaturbelegung

**[ENTSCHEIDUNG PROJEKTINHABER – D1]** Beide Tastaturbelegungen sind gleichwertig und ohne Änderung einer Einstellung verwendbar.

| Aktion | WASD | Pfeiltasten |
|---|---|---|
| Vorwärts | W | ↑ |
| Rückwärts | S | ↓ |
| Linkslenken | A | ← |
| Rechtslenken | D | → |
| Bremsen | Leertaste | Leertaste |

Die Leertaste ist unabhängig davon, ob der Nutzer WASD oder die Pfeiltasten verwendet, die Bremse. Die Oberfläche muss die Steuerungsmöglichkeiten verständlich anzeigen.

### 4.2 Gedrückte, losgelassene und gleichzeitige Eingaben

**[ENTSCHEIDUNG PROJEKTINHABER – D2]**

- Eine Eingabe bleibt aktiv, solange die jeweilige Taste gedrückt gehalten wird.
- Beim Loslassen endet ausschließlich der Steuerungsbefehl dieser Taste.
- Mehrere Tasten dürfen gleichzeitig gedrückt und verarbeitet werden.
- Eingaben aus WASD und Pfeiltasten werden zusammengeführt.
- Gegenläufige Eingaben derselben Funktion heben sich auf:
  - Vorwärts und Rückwärts gleichzeitig: kein Antriebsbefehl aus diesen beiden Eingaben.
  - Links und Rechts gleichzeitig: kein Lenkbefehl aus diesen beiden Eingaben.
- Vorwärts plus Links beziehungsweise Rechts ermöglicht Vorwärtsfahrt mit der entsprechenden Lenkreaktion.
- Rückwärts plus Links beziehungsweise Rechts ermöglicht Rückwärtsfahrt mit der für Rückwärtsfahrt festgelegten Lenkreaktion.
- Bremse plus Vorwärts oder Rückwärts: Es wird kein Antrieb ausgeübt; das Fahrzeug wird bis zum Stillstand abgebremst.
- Bremse plus Vorwärts und Rückwärts: Es wird kein Antrieb ausgeübt; das Fahrzeug wird bis zum Stillstand abgebremst.
- Bremse allein verzögert das Fahrzeug entsprechend der festgelegten Bremswirkung.

**Physikalische Klarstellung zu D2:** „Bis zum Stillstand gebremst“ bedeutet keine sofortige Geschwindigkeitsänderung. Die Bremsung erfolgt über die festgelegte Bremsverzögerung von 9 m/s². Gleichzeitig gedrückte Antriebstasten dürfen die Bremswirkung nicht aufheben.

### 4.3 Start, Pause, Fortsetzen und Neustart

**[ENTSCHEIDUNG PROJEKTINHABER – D8]**

| Aktion beziehungsweise Situation | Erwartetes Verhalten |
|---|---|
| Anwendung wird geöffnet | Die Simulation befindet sich im Bereitschaftszustand. |
| Start | Startet die Simulation aus dem Bereitschaftszustand. |
| Pause | Hält eine laufende Simulation an. |
| Fortsetzen | Setzt eine regulär pausierte Simulation fort. |
| Neustart | Setzt Fahrzeug- und Simulationszustand auf den definierten Anfangszustand zurück. |
| 2-Meter-Abbruchgrenze erreicht | Die Simulation wird angehalten und bleibt in diesem Zustand; Fortsetzen ist nicht möglich. |
| Fokusverlust | Die Simulation wird automatisch pausiert; nach Rückkehr ist bewusstes Fortsetzen erforderlich. |

Ein durch die Fahrbahnbegrenzung ausgelöster Halt ist von einer regulären Pause zu unterscheiden: Eine reguläre Pause kann fortgesetzt werden; nach Erreichen der 2-Meter-Abbruchgrenze ist ausschließlich ein Neustart möglich.

Der Neustart darf ausschließlich den Fahrzeug- und Simulationszustand zurücksetzen. Er darf ausdrücklich keine Projekteinstellungen oder technischen Konfigurationen verändern, keine Spezifikationen ändern, keine gespeicherten Daten löschen oder überschreiben, keine Projektdateien verändern und die Anwendung nicht neu konfigurieren oder neu laden. Der Neustart ist eine Aktion innerhalb der laufenden Anwendung.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Die konkreten internen Zustandsnamen und Zustandsübergänge werden in `specs/simulation.md` und `specs/ui.md` festgelegt. Diese technische Benennung darf die oben beschriebene Unterscheidung zwischen Bereitschaft, Lauf, regulärer Pause und nicht fortsetzbarem Halt nach Fahrbahnbegrenzung nicht aufheben.

### 4.4 Verhalten bei Fokusverlust

**[ENTSCHEIDUNG PROJEKTINHABER – D14]** Wenn das Browserfenster den Fokus verliert, der Tab gewechselt oder das Fenster minimiert wird:

1. werden alle aktiven Tastatureingaben zurückgesetzt;
2. erhält das Fahrzeug keine weiteren Antriebs- oder Lenkbefehle aus zuvor gedrückten Tasten;
3. wird die Simulation automatisch pausiert;
4. darf die Simulation während des Fokusverlusts nicht unkontrolliert weiterlaufen;
5. bleibt die Simulation nach Rückkehr in das Browserfenster pausiert;
6. muss der Nutzer die Simulation bewusst über die Fortsetzen-Schaltfläche wieder starten.

Die Oberfläche darf nicht automatisch fortsetzen, nur weil der Browser wieder den Fokus erhält.

## 5. Erwartetes Produktverhalten

### 5.1 Straße und Fahrspuren

- **[README-VORGABE]** Die Straße besitzt genau drei Fahrspuren.
- **[ENTSCHEIDUNG PROJEKTINHABER – D4]** Die Straße besitzt zwei eindeutig definierte äußere Fahrbahngrenzen.
- **[ENTSCHEIDUNG PROJEKTINHABER – D4]** Die inneren Fahrspurmarkierungen sind keine äußeren Fahrbahngrenzen. Spurwechsel innerhalb der äußeren Fahrbahngrenzen sind erlaubt.
- **[ENTSCHEIDUNG PROJEKTINHABER – D9]** Die Straße ist gerade; Kurven sind nicht Bestandteil von Stufe 1.
- **[ENTSCHEIDUNG PROJEKTINHABER – D9]** Die Straße muss in beide Fahrtrichtungen endlos befahrbar sein.
- **[ENTSCHEIDUNG PROJEKTINHABER – D10]** Für den endlichen QA-Nachweis werden zwei getrennte Tests durchgeführt: mindestens fünf Minuten ununterbrochene Vorwärtsfahrt und mindestens fünf Minuten ununterbrochene Rückwärtsfahrt. Während eines Tests darf weder pausiert noch neu gestartet werden. Die Zeitmessung beginnt erst, wenn die Simulation tatsächlich läuft.
- Die fünfminütigen Tests sind ein vereinbarter praktischer Nachweis im festgelegten Testumfang. Sie sind kein mathematischer Beweis einer unendlichen Straße.

### 5.2 Fahrzeuggeometrie

**[ENTSCHEIDUNG PROJEKTINHABER – D4]** Das Fahrzeug wird für die Erkennung des Straßenverlassens geometrisch als Rechteck mit Länge und Breite behandelt. Die äußeren Fahrbahngrenzen und nicht die inneren Spurmarkierungen sind maßgeblich.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Die konkreten Fahrzeugabmessungen sowie die Breite der Fahrbahn und der einzelnen Spuren sind in den zuständigen technischen Spezifikationen festzulegen. Dieser Produktentwurf legt dafür keine Zahlenwerte fest.

### 5.3 Fahrphysik und Fahrzeugbewegung

**[ENTSCHEIDUNG PROJEKTINHABER – D3]** Für Ausbaustufe 1 gelten folgende Produktwerte:

| Eigenschaft | Festlegung |
|---|---:|
| Beschleunigung | 5 m/s² |
| Höchstgeschwindigkeit vorwärts | 20 m/s (72 km/h) |
| Höchstgeschwindigkeit rückwärts | 5 m/s (18 km/h) |
| Bremsverzögerung | 9 m/s² |

Weitere verbindliche Verhaltensregeln:

- Das Fahrzeug erreicht die Höchstgeschwindigkeit nicht unmittelbar aus dem Stillstand.
- Geschwindigkeit und Bewegungsrichtung ändern sich nicht augenblicklich; das Fahrzeug besitzt Trägheit.
- Beim Loslassen des Antriebs bleibt die vorhandene Bewegung aufgrund der Trägheit zunächst bestehen.
- Das Fahrzeug wird beim Bremsen entsprechend der festgelegten Bremsverzögerung abgebremst.
- Vorwärts- und Rückwärtsfahrt berücksichtigen unterschiedliche Höchstgeschwindigkeiten.
- Die Lenkung verhält sich abhängig von der Geschwindigkeit.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Die genaue mathematische Umsetzung von Beschleunigung, Verzögerung, Trägheit und Geschwindigkeitsbegrenzung gehört in `specs/car.md` und `specs/simulation.md`. Es dürfen keine zusätzlichen Produktwerte oder Toleranzen angenommen werden.

### 5.4 Lenkverhalten

**[ENTSCHEIDUNG PROJEKTINHABER – D13]**

1. Im Stillstand kann das Fahrzeug seine Ausrichtung durch Lenkeingaben nicht verändern.
2. Bei Vorwärtsfahrt lenkt das Fahrzeug entsprechend der Eingabe nach links oder rechts.
3. Bei Rückwärtsfahrt wirkt die Lenkung entsprechend der Rückwärtsbewegung entgegengesetzt auf die Kurvenbewegung. Eine Linkseingabe bei Rückwärtsfahrt führt somit zur entsprechenden Kurvenbewegung nach rechts und umgekehrt.
4. Bei sehr geringer Geschwindigkeit nimmt die Lenkreaktion entsprechend ab.
5. Mit zunehmender Geschwindigkeit wird die Lenkempfindlichkeit deutlich reduziert.
6. Die Lenkempfindlichkeit wird dynamisch anhand der aktuellen Fahrzeuggeschwindigkeit relativ zur jeweils im Projekt konfigurierten Höchstgeschwindigkeit bestimmt. Sie darf nicht fest auf den Stage-1-Wert von 72 km/h ausgelegt sein. Wird die konfigurierte Höchstgeschwindigkeit später beispielsweise auf 180 km/h erhöht, muss die Lenkempfindlichkeit auf diesen erweiterten Geschwindigkeitsbereich reagieren.
7. Die Lenkreaktion muss kontinuierlich und nachvollziehbar bleiben. Sprunghafte oder unkontrollierbare Richtungswechsel sind unzulässig.
8. Das Lenkmodell muss später um weitere physikalische Faktoren erweiterbar sein.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Die mathematische Funktion zur Berechnung der Lenkempfindlichkeit und die konkreten physikalischen Zustandsgrößen werden in `specs/car.md` festgelegt. Dieser Entwurf bestimmt keine Formel.

### 5.5 Verlassen der Fahrbahn und Zustand `offRoad`

**[ENTSCHEIDUNG PROJEKTINHABER – D4, D5]**

- Sobald irgendein Teil des Fahrzeugrechtecks außerhalb einer der beiden äußeren Fahrbahngrenzen liegt, gilt die Fahrbahn als verlassen.
- Innerhalb der Fahrbahn liegt das Fahrzeug nur dann vollständig, wenn das gesamte Fahrzeugrechteck innerhalb der äußeren Fahrbahngrenzen liegt.
- Das Verlassen der Fahrbahn wird als fortlaufender Simulationszustand erfasst, nicht nur als einmaliges Ereignis.
- `offRoad = false`, wenn das gesamte Fahrzeugrechteck innerhalb der äußeren Fahrbahngrenzen liegt.
- `offRoad = true`, sobald mindestens ein Teil des Fahrzeugrechtecks außerhalb der äußeren Fahrbahngrenzen liegt.
- Der Zustand wird bei jedem relevanten Simulationsschritt aktualisiert.
- `offRoad` bleibt `true`, solange irgendein Teil des Fahrzeugrechtecks außerhalb liegt. Erst wenn das gesamte Fahrzeugrechteck wieder innerhalb liegt, wird der Zustand auf `false` gesetzt.
- Die inneren Fahrspurmarkierungen lösen keinen `offRoad`-Zustand aus.

### 5.6 2-Meter-Abbruchgrenze

**[ENTSCHEIDUNG PROJEKTINHABER – D4, D5, D7]**

- Das Fahrzeug darf die äußere Fahrbahngrenze überschreiten und sich außerhalb der Fahrbahn bewegen.
- Die größte Entfernung zwischen der äußeren Fahrbahngrenze und dem äußersten Punkt des Fahrzeugrechtecks wird als maßgebliche Entfernung bezeichnet.
- Bei Erreichen der Grenze von 2 Metern außerhalb der Fahrbahn wird die Simulation angehalten.
- Innerhalb dieser Grenze läuft die Simulation normal weiter. Das Fahrzeug bleibt steuerbar; Beschleunigen, Bremsen und Lenken bleiben möglich.
- Es gibt keine automatische Rückführung auf die Fahrbahn und keine automatische Korrektur der Fahrzeugposition oder Bewegungsrichtung.
- Nach Erreichen der 2-Meter-Grenze bleibt die Simulation angehalten. Fortsetzen ist nicht möglich; ein Neustart ist erforderlich.

**[OFFEN – PROJEKTINHABER – GEOMETRIE]** Die bisherige Festlegung reicht für gedrehte Fahrzeugrechtecke noch nicht zweifelsfrei aus, um eine einzige geometrische Messmethode festzulegen. Insbesondere ist nicht ausdrücklich bestimmt, ob die Entfernung eines außerhalb liegenden Fahrzeugpunkts zur jeweiligen äußeren Fahrbahngrenze als kürzester senkrechter Abstand zur (unendlich fortgesetzten) Grenzlinie oder nach einer anderen Distanzdefinition zu messen ist. Ebenfalls muss eindeutig sein, wie das Maximum über mehrere außerhalb liegende Punkte und gegebenenfalls über beide Fahrbahngrenzen gebildet wird. Der Product Manager legt keine dieser Varianten fest.

Die Simulation und QA müssen dieselbe vom Projektinhaber bestätigte geometrische Definition verwenden. Bis zu dieser Klärung ist die 2-Meter-Grenze als Produktentscheidung vorhanden, ihre geometrische Messung aber noch nicht abschließend spezifiziert und ein darauf beruhender exakter Grenztest nicht vollständig ausführbar.

### 5.7 Sichtbare Rückmeldung zum Straßenverlassen

**[ENTSCHEIDUNG PROJEKTINHABER – D6]**

| Zustand | Erwartete Darstellung |
|---|---|
| Fahrzeug vollständig auf der Fahrbahn | Normale Fahrzeugdarstellung |
| Fahrzeug teilweise außerhalb der Fahrbahn | Fahrzeug wird deutlich rot markiert |
| `offRoad = true` | Statusanzeige „Außerhalb der Fahrbahn“ |
| 2-Meter-Abbruchgrenze erreicht | Simulation wird angehalten; Meldung „Simulation beendet – Fahrbahnbegrenzung überschritten“ wird angezeigt |

Die Simulation berechnet und liefert den Zustand. Die Benutzeroberfläche zeigt ihn an. Die Benutzeroberfläche darf nicht selbst berechnen, ob das Fahrzeug die Fahrbahn verlassen hat.

### 5.8 Geschwindigkeits- und Richtungsanzeige

**[ENTSCHEIDUNG PROJEKTINHABER – D12]**

Geschwindigkeitsanzeige:

- Zeigt die aktuelle Fahrzeuggeschwindigkeit in km/h.
- Vorwärtsfahrt wird mit positivem Vorzeichen dargestellt.
- Rückwärtsfahrt wird mit negativem Vorzeichen dargestellt.
- Stillstand wird als 0 km/h dargestellt.
- Die Anzeige wird fortlaufend anhand des Simulationszustands aktualisiert.

Richtungsanzeige:

- Zeigt die aktuelle Ausrichtung des Fahrzeugs.
- Unterscheidet zwischen Vorwärts- und Rückwärtsfahrt.
- Wird anhand des Simulationszustands aktualisiert.

Die Oberfläche berechnet weder Geschwindigkeit noch Bewegungsrichtung selbst. Sie stellt ausschließlich die von der Simulation gelieferten Werte dar.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Die Simulation muss die für die Anzeige erforderlichen Werte und Einheiten über die festgelegte Schnittstelle bereitstellen. Die genaue Feld- und Schnittstellenbenennung gehört in `specs/simulation.md`.

## 6. Browser, Darstellung und Bedienbarkeit

**[ENTSCHEIDUNG PROJEKTINHABER – D11]**

| Bereich | Festlegung |
|---|---|
| Browser | Aktuelle stabile Version von Google Chrome |
| Browser | Aktuelle stabile Version von Mozilla Firefox |
| Browser | Aktuelle stabile Version von Microsoft Edge |
| Mindestauflösung | 1280 × 720 Pixel |
| Fenstergrößen | Darstellung passt sich unterschiedlichen Browserfenstergrößen innerhalb des unterstützten Bereichs an |
| Tastatur | WASD und Pfeiltasten |
| Maus | Bedienung der Schaltflächen |
| Touchsteuerung | Nicht erforderlich |
| Oberflächensprache | Deutsch |

Zusätzliche Anforderungen:

- Eine Änderung der Browserfenstergröße darf die Simulation nicht destabilisieren.
- Die Fahransicht muss innerhalb des unterstützten Auflösungsbereichs vollständig bedienbar bleiben.
- Die Simulationsberechnung darf nicht von der Bildrate abhängig werden.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Wie die Oberfläche skaliert und welche Bereiche bei Fenstergrößen oberhalb der Mindestauflösung angeordnet werden, gehört in `specs/ui.md`. Die Produktanforderung legt keine zusätzlichen Auflösungs- oder Seitenverhältnisse fest.

## 7. Qualitäts- und Systemgrenzen

- **[README-VORGABE]** Die Anwendung wird im Browser beurteilt.
- **[ENTSCHEIDUNG PROJEKTINHABER – D6, D12, D14]** Die UI zeigt Simulationszustände, Anzeigen und Meldungen an, ohne Fahrphysik, Geschwindigkeit, Bewegungsrichtung oder Straßenverlassen selbst zu berechnen.
- **[README-VORGABE – technischer Rahmen, Status Vorschlag]** Die README beschreibt eine Trennung zwischen Simulationskern und Oberfläche: Die Simulation berechnet den Zustand und greift nicht auf den Browser zu; die Oberfläche zeigt den Zustand und nimmt Eingaben entgegen. Der technische Rahmen bleibt laut README Vorschlag, bis die entsprechenden Festlegungen in `docs/decisions.md` dokumentiert sind.
- **[README-VORGABE – Schnittstellenrahmen]** Die README sieht die Verbindung über `app/simulation/index.mjs` vor. Die genauen Namen, Felder und Einheiten gehören in `specs/simulation.md`.
- **[TECHNISCHE KONKRETISIERUNG OFFEN]** Die konkrete Schnittstelle, Zustandsübergänge, Zeitfortschreibung und Eingabeübergabe müssen in den zuständigen technischen Spezifikationen präzisiert werden.
- **[README-VORGABE]** Nur Spezifikationen, die in der README-Freigabetabelle als freigegeben gekennzeichnet sind, dürfen als alleinige Grundlage der Implementierung dienen. Dieser Entwurf ist nicht freigegeben.

## 8. Abhängigkeiten und notwendige Konkretisierung in anderen Spezifikationen

Die folgenden Zuordnungen zeigen, wo die Produktanforderungen technisch konkretisiert werden müssen. Sie ändern keine der genannten Dateien und erklären keine Entwurfsdatei für freigegeben.

| Spezifikation | Erforderliche Konkretisierung | Betroffene Produktanforderungen |
|---|---|---|
| `specs/simulation.md` | Simulationszustand und Übergänge; Befehle für Vorwärts-/Rückwärtsfahrt, Bremsen und Lenken; fortlaufender `offRoad`-Zustand; Verhalten bei Erreichen der Abbruchgrenze; Neustart; Fokusverlust-/Pausenübergabe; Geschwindigkeit, Ausrichtung und Fahrtrichtung in der Schnittstelle; Zeit- und Einheitenkonventionen | P1-004 bis P1-020 |
| `specs/road.md` | Gerade dreispurige Straße; zwei äußere Grenzen; Abgrenzung zu inneren Spurmarkierungen; Endlosigkeit in beide Richtungen; geometrische Messregel nach Projektinhaberklärung | P1-001, P1-002, P1-008 bis P1-011, P1-019 |
| `specs/car.md` | Fahrzeugrechteck und Abmessungen; Beschleunigung, Höchstgeschwindigkeiten, Bremsverzögerung und Trägheit; Lenkverhalten vorwärts/rückwärts und in Abhängigkeit der relativen Geschwindigkeit; geometrische Fahrzeuglage | P1-003 bis P1-010 |
| `specs/ui.md` | Tastenbelegung, Tastendruck/-loslassen und Kombinationen; Start/Pause/Fortsetzen/Neustart; Fokusverlust; Fahransicht; Status- und Abbruchmeldung; Geschwindigkeits-/Richtungsanzeige; Browser- und Fenstergrößenverhalten; deutsche Beschriftung und Mausbedienung | P1-011 bis P1-020 |
| `specs/product.md` | Übergreifende Regeln zu Einheiten, Zeitangaben und Zustandsbegriffen, soweit vom Projektinhaber dort vorgesehen | alle betroffenen Schnittstellen |

Die Reihenfolge aus der README bleibt zu beachten: Der benötigte Teil der Simulation muss zunächst in `main` verfügbar sein, bevor die UI darauf aufbaut. Diese Spezifikation erteilt keinen Implementierungsauftrag.

## 9. Abnahmekriterien und daraus abgeleitete QA-Prüfschritte

### 9.1 Produktanforderungen und Sollverhalten

Die folgenden Sollbeschreibungen sind die Produktanforderungen. Sie legen fest, welches Verhalten beobachtbar sein muss; sie sind noch keine ausgeführten Tests.

| Anforderungsbezug | Beobachtbares Sollverhalten |
|---|---|
| P1-001, P1-002 | Die Fahransicht zeigt eine gerade Straße mit genau drei Fahrspuren. Die Straße ist vorwärts und rückwärts befahrbar, ohne dass ein Straßenende erreicht oder sichtbar wird. |
| P1-003 | Es ist genau ein vom Nutzer steuerbares Fahrzeug vorhanden. |
| P1-004, P1-005 | W/↑ bewirkt Vorwärtsfahrt; S/↓ bewirkt Rückwärtsfahrt. Beide Tastenbelegungen sind gleichwertig. |
| P1-006 | Leertaste bewirkt Bremsen. Das Fahrzeug wird nicht augenblicklich gestoppt, sondern gemäß der Bremsverzögerung abgebremst. |
| P1-007 | A/← und D/→ bewirken die jeweils festgelegte Lenkreaktion; Stillstand und Rückwärtsfahrt verhalten sich gemäß D13. |
| P1-004 bis P1-007 | Gedrückthalten hält die Eingabe aktiv; Loslassen beendet nur diese Eingabe. Gegenläufige Eingaben derselben Funktion heben sich auf. |
| P1-005 | Vorwärts- und Rückwärts-Höchstgeschwindigkeit betragen 20 m/s beziehungsweise 5 m/s. Beschleunigung beträgt 5 m/s². |
| P1-006 | Bremsverzögerung beträgt 9 m/s². Bei Bremse plus Antrieb wird kein Antrieb ausgeübt; das Fahrzeug wird bis zum Stillstand gebremst. |
| P1-007 | Lenkreaktion reduziert sich bei sehr geringer Geschwindigkeit und wird mit zunehmender Geschwindigkeit relativ zur konfigurierten Höchstgeschwindigkeit deutlich weniger empfindlich. |
| P1-008, P1-009 | Sobald ein Teil des Fahrzeugrechtecks eine äußere Fahrbahngrenze überschreitet, ist `offRoad = true`. Der Zustand bleibt so, bis das gesamte Fahrzeugrechteck wieder innerhalb der äußeren Grenzen liegt. |
| P1-009 | Bei `offRoad = true` kann das Fahrzeug innerhalb der 2-Meter-Abbruchgrenze weiter beschleunigen, bremsen und lenken; es erfolgt keine automatische Rückführung oder Positionskorrektur. |
| P1-010 | Bei Erreichen der geometrisch noch vom Projektinhaber zu präzisierenden 2-Meter-Grenze hält die Simulation an. Sie kann aus diesem Zustand nicht fortgesetzt werden; Neustart ist erforderlich. |
| P1-011 | Bei teilweisem Verlassen wird das Fahrzeug deutlich rot dargestellt; bei `offRoad = true` erscheint „Außerhalb der Fahrbahn“. Beim Abbruch erscheint exakt „Simulation beendet – Fahrbahnbegrenzung überschritten“. |
| P1-012, P1-013 | Die Simulation startet im Bereitschaftszustand. Start, Pause, Fortsetzen und Neustart verhalten sich wie in Abschnitt 4.3; Neustart verändert ausschließlich Simulations- und Fahrzeugzustand. |
| P1-014, P1-015, P1-020 | Anwendung und Fahransicht sind in den drei festgelegten Browsern ab Mindestauflösung 1280 × 720 vollständig bedienbar; Oberfläche ist deutsch und Schaltflächen sind per Maus bedienbar. |
| P1-016, P1-017 | Geschwindigkeit wird fortlaufend in km/h mit dem festgelegten Vorzeichen angezeigt. Ausrichtung und Vorwärts-/Rückwärtsfahrt werden anhand der Simulationswerte angezeigt. |
| P1-018 | Bei Fokusverlust werden Eingaben gelöscht und die Simulation pausiert. Nach Rückkehr erfolgt keine automatische Fortsetzung. |
| P1-019 | Ein ununterbrochener Vorwärtstest und ein separater ununterbrochener Rückwärtstest dauern jeweils mindestens fünf Minuten; in beiden Tests erscheint kein sichtbares oder erreichbares Straßenende. |

### 9.2 QA-Prüfschritte

Die folgenden Schritte leiten Prüfungen aus den Sollverhalten ab. Sie sind keine zusätzlichen Produktanforderungen. QA muss für jeden Test die verwendete freigegebene Spezifikationsversion, Umgebung, Browser-/Versionsangabe, Fenstergröße, Schritte und erwartetes sowie tatsächliches Ergebnis dokumentieren. Wo ein Messverfahren oder eine Toleranz fehlt, darf QA keinen eigenen Sollwert ergänzen.

| QA-ID | Anforderungsbezug | Prüfschritt | Erwartetes Ergebnis |
|---|---|---|---|
| QA-01 | P1-001 bis P1-003 | Anwendung öffnen und Fahransicht ohne Eingabe prüfen. | Gerade Straße mit drei Fahrspuren und genau einem steuerbaren Fahrzeug ist sichtbar. |
| QA-02 | P1-004 | W gedrückt halten und anschließend loslassen; den Ablauf getrennt mit ↑ wiederholen. | Beide Eingaben bewirken Vorwärtsfahrt; nach Loslassen endet jeweils der Vorwärtsbefehl. |
| QA-03 | P1-004 | S gedrückt halten und anschließend loslassen; den Ablauf getrennt mit ↓ wiederholen. | Beide Eingaben bewirken Rückwärtsfahrt; nach Loslassen endet jeweils der Rückwärtsbefehl. |
| QA-04 | P1-004, P1-007 | A und ← sowie D und → jeweils getrennt prüfen. | Beide Belegungen bewirken gleichwertig die jeweilige Lenkreaktion. |
| QA-05 | P1-006 | Während einer Bewegung Leertaste drücken und halten. | Geschwindigkeit nimmt entsprechend der Bremsverzögerung ab; keine sofortige Geschwindigkeitsnullsetzung. |
| QA-06 | P1-004 bis P1-007 | W und S gleichzeitig sowie A und D gleichzeitig drücken. | Gegenläufige Eingaben derselben Funktion heben sich jeweils auf. |
| QA-07 | P1-004 bis P1-007 | W+A, W+D, S+A und S+D gleichzeitig prüfen. | Antrieb und Lenkung werden gleichzeitig verarbeitet; bei Rückwärtsfahrt wirkt die Lenkung entsprechend D13. |
| QA-08 | P1-004 bis P1-006 | Leertaste zusammen mit W, S sowie W+S prüfen. | Kein Antrieb wird ausgeübt; das Fahrzeug wird über die festgelegte Bremsverzögerung bis zum Stillstand gebremst. |
| QA-09 | P1-005 | Vorwärts aus dem Stillstand beschleunigen und die Geschwindigkeit anhand des Simulationswerts prüfen. | Beschleunigung 5 m/s²; Vorwärtsgeschwindigkeit überschreitet 20 m/s nicht. Exakte numerische Toleranz muss in der technischen Spezifikation festgelegt sein; dieser Entwurf fügt keine hinzu. |
| QA-10 | P1-005 | Rückwärts aus dem Stillstand beschleunigen und die Geschwindigkeit anhand des Simulationswerts prüfen. | Rückwärtsgeschwindigkeit überschreitet betragsmäßig 5 m/s nicht. Exakte numerische Toleranz muss in der technischen Spezifikation festgelegt sein; dieser Entwurf fügt keine hinzu. |
| QA-11 | P1-005, P1-006 | Antrieb loslassen und anschließend bremsen. | Beim Loslassen bleibt Bewegung aufgrund Trägheit bestehen; beim Bremsen erfolgt Verzögerung gemäß 9 m/s². |
| QA-12 | P1-007 | Im Stillstand lenken, dann bei Vorwärtsfahrt lenken. | Im Stillstand ändert sich die Ausrichtung nicht; bei Vorwärtsfahrt reagiert das Fahrzeug in Eingaberichtung. |
| QA-13 | P1-007 | Bei Rückwärtsfahrt links und rechts lenken. | Lenkreaktion wirkt entsprechend der entgegengesetzten Kurvenbewegung aus D13. |
| QA-14 | P1-007 | Lenkreaktion bei niedriger und höherer Geschwindigkeit vergleichen. | Bei sehr geringer Geschwindigkeit ist die Reaktion reduziert; mit steigender relativer Geschwindigkeit sinkt die Lenkempfindlichkeit kontinuierlich. Ein quantitativer Vergleich bleibt von der späteren technischen Lenkfunktion abhängig. |
| QA-15 | P1-002, P1-019 | Mindestens fünf Minuten ununterbrochen vorwärts fahren. | Kein sichtbares oder erreichbares Straßenende; während des Tests keine Pause und kein Neustart. |
| QA-16 | P1-002, P1-019 | Mindestens fünf Minuten ununterbrochen rückwärts fahren. | Kein sichtbares oder erreichbares Straßenende; separater Test ohne Pause und Neustart. |
| QA-17 | P1-008 | Fahrzeugrechteck so positionieren, dass ein Teil die äußere Fahrbahngrenze überschreitet, ohne die 2-Meter-Grenze zu erreichen. | `offRoad = true`; innere Spurmarkierungen allein lösen den Zustand nicht aus. |
| QA-18 | P1-008 | Fahrzeug vollständig innerhalb der äußeren Fahrbahngrenzen positionieren, nachdem es zuvor außerhalb war. | `offRoad = false`, sobald das gesamte Fahrzeugrechteck wieder innerhalb liegt. |
| QA-19 | P1-009 | Fahrzeug außerhalb der Fahrbahn, aber unterhalb der Abbruchgrenze steuern. | Fahrzeug bleibt kontrollierbar; keine automatische Rückführung oder Positions-/Richtungskorrektur. |
| QA-20 | P1-010, P1-011 | Die 2-Meter-Grenze nach der vom Projektinhaber bestätigten geometrischen Messregel erreichen. | Simulation hält an und zeigt die festgelegte Abbruchmeldung. Bis die Messregel bestätigt und technisch spezifiziert ist, ist dieser Grenztest nicht vollständig ausführbar. |
| QA-21 | P1-010, P1-012 | Nach Abbruch durch Fahrbahnbegrenzung Fortsetzen und Neustart auslösen. | Fortsetzen setzt die Simulation nicht fort; Neustart stellt Fahrzeug- und Simulationszustand auf den Anfangszustand zurück. |
| QA-22 | P1-012 | Anwendung öffnen und Start betätigen. | Simulation befindet sich zunächst in Bereitschaft und beginnt erst nach Start. |
| QA-23 | P1-012 | Laufende Simulation pausieren und fortsetzen. | Pause hält den Simulationsfortschritt an; Fortsetzen nimmt ihn wieder auf. |
| QA-24 | P1-013 | Neustart auslösen und den Zustand vor/nachher vergleichen. | Fahrzeug und Simulation sind im definierten Anfangszustand; Projekt-/Technikeinstellungen und gespeicherte Daten bleiben unverändert. |
| QA-25 | P1-018 | Während eine oder mehrere Tasten gehalten werden, Browser-Tab wechseln oder Fenster minimieren; danach zurückkehren. | Eingaben sind zurückgesetzt; Simulation ist pausiert und bleibt pausiert, bis Fortsetzen bewusst betätigt wird. |
| QA-26 | P1-014, P1-015, P1-020 | Anwendung in aktuellen stabilen Chrome-, Firefox- und Edge-Versionen bei mindestens 1280 × 720 öffnen. | Fahransicht und Bedienung sind in jedem unterstützten Browser verfügbar. |
| QA-27 | P1-014, P1-015 | Browserfenster innerhalb des unterstützten Bereichs in der Größe ändern und die Ansicht erneut prüfen. | Darstellung passt sich an; die Simulation wird durch Größenänderung nicht destabilisiert. |
| QA-28 | P1-015 | Sprache und Schaltflächen prüfen; Schaltflächen mit Maus bedienen. | Oberfläche ist deutschsprachig und Schaltflächen sind mit der Maus bedienbar. |
| QA-29 | P1-016 | Vorwärtsfahrt, Rückwärtsfahrt und Stillstand nacheinander herstellen. | Geschwindigkeitsanzeige ist jeweils positiv, negativ beziehungsweise 0 km/h und aktualisiert sich fortlaufend. |
| QA-30 | P1-017 | Fahrzeugausrichtung und Vorwärts-/Rückwärtsfahrt prüfen. | Anzeige zeigt die Ausrichtung und unterscheidet die Bewegungsrichtung anhand der Simulationswerte. |
| QA-31 | P1-011, P1-008 | Fahrzeug teilweise außerhalb und anschließend vollständig innerhalb der Fahrbahn darstellen lassen. | Teilweise außerhalb ist das Fahrzeug deutlich rot; `offRoad`-Status wird sichtbar und verschwindet erst bei vollständiger Rückkehr. |
| QA-32 | Abschnitt 3.2 | Fahransicht auf ausdrücklich ausgeschlossene Funktionen prüfen. | Kein Verkehr, keine Sensorik, kein neuronales Netz, kein Training und keine Netzspeicherung als Teil von Stufe 1. |

### 9.3 QA-Ausführbarkeit und fehlende Toleranzen

Die Produktwerte sind festgelegt, aber dieser Entwurf erfindet keine numerischen Toleranzen für Messungen, Rundung, numerische Integration oder Lenkreaktion. Die technische Spezifikation muss ein Verfahren bereitstellen, mit dem die Sollwerte reproduzierbar geprüft werden können. Fehlt dort eine notwendige Toleranz oder ein Messverfahren, dokumentiert QA die betroffene Prüfung als nicht vollständig spezifiziert beziehungsweise nicht ausführbar und fragt nach; QA schätzt keinen Wert.

Der QA-Agent leitet seine Tests ausschließlich aus freigegebenen Spezifikationen und verbindlichen Projektregeln ab. Die Prüfschritte in diesem Entwurf sind keine Freigabe, keine Testergebnisse und kein Ersatz für die unabhängige QA-Prüfung.

## 10. Vorgeschlagene Abnahmeregel

**[PRODUKTVORSCHLAG – NICHT BESCHLOSSEN]** Der Product Manager schlägt vor, Ausbaustufe 1 erst dann zur Abnahme vorzulegen, wenn:

- alle Muss-Anforderungen P1-001 bis P1-020 umgesetzt sind;
- alle nach Freigabe ausführbaren Abnahmekriterien aus Abschnitt 9 bestanden sind;
- nicht ausführbare oder offene Prüfungen nachvollziehbar dokumentiert sind;
- keine abnahmerelevanten QA-Befunde offen sind;
- die Browser-Vorführung manuelle Steuerung, Fahrphysik und Straßenverlassen nachvollziehbar zeigt.

Dies ist nur ein Vorschlag. Die Abnahme und die Freigabe trifft ausschließlich der Projektinhaber.

## 11. Offene Entscheidungen und technische Konkretisierungen

### 11.1 Offene Produktentscheidung

**O1-001 – Blockierend – `specs/road.md`, `specs/car.md`, `specs/simulation.md`:**

Wie genau ist die in D4 beschlossene größte Entfernung zwischen äußerer Fahrbahngrenze und äußerstem Punkt des Fahrzeugrechtecks mathematisch zu messen, wenn das Fahrzeug gedreht ist?

Bitte lege ausdrücklich fest:
- ob der Abstand eines außerhalb liegenden Punktes als kürzester senkrechter Abstand zur jeweiligen äußeren (unendlich fortgesetzten) Fahrbahngrenzlinie gemessen wird oder ob eine andere Distanzdefinition gelten soll;
- wie das Maximum über alle außerhalb liegenden Punkte des Fahrzeugrechtecks gebildet wird;
- wie die Regel anzuwenden ist, wenn Fahrzeugpunkte außerhalb beider äußerer Fahrbahngrenzen liegen.

Der Product Manager entscheidet diese Geometrie nicht. Die 2-Meter-Abbruchgrenze bleibt als Produktentscheidung bestehen, aber der exakte Grenztest ist bis zur Klärung nicht vollständig eindeutig.

### 11.2 Technische Konkretisierungen, die keine neuen Produktentscheidungen ersetzen

Folgende Details sind in den zuständigen Schnittstellenspezifikationen technisch festzulegen, ohne die Produktentscheidungen zu verändern:

- konkrete Fahrzeuglänge und -breite sowie Straßen- und Spurbreite (`specs/car.md`, `specs/road.md`);
- mathematische Umsetzung von Beschleunigung, Trägheit, Bremsung und Geschwindigkeitsbegrenzung (`specs/car.md`);
- mathematische Funktion der geschwindigkeitsrelativen Lenkempfindlichkeit (`specs/car.md`);
- Zustandsübergänge für Bereitschaft, Lauf, reguläre Pause und nicht fortsetzbaren Halt nach Fahrbahnbegrenzung (`specs/simulation.md`, `specs/ui.md`);
- Simulationsschnittstelle für Geschwindigkeit, Ausrichtung, Fahrtrichtung, `offRoad` und Abbruchstatus (`specs/simulation.md`);
- konkrete Reaktion der Eingabeerfassung auf Fokusverlust und Größenänderung (`specs/ui.md`);
- reproduzierbare Mess- und Vergleichsverfahren einschließlich erforderlicher numerischer Toleranzen, sofern sie für die Prüfung der festgelegten Produktwerte notwendig sind.

Diese technischen Festlegungen sind nicht durch den Product Manager vorweggenommen. Wo sie das beobachtbare Produktverhalten verändern würden, ist erneut der Projektinhaber zu fragen.

## 12. Entscheidungsnachweis und Änderungs-/Freigaberegel

Die Entscheidungen D1–D14 sind in den Abschnitten 3 bis 9 inhaltlich integriert. Diese Tabelle dient nur der Rückverfolgbarkeit und ersetzt oder verändert keine Anforderung.

| Entscheidung | Integrierte Abschnitte | Kurzinhalt |
|---|---|---|
| D1 | 3.1, 4.1, 9 | Gleichwertige Steuerung über WASD und Pfeiltasten; Leertaste als Bremse. |
| D2 | 3.1, 4.2, 9 | Gedrückthalten, Loslassen, gleichzeitige Eingaben, Aufhebung gegenläufiger Eingaben und Bremspriorität. |
| D3 | 3.1, 5.3, 9 | Beschleunigung 5 m/s², Vorwärtsmaximum 20 m/s, Rückwärtsmaximum 5 m/s, Bremsverzögerung 9 m/s² und Trägheit. |
| D4 | 3.1, 5.1, 5.2, 5.5, 5.6, 9, 11 | Drei Spuren, zwei äußere Grenzen, Fahrzeugrechteck, Verlassen bei teilweisem Austritt und 2-Meter-Grenze. |
| D5 | 3.1, 5.5, 9 | Fortlaufender boolescher Zustand `offRoad` mit Rücksetzung erst bei vollständiger Rückkehr. |
| D6 | 3.1, 5.7, 9 | Normale Darstellung, rote Fahrzeugmarkierung, Status- und Abbruchmeldung; Simulation liefert Zustand, UI zeigt ihn. |
| D7 | 3.1, 4.3, 5.6, 9 | Weiterfahrt und volle Steuerbarkeit außerhalb der Fahrbahn bis zur 2-Meter-Grenze; keine automatische Korrektur; danach nicht fortsetzbarer Halt. |
| D8 | 3.1, 4.3, 9 | Bereitschaft, Start, Pause, Fortsetzen und Neustart; Neustart setzt nur Fahrzeug- und Simulationszustand zurück. |
| D9 | 3.1, 5.1, 9 | Gerade Straße, drei Spuren, keine Kurven, endlos in beide Richtungen. |
| D10 | 3.1, 5.1, 9 | Getrennte ununterbrochene Mindesttests von je fünf Minuten vorwärts und rückwärts. |
| D11 | 3.1, 6, 9 | Chrome, Firefox, Edge aktuell stabil; Mindestauflösung 1280 × 720; responsive Ansicht, Maus und Tastatur, Deutsch, kein Touch-Muss. |
| D12 | 3.1, 5.8, 9 | Geschwindigkeit in km/h mit Vorzeichen und Anzeige von Ausrichtung sowie Vorwärts-/Rückwärtsfahrt. |
| D13 | 3.1, 5.4, 9 | Kein Lenken im Stand; umgekehrte Kurvenwirkung bei Rückwärtsfahrt; Lenkempfindlichkeit sinkt geschwindigkeitsrelativ und kontinuierlich. |
| D14 | 3.1, 4.4, 9 | Eingaben zurücksetzen und automatisch pausieren bei Fokusverlust; kein automatisches Fortsetzen. |

Dieser Entwurf ändert keine bestehende Spezifikation und ersetzt insbesondere nicht `specs/product.md`. Er bleibt ausdrücklich **Entwurf – nicht freigegeben**. Die Freigabetabelle der README und die Freigabe durch den Projektinhaber bleiben maßgeblich. Eine Umsetzung darf nicht allein auf diesen Entwurf gestützt werden, solange er nicht freigegeben ist.

