# Produktspezifikation – Ausbaustufe 2: Verkehr

<small>**Status: ENTWURF – NICHT FREIGEGEBEN**</small>

**Dokument:** \`specs/product-stufe-2-entwurf.md\`  
**Geltungsbereich:** DriveSim, Ausbaustufe 2 „Verkehr“  
**Grundlage:** \`specs/product-stufe-1-entwurf.md\` auf \`agent/product-manager\` (Entwurf, nicht freigegeben); README auf \`main\`; ausdrücklich getroffene Produktinhaberentscheidungen D1–D14  
**Verbindlichkeit:** Dieser Entwurf ist eine Entscheidungs- und Konkretisierungsgrundlage. Er ist keine Freigabe und darf nicht als alleinige Implementierungsgrundlage verwendet werden.

## 1. Zweck, Geltungsbereich und Leseschlüssel

Diese Spezifikation beschreibt die Erweiterung von DriveSim von Ausbaustufe 1 „Fahren“ auf Ausbaustufe 2 „Verkehr“. Sie übernimmt die fachlichen Grundlagen und die vom Projektinhaber getroffenen Entscheidungen für Ausbaustufe 1 und ergänzt ausschließlich den in der README ausgewiesenen Funktionsumfang für Ausbaustufe 2: weitere Fahrzeuge, Verkehr und Unfallerkennung.

Die neue Stufe ersetzt Ausbaustufe 1 nicht. Die manuelle Steuerung des Spielerfahrzeugs, die dreispurige endlose Straße, die beschlossene Fahrphysik, das Verhalten beim Verlassen der Fahrbahn sowie die Bedien- und Anzeigeanforderungen bleiben erhalten, soweit sie nicht ausdrücklich als spätere Stufe abgegrenzt sind.

Aussagen werden wie folgt gekennzeichnet:

- **[README-VORGABE]**: ausdrücklich aus der README auf \`main\` abgeleitete Vorgabe.
- **[PROJEKTINHABERENTSCHEIDUNG]**: ausdrücklich vom Projektinhaber getroffene Entscheidung, insbesondere D1–D14.
- **[PRODUKTVORSCHLAG]**: Vorschlag des Product Managers; erst nach Entscheidung und Freigabe verbindlich.
- **[OFFENE ENTSCHEIDUNG]**: für eine eindeutige Produktanforderung oder Abnahme fehlt eine Entscheidung des Projektinhabers.

Prüfaspekte aus Rollenanweisungen sind keine eigenständigen Produktanforderungen. Technische Implementierungsdetails werden nicht durch diese Produktspezifikation vorweggenommen.

## 2. Produktziel und Ergebnis von Ausbaustufe 2

### 2.1 Produktziel

**[README-VORGABE]** Nach Abschluss von Ausbaustufe 2 kann der Projektinhaber DriveSim im Browser mit einem manuell steuerbaren Spielerfahrzeug und weiteren Verkehrsteilnehmern beurteilen. Die Simulation erzeugt Verkehr auf der dreispurigen endlosen Straße und erkennt Zusammenstöße. Bei gleicher Seed-Vorgabe entsteht bei gleichen Ausgangsbedingungen derselbe Verkehr.

### 2.2 Ergebnis gegenüber Ausbaustufe 1

| Bereich | Grundlage aus Ausbaustufe 1 | Erweiterung in Ausbaustufe 2 |
|---|---|---|
| Straße | Dreispurig, gerade und in beide Fahrtrichtungen endlos | Bleibt Grundlage für den Verkehr; keine beschlossene Änderung der Straßenform |
| Spielerfahrzeug | Ein manuell steuerbares Fahrzeug | Bleibt manuell steuerbar; weitere Fahrzeuge kommen als Verkehr hinzu |
| Steuerung und Fahrphysik | D1–D3, D13 | Bleiben unverändert; Verkehr darf diese Vorgaben nicht stillschweigend verändern |
| Fahrbahnverlassen | D4–D7 | Bleibt erhalten; Kollisionserkennung ersetzt oder verändert diese Regeln nicht |
| Start, Pause, Fortsetzen, Neustart und Fokusverlust | D8 und D14 | Bleiben erhalten; Folgen einer Kollision sind zusätzlich zu entscheiden |
| Browser und Anzeige | D11 und D12 | Verkehr und Kollisionen müssen im Browser beurteilbar sein; konkrete Darstellung ist noch zu klären |
| Verkehr | Ausdrücklich ausgeschlossen | Weitere Fahrzeuge und reproduzierbare Verkehrserzeugung |
| Unfallerkennung | Ausdrücklich ausgeschlossen | Zusammenstöße werden erkannt |
| Sensoren | Nicht enthalten | Weiterhin erst Ausbaustufe 3 |
| Autonomes Fahren und Training | Nicht enthalten | Weiterhin erst Ausbaustufe 4 |
| Lernkurve und Speichern/Laden | Nicht enthalten | Weiterhin erst Ausbaustufe 5 |

### 2.3 Erfolg aus Produktsicht

**[README-VORGABE]** Das Produktziel dieser Stufe ist erreicht, wenn neben dem weiterhin funktionierenden Umfang aus Stufe 1 weitere Fahrzeuge als Verkehr vorhanden sind, Zusammenstöße erkannt werden und ein gleicher Seed bei gleichen Ausgangsbedingungen denselben Verkehr erzeugt.

Das in der README genannte spätere Erfolgskriterium von mindestens 8 aus 10 Testfahrten über jeweils 60 Sekunden nach dem Training gehört zu Ausbaustufe 4 und ist kein Abnahmekriterium für Ausbaustufe 2.

## 3. Umfang und Muss-Anforderungen

### 3.1 Übernommene Muss-Anforderungen aus Ausbaustufe 1

Die folgenden Anforderungen gelten in Ausbaustufe 2 weiter. Ihre fachliche Grundlage ist der Entwurf \`specs/product-stufe-1-entwurf.md\` sowie die dort dokumentierten Entscheidungen D1–D14. Die Kennzeichnung als Projektinhaberentscheidung gibt den im bisherigen Arbeitsverlauf ausdrücklich beschlossenen Inhalt wieder; sie bedeutet nicht, dass der zugrunde liegende Entwurf bereits freigegeben ist.

| ID | Herkunft | Weitergeltende Anforderung |
|---|---|---|
| P1-001 | [README-VORGABE] | Die Straße besitzt drei Fahrspuren. |
| P1-002 | [README-VORGABE] + [PROJEKTINHABERENTSCHEIDUNG D9] | Die Straße verläuft gerade und ist in beide Fahrtrichtungen endlos befahrbar. |
| P1-003 | [README-VORGABE] + [PROJEKTINHABERENTSCHEIDUNG D1–D2] | Es gibt ein manuell steuerbares Spielerfahrzeug. In Stufe 2 kommen weitere Fahrzeuge als Verkehr hinzu; die manuelle Steuerbarkeit des Spielerfahrzeugs bleibt bestehen. |
| P1-004 bis P1-007 | [README-VORGABE] + [PROJEKTINHABERENTSCHEIDUNG D1–D3, D13] | Das Spielerfahrzeug fährt vorwärts und rückwärts, bremst und lenkt gemäß den unten zusammengefassten Steuerungs- und Fahrphysikregeln. |
| P1-008 | [README-VORGABE] + [PROJEKTINHABERENTSCHEIDUNG D4–D7] | Das Verlassen der Fahrbahn wird anhand der Fahrzeuggeometrie erkannt und als Simulationszustand bereitgestellt. |
| P1-009 | [README-VORGABE] + [PROJEKTINHABERENTSCHEIDUNG D11–D12] | Die Stufe ist im Browser ausführbar und anhand der Simulationsergebnisse beurteilbar. Die festgelegten Browser-, Auflösungs-, Sprach- und Anzeigeanforderungen gelten weiter. |

### 3.2 Neue Muss-Anforderungen für Ausbaustufe 2

| ID | Kategorie | Anforderung |
|---|---|---|
| P2-001 | [README-VORGABE] | Die Simulation enthält neben dem manuell steuerbaren Spielerfahrzeug weitere Fahrzeuge als Verkehrsteilnehmer. |
| P2-002 | [README-VORGABE] | Die Simulation erzeugt und bewegt Verkehr auf der Straße. Die konkreten Erzeugungs-, Bewegungs- und Verteilungsregeln sind vor der Umsetzung durch Produktentscheidung und Spezifikation zu konkretisieren. |
| P2-003 | [README-VORGABE] | Die Simulation erkennt Zusammenstöße im Verkehr. Die erfassten Fahrzeugpaarungen und die genaue Definition eines Zusammenstoßes sind noch festzulegen. |
| P2-004 | [README-VORGABE] | Bei gleicher Seed-Vorgabe und gleichen Ausgangsbedingungen wird derselbe Verkehr erzeugt. Die für einen reproduzierbaren Vergleich relevanten Verkehrsdaten müssen in entsprechenden Simulationszuständen übereinstimmen. |
| P2-005 | [README-VORGABE] | Die zusätzlichen Fahrzeuge und die Unfallerkennung müssen im Browser so beurteilbar sein, dass der Projektinhaber das Ergebnis der Ausbaustufe erkennen kann. |
| P2-006 | [README-VORGABE] + Architekturvorgabe der README | Die Simulation berechnet Verkehr und Zusammenstöße. Die UI stellt die von der Simulation gelieferten Fahrzeuge und Kollisionsinformationen dar und berechnet weder Verkehr noch Kollisionen selbst. |

### 3.3 Grenzen des Umfangs

**[README-VORGABE]** Ausbaustufe 2 umfasst Verkehr und Unfallerkennung. Daraus folgt keine Freigabe oder Vorwegnahme der späteren Funktionen:

- **Ausbaustufe 3 – Sensoren:** Das Spielerfahrzeug misst noch keine Abstände zu Fahrzeugen oder Straßenrand; Sensorstrahlen und Sensoranzeigen gehören nicht zu Stufe 2.
- **Ausbaustufe 4 – Lernen:** Kein neuronales Netz steuert das Fahrzeug; kein autonomes Fahren, keine Generationen, Fitnessberechnung oder Trainingsschleife.
- **Ausbaustufe 5 – Fortschritt:** Keine Lernkurve sowie kein Speichern, Laden oder erneutes Abspielen neuronaler Netze.

**[OFFENE ENTSCHEIDUNG]** Ob neben den Fahrzeugen weitere Hindernisse oder statische Objekte vorkommen sollen, ist nicht durch den Umfang „Verkehr und Unfallerkennung“ festgelegt. Sie werden daher nicht als Muss-Anforderung aufgenommen.

## 4. Weitergeltende Steuerungs- und Fahrphysikregeln aus D1–D3 und D13

Die folgenden Regeln gelten für das Spielerfahrzeug unverändert weiter. Sie sind keine neuen Entscheidungen für Stufe 2.

### 4.1 Tastatursteuerung – D1

**[PROJEKTINHABERENTSCHEIDUNG D1]**

| Aktion | Tasten |
|---|---|
| Vorwärtsfahren | W oder Pfeil nach oben |
| Rückwärtsfahren | S oder Pfeil nach unten |
| Links lenken | A oder Pfeil nach links |
| Rechts lenken | D oder Pfeil nach rechts |
| Bremsen | Leertaste |

WASD und Pfeiltasten werden gleichwertig unterstützt. Die Maus dient der Bedienung der Schaltflächen; Touchsteuerung ist nicht erforderlich.

### 4.2 Gehaltene und gleichzeitige Eingaben – D2

**[PROJEKTINHABERENTSCHEIDUNG D2]**

- Eine Fahr- oder Lenkaktion bleibt aktiv, solange die zugehörige Taste gehalten wird. Beim Loslassen endet diese Eingabe.
- Mehrere Tasten dürfen gleichzeitig gedrückt sein.
- Vorwärts- und Rückwärtseingabe heben sich gegenseitig auf.
- Links- und Rechtseingabe heben sich gegenseitig auf.
- Vorwärts- oder Rückwärtsfahrt darf mit einer Lenkeingabe kombiniert werden.
- Die Bremse hat Vorrang vor dem Antrieb. Bei gleichzeitigem Bremsen und Vorwärts- oder Rückwärtseingabe wird kein Antrieb erzeugt; das Fahrzeug wird mit der festgelegten Bremsverzögerung bis zum Stillstand abgebremst.
- Bremsen setzt die Geschwindigkeit nicht augenblicklich auf null.

### 4.3 Fahrphysik – D3

**[PROJEKTINHABERENTSCHEIDUNG D3]**

| Größe | Festlegung |
|---|---:|
| Beschleunigung | 5 m/s² |
| Maximale Vorwärtsgeschwindigkeit | 20 m/s = 72 km/h |
| Maximale Rückwärtsgeschwindigkeit | 5 m/s = 18 km/h |
| Bremsverzögerung | 9 m/s² |

Geschwindigkeit und Bewegungsrichtung ändern sich nicht sprunghaft. Das Fahrzeug besitzt Trägheit: Das Loslassen des Gaspedals bewirkt nicht automatisch einen sofortigen Stillstand. Die Werte und Einheiten sind in der technischen Konkretisierung konsistent abzubilden.

### 4.4 Lenkverhalten – D13

**[PROJEKTINHABERENTSCHEIDUNG D13]**

- Im Stillstand verändert eine Lenkeingabe die Fahrzeugausrichtung nicht.
- Bei Vorwärtsfahrt wirkt die Lenkung in die angeforderte Richtung.
- Bei Rückwärtsfahrt wirkt die Lenkung auf die Kurvenbewegung entgegengesetzt.
- Bei sehr geringer Geschwindigkeit nimmt die Lenkreaktion entsprechend ab.
- Mit zunehmender Geschwindigkeit wird die Lenkempfindlichkeit deutlich reduziert.
- Die Lenkempfindlichkeit richtet sich dynamisch nach der aktuellen Geschwindigkeit im Verhältnis zur jeweils im Projekt konfigurierten Höchstgeschwindigkeit. Sie darf nicht fest auf 72 km/h ausgelegt sein.
- Die Lenkreaktion bleibt kontinuierlich und nachvollziehbar; sprunghafte oder unkontrollierbare Richtungswechsel sind unzulässig.
- Das Modell muss später um weitere physikalische Faktoren erweiterbar sein.

**[OFFENE TECHNISCHE KONKRETISIERUNG]** Die mathematische Funktion der Lenkempfindlichkeit wird in der technischen Spezifikation festgelegt. Diese Produktspezifikation bestimmt keine Formel.

## 5. Straße, Fahrzeuggeometrie und Fahrbahnverlassen – D4 bis D7 und D9

### 5.1 Straße und Fahrspuren

**[PROJEKTINHABERENTSCHEIDUNG D9]** Die Straße ist in dieser Ausbaustufe gerade, besitzt drei Fahrspuren und ist in beide Fahrtrichtungen endlos befahrbar. Kurven sind nicht Bestandteil der Stufen 1 und 2.

**[PROJEKTINHABERENTSCHEIDUNG D4]** Die Straße hat zwei äußere Fahrbahngrenzen. Fahrspurmarkierungen innerhalb der Straße sind keine äußeren Fahrbahngrenzen; ein Spurwechsel innerhalb der Fahrbahn ist zulässig.

### 5.2 Fahrzeuggeometrie und Zustand \`offRoad\`

**[PROJEKTINHABERENTSCHEIDUNG D4–D5]**

- Das Spielerfahrzeug wird geometrisch als Rechteck mit Länge und Breite behandelt.
- Sobald irgendein Teil dieses Rechtecks außerhalb einer äußeren Fahrbahngrenze liegt, gilt \`offRoad = true\`.
- \`offRoad\` bleibt wahr, solange sich irgendein Teil des Fahrzeugrechtecks außerhalb der Fahrbahn befindet.
- Erst wenn das gesamte Fahrzeugrechteck wieder innerhalb der Fahrbahngrenzen liegt, wird \`offRoad = false\`.
- Der Zustand wird fortlaufend im Simulationszustand aktualisiert.

### 5.3 2-Meter-Abbruchgrenze

**[PROJEKTINHABERENTSCHEIDUNG D4–D7]** Die größte Entfernung zwischen der äußeren Fahrbahngrenze und dem äußersten Punkt des Fahrzeugrechtecks wird betrachtet. Bei Erreichen von 2 Metern außerhalb der Fahrbahn wird die Simulation angehalten.

Innerhalb dieser 2-Meter-Grenze läuft die Simulation normal weiter. Das Spielerfahrzeug bleibt steuerbar; es gibt keine automatische Rückführung und keine automatische Positions- oder Richtungskorrektur. Nach Erreichen der Grenze bleibt die Simulation angehalten und kann erst nach einem Neustart wieder gestartet werden.

**[OFFENE ENTSCHEIDUNG – GEOMETRIE]** Für ein gedrehtes Fahrzeug ist die Messregel noch nicht vollständig mathematisch eindeutig. Es fehlt die Festlegung, ob der Abstand als senkrechter/kürzester euklidischer Abstand zur jeweiligen äußeren Fahrbahngrenze gemessen werden soll und wie das Maximum über die außerhalb liegenden Punkte des Rechtecks bestimmt wird. Diese Festlegung darf nicht durch die technische Umsetzung oder QA angenommen werden. Siehe Rückfrage O2-001.

### 5.4 Sichtbare Rückmeldung

**[PROJEKTINHABERENTSCHEIDUNG D6]**

| Situation | Erwartete Darstellung |
|---|---|
| Fahrzeug vollständig auf der Fahrbahn | Normale Fahrzeugdarstellung |
| Fahrzeug teilweise außerhalb der Fahrbahn | Fahrzeug wird deutlich rot dargestellt |
| Fahrzeug außerhalb der Fahrbahn | Status „Außerhalb der Fahrbahn“ |
| 2-Meter-Grenze erreicht | Simulation wird angehalten; Meldung „Simulation beendet – Fahrbahnbegrenzung überschritten“ |

Die Simulation berechnet den Zustand. Die UI zeigt ihn an und berechnet nicht selbst, ob das Fahrzeug die Fahrbahn verlassen hat.

### 5.5 Wechselwirkung mit Verkehr

**[OFFENE ENTSCHEIDUNG]** Die bisherigen Entscheidungen legen nicht fest, ob und wie Verkehrsteilnehmer auf das Verlassen der Fahrbahn reagieren oder ob sie selbst die Fahrbahn verlassen dürfen. Ebenso ist nicht entschieden, ob ein Verlassen der Fahrbahn als Unfall gilt. Diese Regeln werden nicht aus \`offRoad\` oder der 2-Meter-Abbruchgrenze abgeleitet.

## 6. Start, Pause, Neustart und Fokusverlust – D8 und D14

### 6.1 Simulationsbedienung

**[PROJEKTINHABERENTSCHEIDUNG D8]**

| Aktion/Zustand | Verhalten |
|---|---|
| Bereitschaft | Beim Öffnen der Anwendung ist die Simulation bereit, aber noch nicht gestartet. |
| Start | Startet die Simulation über eine sichtbare Start-Schaltfläche. |
| Pause | Hält die Simulation jederzeit an. |
| Fortsetzen | Setzt eine regulär pausierte Simulation fort. |
| Neustart | Setzt ausschließlich den Simulationszustand und den Fahrzeugzustand auf den definierten Anfangszustand zurück. |
| Abbruch an der 2-Meter-Grenze | Simulation bleibt angehalten; Fortsetzen ist nicht möglich, Neustart ist erforderlich. |

Ein Neustart darf Projekteinstellungen, technische Konfigurationen, Spezifikationen, gespeicherte Daten oder Projektdateien nicht verändern, löschen oder zurücksetzen. Er darf auch nicht die Anwendung selbst neu konfigurieren oder neu laden. Der Neustart ist ausschließlich eine Aktion innerhalb der Simulation.

### 6.2 Fokusverlust

**[PROJEKTINHABERENTSCHEIDUNG D14]** Wenn das Browserfenster den Fokus verliert, der Tab gewechselt oder das Fenster minimiert wird:

1. werden alle aktiven Tastatureingaben zurückgesetzt;
2. erhält das Fahrzeug keine weiteren Antriebs- oder Lenkbefehle aus zuvor gedrückten Tasten;
3. wird die Simulation automatisch pausiert;
4. läuft die Simulation nicht unkontrolliert weiter;
5. bleibt sie nach Rückkehr in das Browserfenster pausiert;
6. muss der Nutzer sie bewusst über die Fortsetzen-Schaltfläche wieder starten.

**[OFFENE ENTSCHEIDUNG]** Ob ein Fokusverlust auch die Erzeugung beziehungsweise interne Fortschaltung des Verkehrs vollständig anhält, folgt aus der Pause der Simulation; eine davon getrennte Hintergrundverarbeitung ist nicht vorgesehen und darf nicht angenommen werden.

## 7. Browser, Sprache und Anzeigen – D11 und D12

### 7.1 Unterstützte Umgebung

**[PROJEKTINHABERENTSCHEIDUNG D11]**

- Aktuelle stabile Versionen von Google Chrome, Mozilla Firefox und Microsoft Edge.
- Mindestauflösung: 1280 × 720 Pixel.
- Die Darstellung passt sich an unterschiedliche Browserfenstergrößen innerhalb des unterstützten Bereichs an.
- Eine Größenänderung darf die Simulation nicht destabilisieren.
- Eingaben: Tastatur gemäß D1 und Maus für Schaltflächen.
- Touchsteuerung ist nicht erforderlich.
- Sprache der Oberfläche: Deutsch.

### 7.2 Geschwindigkeits- und Richtungsanzeige

**[PROJEKTINHABERENTSCHEIDUNG D12]**

- Die Geschwindigkeitsanzeige zeigt die aktuelle Geschwindigkeit des Spielerfahrzeugs in km/h.
- Vorwärtsfahrt wird positiv, Rückwärtsfahrt negativ und Stillstand mit 0 km/h dargestellt.
- Die Anzeige aktualisiert sich fortlaufend anhand des Simulationszustands.
- Die Richtungsanzeige zeigt die aktuelle Ausrichtung des Fahrzeugs und unterscheidet Vorwärts- von Rückwärtsfahrt.
- Die UI berechnet weder Geschwindigkeit noch Bewegung selbst, sondern zeigt die von der Simulation gelieferten Werte an.

**[OFFENE ENTSCHEIDUNG]** Die konkrete Darstellung der weiteren Verkehrsteilnehmer und der erkannten Kollisionen ist noch festzulegen. Für die Beurteilung im Browser muss jedoch erkennbar sein, dass weitere Fahrzeuge vorhanden sind und ob eine Kollision erkannt wurde.

## 8. Reproduzierbarkeit und Seed – P2-004

### 8.1 Produktanforderung

**[README-VORGABE]** Derselbe Seed erzeugt denselben Verkehr.

Für einen sinnvollen Vergleich bedeutet dies auf Produktebene: Werden zwei Läufe mit demselben Seed und denselben Ausgangsbedingungen gestartet, muss die erzeugte Verkehrsentwicklung in den entsprechenden Simulationszuständen übereinstimmen. Dazu gehören die für den Verkehr relevanten beobachtbaren Eigenschaften, beispielsweise welche Fahrzeuge erscheinen und deren Positionen und Bewegungszustände im jeweiligen Simulationszeitpunkt.

Diese Beschreibung legt keine Zufallsalgorithmik, Datenstruktur, Zeitschrittgröße oder technische Seed-Verwaltung fest.

### 8.2 Abgrenzung

- Die Seed-Reproduzierbarkeit des Verkehrs ist eine Muss-Anforderung von Stufe 2.
- Die README beschreibt getrennte Zufallsfolgen für Verkehr und Training als Teil ihres technischen Vorschlags. Training ist in Stufe 2 nicht enthalten; daraus wird hier keine zusätzliche Produktanforderung abgeleitet.
- Es wird nicht gefordert, dass unterschiedliche Seeds zwingend unterschiedliche Verkehrsszenarien erzeugen.
- Ob der Seed durch den Nutzer eingegeben, angezeigt oder aus einer Voreinstellung übernommen wird, ist noch nicht entschieden.

## 9. Abnahmekriterien

Produktanforderungen beschreiben das erwartete Verhalten. Die nachstehenden QA-Prüfschritte beschreiben, wie dieses Verhalten später reproduzierbar überprüft werden kann. Sie sind keine Implementierungsanweisung und setzen eine freigegebene Konkretisierung der offenen Punkte voraus.

### 9.1 Produktseitige Abnahmekriterien

| ID | Zugeordnete Anforderung | Beobachtbares Sollverhalten |
|---|---|---|
| AC-01 | P1-001, P1-002, D9 | Die Straße besitzt drei Fahrspuren, verläuft gerade und zeigt bei fortgesetzter Fahrt in beide Richtungen kein erreichbares Straßenende. |
| AC-02 | P1-003, D1, D2 | Das Spielerfahrzeug lässt sich mit WASD und gleichwertig mit den Pfeiltasten steuern; Leertaste bremst. |
| AC-03 | P1-004 bis P1-007, D2, D3 | Gehaltene Eingaben wirken bis zum Loslassen; gleichzeitige und gegenläufige Eingaben verhalten sich gemäß D2. Beschleunigung, Geschwindigkeitsgrenzen und Bremsverzögerung entsprechen D3. |
| AC-04 | P1-007, D13 | Lenkung im Stillstand, bei Vorwärts- und Rückwärtsfahrt sowie die geschwindigkeitsabhängige Reduktion der Lenkempfindlichkeit entsprechen D13. |
| AC-05 | P1-008, D4, D5 | Sobald irgendein Teil des Spielerfahrzeug-Rechtecks außerhalb der äußeren Fahrbahngrenze liegt, ist \`offRoad = true\`; erst wenn das gesamte Rechteck wieder innerhalb liegt, wird der Zustand falsch. |
| AC-06 | P1-008, D4–D7 | Innerhalb der 2-Meter-Grenze bleibt das Fahrzeug steuerbar; bei Erreichen der festgelegten 2-Meter-Grenze wird die Simulation angehalten und die festgelegte Meldung angezeigt. Die geometrische Messmethode muss zuvor entschieden sein. |
| AC-07 | P1-008, D6 | Teilweises Verlassen wird durch die rote Fahrzeugdarstellung und den Status „Außerhalb der Fahrbahn“ erkennbar; an der Abbruchgrenze erscheint die festgelegte Abschlussmeldung. |
| AC-08 | D8, D14 | Start, reguläre Pause, Fortsetzen und Neustart verhalten sich wie festgelegt. Nach Grenzabbruch ist Fortsetzen ausgeschlossen. Nach Fokusverlust sind Eingaben zurückgesetzt und die Simulation bleibt pausiert. |
| AC-09 | D11, D12 | Die Anwendung ist in den festgelegten Browsern und innerhalb des unterstützten Auflösungsbereichs bedienbar. Geschwindigkeit und Richtung werden mit den festgelegten Vorzeichen, Einheiten und Bedeutungen angezeigt. |
| AC-10 | P2-001, P2-002 | Neben dem Spielerfahrzeug sind weitere Verkehrsteilnehmer vorhanden; der Verkehr wird durch die Simulation erzeugt und bewegt. Die konkreten Verkehrseigenschaften müssen zuvor freigegeben festgelegt sein. |
| AC-11 | P2-004 | Zwei Läufe mit identischem Seed und identischen Ausgangsbedingungen erzeugen an korrespondierenden Simulationszeitpunkten dieselbe Verkehrsentwicklung. |
| AC-12 | P2-003, P2-005, P2-006 | Ein nach der freigegebenen Kollisionsdefinition herbeigeführter Zusammenstoß wird von der Simulation erkannt und in der Browseransicht entsprechend dem festgelegten Anzeigeverhalten sichtbar. |

### 9.2 QA-Prüfschritte

| QA-ID | Prüfschritt | Erwartetes Ergebnis / Einschränkung |
|---|---|---|
| QA-01 | Stufe-1-Regressionsprüfung der Straße: getrennte, ununterbrochene Vorwärts- und Rückwärtsfahrt jeweils mindestens 5 Minuten | In beiden Läufen erscheint kein sichtbares oder erreichbares Straßenende. Die bereits beschlossenen Testbedingungen aus D10 gelten weiter. |
| QA-02 | Spielerfahrzeug mit beiden Tastaturschemata steuern; Tasten einzeln halten und loslassen | Die Eingaben und ihre Beendigung entsprechen D1 und D2. |
| QA-03 | Gegenläufige Eingaben sowie Bremse in Kombination mit Vorwärts- und Rückwärtseingabe prüfen | Die Aufhebung und Bremspriorität entsprechen D2; das Fahrzeug wird nicht augenblicklich auf null gesetzt. |
| QA-04 | Beschleunigung, Vorwärts-/Rückwärtsgrenzen und Bremsen anhand der festgelegten Werte prüfen | 5 m/s², 20 m/s, 5 m/s und 9 m/s² werden eingehalten. Eine numerische Toleranz ist nicht festgelegt und darf QA nicht erfinden. |
| QA-05 | Lenkung im Stillstand, bei Vorwärtsfahrt, Rückwärtsfahrt und unterschiedlichen Anteilen der konfigurierten Höchstgeschwindigkeit prüfen | Das qualitative Verhalten entspricht D13. Die genaue quantitative Prüfung bleibt von der technischen Lenkfunktion und einer noch festzulegenden Toleranz abhängig. |
| QA-06 | Fahrzeugrechteck schrittweise über die äußere Fahrbahngrenze bewegen und wieder vollständig zurückführen | \`offRoad\` folgt D5. Die 2-Meter-Prüfung bleibt blockiert, bis die geometrische Messmethode entschieden ist. |
| QA-07 | Start, Pause, Fortsetzen, Neustart, Grenzabbruch und Fokusverlust prüfen | Die Zustandsübergänge entsprechen D8 und D14; Neustart verändert ausschließlich den Simulations- und Fahrzeugzustand. |
| QA-08 | Browserprüfung in Chrome, Firefox und Edge bei mindestens 1280 × 720 sowie nach Fenstergrößenänderung | Bedienbarkeit und Stabilität entsprechen D11. |
| QA-09 | Verkehr mit festgelegtem Seed und identischen Ausgangsbedingungen zweimal ausführen und korrespondierende Zustände vergleichen | Die Verkehrsentwicklung ist identisch. Seeds und Einstellungen werden vor dem Test festgelegt und protokolliert. |
| QA-10 | Verkehrsteilnehmer im Browser beobachten | Weitere Fahrzeuge sind sichtbar und vom Spielerfahrzeug unterscheidbar, sofern die noch ausstehende Darstellungsentscheidung dies festlegt. |
| QA-11 | Eine Kollision gemäß freigegebener Definition herbeiführen und eine Nicht-Kollision als Kontrollfall prüfen | Die Simulation meldet den Zusammenstoß im Kollisionsfall und keinen Zusammenstoß im Kontrollfall. Der Test ist erst nach Definition der Kollisionsgeometrie und Kollisionspartner ausführbar. |
| QA-12 | Nach einer erkannten Kollision die festgelegte Reaktion und Anzeige prüfen | Nur ausführbar, wenn der Projektinhaber die Folgen und Anzeige einer Kollision festgelegt hat. Es wird keine automatische Bremsung, Pause, Beendigung oder Neustartreaktion vorausgesetzt. |

### 9.3 QA-Grundsätze

- Jeder Test verweist auf die zugehörige Anforderung und die freigegebene Spezifikationsversion.
- Seeds, Ausgangsbedingungen und Testumfang werden vor dem Lauf festgelegt und protokolliert.
- QA wählt keine nachträglich günstigen Läufe aus.
- Fehlen Sollwerte, Toleranzen oder eine eindeutige geometrische Definition, erfindet QA sie nicht; der Punkt wird als nicht ausführbar beziehungsweise als Spezifikationslücke dokumentiert.
- Mit Stufe 2 sind auch die Abnahmekriterien der vorherigen Stufe erneut zu prüfen, soweit sie vom neuen Stand betroffen sind.

## 10. Abhängigkeiten und Zuständigkeiten der späteren Konkretisierung

| Dokument | Für Stufe 2 zu konkretisieren | Zugeordnete Anforderungen |
|---|---|---|
| \`specs/product.md\` | Querschnittsregeln zu Seed, Determinismus und Einheiten; die README verweist hierfür auf Abschnitt 6, die Datei ist auf \`main\` derzeit leer | P2-004 |
| \`specs/traffic.md\` | Verkehrserzeugung, Verkehrsteilnehmer, Bewegungs- und Verteilungsregeln, reproduzierbare Verkehrsdaten und relevante Grenzfälle | P2-001, P2-002, P2-004 |
| \`specs/car.md\` | Fahrzeuggeometrie und Kollisionsgrundlage; Abgrenzung zwischen Spielerfahrzeug und Verkehrsteilnehmern | P2-003 |
| \`specs/simulation.md\` | Simulationszustand und Schnittstelle für Verkehr sowie Kollisionsinformationen; Zustandsübergänge gemäß freigegebener Produktentscheidung | P2-002 bis P2-006 |
| \`specs/ui.md\` | Sichtbare Darstellung der Verkehrsteilnehmer und der von der Simulation gelieferten Kollisionsinformation; Bedienung des Seeds nur, falls beschlossen | P2-005, P2-006 |
| \`specs/road.md\` | Bestätigung der fortgeltenden dreispurigen, geraden und endlosen Straßenbasis | P1-001, P1-002 |

Die README sieht vor, dass zuerst die Simulation in \`main\` verfügbar gemacht und anschließend die UI darauf aufgebaut wird. Die UI berechnet keine Fahrphysik, keinen Verkehr und keine Kollisionen. Die genauen Schnittstellenfelder und Einheiten gehören in \`specs/simulation.md\`.

**Repository-Befund:** Die README führt \`specs/traffic.md\` in der Spezifikations- und Freigabetabelle; die Datei war auf \`main\` unter diesem Pfad nicht abrufbar. Die Freigabetabelle kennzeichnet die Traffic-Spezifikation als Entwurf. Dieser Product-Manager-Entwurf legt keine bestehende Datei an oder ändert sie.

## 11. Nicht-Ziele und spätere Ausbaustufen

| Funktion | Status in Ausbaustufe 2 |
|---|---|
| Sensoren und Sensorstrahlen | Nicht enthalten; Ausbaustufe 3 |
| Neuronales Netz | Nicht enthalten; Ausbaustufe 4 |
| Autonomes Fahren | Nicht enthalten; Ausbaustufe 4 |
| Training, Generationen und Fitness | Nicht enthalten; Ausbaustufe 4 |
| Lernkurve | Nicht enthalten; Ausbaustufe 5 |
| Speichern und Laden neuronaler Netze | Nicht enthalten; Ausbaustufe 5 |
| Kurven auf der Straße | Nicht enthalten; D9 legt für die aktuelle Grundlage eine gerade Straße fest |
| Andere Hindernisarten als Verkehrsteilnehmer | Nicht beschlossen; keine Muss-Anforderung |

## 12. Offene Entscheidungen und Rückfragen

Die folgenden Punkte verhindern keine Erstellung dieses Entwurfs, verhindern aber eine vollständige technische Konkretisierung oder die abschließende Abnahme der betroffenen Anforderungen.

| ID | Priorität | Betroffene Anforderung/Dokumente | Fehlende Entscheidung |
|---|---|---|---|
| O2-001 | Blockierend für 2-m-Abnahme | P1-008; \`specs/road.md\`, \`specs/car.md\`, \`specs/simulation.md\` | Wie wird bei einem gedrehten Fahrzeug der Abstand zur äußeren Fahrbahngrenze mathematisch gemessen? Soll der senkrechte/kürzeste Abstand zur jeweiligen Grenze verwendet und das Maximum über alle außerhalb liegenden Punkte des Fahrzeugrechtecks gebildet werden? |
| O2-002 | Blockierend für Verkehrskonkretisierung | P2-001, P2-002; \`specs/traffic.md\` | Welche Verkehrsteilnehmer sollen auftreten und welche Unterschiede zwischen ihnen sind aus Produktsicht relevant? |
| O2-003 | Blockierend für Verkehrskonkretisierung | P2-002; \`specs/traffic.md\` | Wie viele Fahrzeuge beziehungsweise welche Verkehrsdichte sollen auftreten? Welche Regeln gelten für Erzeugung, Entfernung, Abstand und Verteilung auf die drei Spuren? |
| O2-004 | Blockierend für Verkehrskonkretisierung | P2-002; \`specs/traffic.md\` | In welche Richtung fahren die Verkehrsteilnehmer: nur in Fahrtrichtung des Spielerfahrzeugs, auch entgegen der Fahrtrichtung oder nach einer anderen Regel? |
| O2-005 | Blockierend für Verkehrskonkretisierung | P2-002; \`specs/traffic.md\` | Welche Geschwindigkeits- und Bewegungsregeln gelten für die Verkehrsteilnehmer? Sollen sie Spurwechsel oder sonstige Manöver ausführen? |
| O2-006 | Blockierend für Kollisionsabnahme | P2-003; \`specs/car.md\`, \`specs/traffic.md\` | Welche Fahrzeugpaarungen müssen auf Zusammenstoß geprüft werden: Spielerfahrzeug mit Verkehr, Verkehr untereinander oder beides? |
| O2-007 | Blockierend für Kollisionsabnahme | P2-003; \`specs/car.md\`, \`specs/traffic.md\` | Was gilt geometrisch als Zusammenstoß (zum Beispiel Berührung oder erst Überschneidung der Fahrzeugflächen)? Wie werden gedrehte Fahrzeuge behandelt? |
| O2-008 | Blockierend für Verhalten nach Unfall | P2-003, P2-005; \`specs/simulation.md\`, \`specs/ui.md\` | Welche Folge hat ein erkannter Zusammenstoß: nur Meldung/Zustand, automatische Pause, Simulationsende oder eine andere ausdrücklich festgelegte Reaktion? |
| O2-009 | Zu klären für UI/QA | P2-005, P2-006; \`specs/ui.md\` | Wie werden Verkehrsteilnehmer und ein erkannter Zusammenstoß im Browser dargestellt und voneinander unterscheidbar gemacht? |
| O2-010 | Zu klären für Reproduzierbarkeit/Bedienung | P2-004; \`specs/traffic.md\`, \`specs/ui.md\` | Wie wird der Seed für einen Lauf bereitgestellt und wie kann QA ihn reproduzierbar wiederverwenden? Nutzer-Eingabe, Anzeige und Standardwert sind nicht entschieden. |
| O2-011 | Zu klären für Regressionstests | P1-002, P2-002; \`specs/traffic.md\`, \`specs/simulation.md\` | Wie kann QA die aus Stufe 1 übernommenen fünfminütigen Vorwärts- und Rückwärtsfahrten isoliert prüfen, wenn der Verkehr währenddessen Kollisionen auslösen kann? Eine Abschaltfunktion für Verkehr ist nicht beschlossen. |
| O2-012 | Zu klären für Verkehr/Fahrbahnverlassen | P1-008, P2-002, P2-003; \`specs/traffic.md\`, \`specs/car.md\` | Dürfen Verkehrsteilnehmer die Fahrbahn verlassen, und zählt das als Unfall oder als eigener Zustand? |

### 12.1 Bereits entschiedene Punkte

Die Produktinhaberentscheidungen D1–D14 sind keine offenen Entscheidungen mehr. Sie sind in den Abschnitten 3 bis 7 dieser Spezifikation integriert. Ihre vollständigen Inhalte bleiben in der Grundlage aus Ausbaustufe 1 dokumentiert und werden hier für den Geltungsbereich von Stufe 2 ausdrücklich fortgeführt.

Weitere ausdrücklich getroffene Produktinhaberentscheidungen speziell zu Verkehr, Verkehrsdichte, Verkehrsverhalten oder Kollisionsfolgen wurden im bisherigen Arbeitsverlauf nicht gefunden. Solche Regeln werden daher nicht erfunden.

## 13. Konsistenz- und Vollständigkeitshinweise

1. **Stufengrenze:** Verkehr und Unfallerkennung sind die einzigen aus der README abgeleiteten neuen Funktionsbereiche für Stufe 2. Sensorik, Lernen und Speichern/Laden bleiben spätere Stufen.
2. **Spielerfahrzeug:** Die manuelle Steuerung und die Fahrphysik aus D1–D3 und D13 bleiben erhalten. Weitere Fahrzeuge ersetzen das Spielerfahrzeug nicht.
3. **Fahrbahnverlassen und Kollision:** \`offRoad\`, die 2-Meter-Abbruchgrenze und die Kollisionserkennung sind getrennte Produktaspekte. Es ist nicht entschieden, dass Fahrbahnverlassen einen Unfall darstellt.
4. **Kollisionsfolge:** Aus der Pflicht zur Erkennung folgt keine automatische Bremsung, Pause, Beendigung oder Neustartreaktion.
5. **Simulation/UI:** Die Simulation berechnet Verkehr und Kollisionen; die UI stellt die gelieferten Informationen dar. Die UI darf keine eigene Kollisions- oder Verkehrserkennungslogik enthalten.
6. **Seed:** Die gleiche Seed-Vorgabe muss denselben Verkehr erzeugen. Die genaue Seed-Bedienung und technische Zufallsverwaltung bleiben offen.
7. **2-Meter-Geometrie:** Die vom Projektinhaber beschlossene Grundregel wird erhalten; die mathematische Messmethode bleibt ausdrücklich offen.
8. **Freigabestatus:** Diese Datei und die zugrunde liegende Stage-1-Datei sind Entwürfe. Die README-Freigabetabelle auf \`main\` weist keine freigegebene Stage-2-Produktspezifikation aus.

## 14. Freigabegrenze

Diese Spezifikation ist ein Product-Manager-Entwurf. Sie erteilt keine Freigabe, ersetzt keine Schnittstellenspezifikation und erteilt keinen Implementierungsauftrag. Vor einer Freigabe müssen die offenen Produktentscheidungen beantwortet und die betroffenen technischen Spezifikationen durch den Projektinhaber konkretisiert und freigegeben werden.
