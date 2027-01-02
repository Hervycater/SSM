# Entscheidungen für Ausbaustufe 1

Diese Datei enthält alle Entscheidungen des Projektinhabers zu Ausbaustufe 1 (D1 bis D45). Status aller Einträge: beschlossen.

| Abschnitt | Entscheidungen | Entscheidungsdatum |
|---|---|---|
| 1. Produktentscheidungen | D1 bis D26 | bis 31.12.2026 |
| 2. 2-Meter-Abbruchgrenze | D27 bis D30 | 01.01.2027 |
| 3. Technischer Rahmen | ohne eigene Nummer (TF-01) | 02.01.2027 |
| 4. Technische Spezifikationen | D31 bis D44 | 02.01.2027 |

## 1. Produktentscheidungen (D1 bis D26)

D1 bis D14 wurden bis zum 30.12.2026 getroffen, D15 bis D26 am 31.12.2026. Die Texte sind Zusammenfassungen des Product Managers. Verbindlich ausformuliert sind die Regeln in `specs/product-stufe-1.1.md`, Version 1.1, in den genannten Abschnitten.

| ID | Titel | Entscheidung | Abschnitt |
|---|---|---|---|
| D1 | Tastenbelegung | WASD und Pfeiltasten sind gleichwertig, die Leertaste ist immer die Bremse. Die Oberfläche stellt die Belegung verständlich dar. | 4.1 |
| D2 | Gleichzeitige Eingaben | Eine Eingabe gilt, solange ihre Taste gedrückt ist. Mehrere Eingaben wirken zusammen, gegenläufige heben sich auf, die Bremse hat Vorrang. | 4.2 |
| D3 | Fahrphysik | Beschleunigung 5 m/s², Höchsttempo 20 m/s vorwärts und 5 m/s rückwärts, Bremsverzögerung 9 m/s². Das Fahrzeug ist träge. | 5.3 |
| D4 | Fahrbahn und Fahrzeugform | Drei Spuren, zwei äußere Fahrbahngrenzen, Fahrzeug als Rechteck. Das Verlassen ist erlaubt; bei 2 Metern außerhalb wird angehalten. | 5.1, 5.2, 5.6, 5.7 |
| D5 | Zustand `offRoad` | Das Verlassen der Fahrbahn ist ein fortlaufender Simulationszustand, kein einmaliges Ereignis. | 5.6 |
| D6 | Darstellung des Verlassens | Rote Markierung, Anzeige „Außerhalb der Fahrbahn“, bei Abbruch „Simulation beendet – Fahrbahnbegrenzung überschritten“. Die Simulation berechnet den Zustand, die Oberfläche zeigt ihn an. | 5.8, 7.2 |
| D7 | Verhalten außerhalb | Bis zur Abbruchgrenze bleibt das Fahrzeug voll steuerbar, ohne automatische Rückführung oder Korrektur. Nach dem Abbruch ist kein Fortsetzen möglich. | 5.7, 6.2 |
| D8 | Ablaufsteuerung | Start, Pause, Fortsetzen und Neustart. Der Neustart setzt nur Fahrzeug und Simulationszustand zurück. | 6.1 bis 6.3 |
| D9 | Straßenverlauf | Die Straße ist gerade und in beide Richtungen endlos befahrbar. Kurven gehören nicht zu Stufe 1. | 5.1, 3.2 |
| D10 | Endlosigkeitstest | Zwei getrennte, ununterbrochene Tests von je mindestens fünf Minuten vorwärts und rückwärts. | 5.1 |
| D11 | Plattform | Aktuelle stabile Versionen von Chrome, Firefox und Edge, ab 1280 × 720 Pixel, Tastatur und Maus, deutsche Oberfläche. Bildrate und Fenstergröße beeinflussen die Simulation nicht. | 7.1, 7.2 |
| D12 | Anzeigen | Geschwindigkeit in km/h, vorwärts positiv, rückwärts negativ, im Stillstand 0. Anzeige der Ausrichtung und der Fahrtrichtung. | 5.9 |
| D13 | Lenkung | Kein Lenken im Stillstand. Rückwärts ist die Lenkwirkung entgegengesetzt. Die Lenkstärke hängt vom Tempo relativ zum konfigurierten Höchsttempo ab. | 5.5 |
| D14 | Fokusverlust | Eingaben werden zurückgesetzt, die laufende Simulation pausiert und geht erst nach bewusstem Fortsetzen weiter. | 6.4 |
| D15 | Ausrollen | Ohne Gas wird das Fahrzeug durch einen antriebsunabhängigen Widerstand bis zum Stillstand langsamer. Kein Motormodell. | 5.3, 3.2 |
| D16 | Richtungswechsel | Erst mit 9 m/s² bis zum Stillstand bremsen, dann mit 5 m/s² in die neue Richtung beschleunigen. | 5.4 |
| D17 | Neustart | Rückkehr auf Startposition und Startspur, Zustand „Bereit“, kein automatischer Start. | 6.2, 6.3 |
| D18 | Rote Markierung | Gilt bei teilweisem und bei vollständigem Verlassen der Fahrbahn. | 5.8 |
| D19 | Fokusverlust je Zustand | „Bereit“ und „Abgebrochen“ bleiben erhalten, nur „Läuft“ wird pausiert. | 6.2, 6.4 |
| D20 | Lenkstärke nach Tempo | Schwach bei niedrigem Tempo, Maximum bei 40 % des jeweiligen Höchsttempos, danach abnehmend. Gilt vorwärts und rückwärts. | 5.5 |
| D21 | Vorwärts und Rückwärts zugleich | Beide heben sich auf. Das Fahrzeug rollt aus, es gibt keinen Richtungswechsel. | 4.2, 5.4 |
| D22 | Begrenzungen | Es gibt nur die beiden seitlichen Außengrenzen. | 5.1, 3.2 |
| D23 | Ausgangszustand | Mittlere Spur, mittig, parallel zur Straße, Front vorwärts, 0 km/h, Zustand „Bereit“. | 6.3 |
| D24 | Ausrollverzögerung | Konstant 1 m/s². | 5.3 |
| D25 | Lenkung beim Höchsttempo | Gemessen wird die Drehrate, höchstens 45°/s. Beim Höchsttempo beträgt der Lenkfaktor 30 %, also 13,5°/s. | 5.5 |
| D26 | Lenkfunktion | Mit `r = Tempo / jeweiliges Höchsttempo`: bis 0,4 gilt `f = x · (2 − x)` mit `x = r / 0,4`; darüber `f = 1 − 0,7 · y² · (3 − 2y)` mit `y = (r − 0,4) / 0,6`. Drehrate = 45°/s · f. | 5.5 |

## 2. 2-Meter-Abbruchgrenze (D27 bis D30)

Der Product Manager hat diese Entscheidungen nur dokumentiert; die Entscheidungstexte stammen wörtlich aus dem Arbeitsauftrag des Projektinhabers vom 01.01.2027.

Für alle vier Einträge gilt:

- **Status:** beschlossen
- **Entscheidungsdatum:** 01.01.2027
- **Entschieden durch:** Projektinhaber
- **Analyse:** O1-001, `reports/simulation-berichte.md`
- **Produktspezifikation:** `specs/product-stufe-1.1.md`, Version 1.1, Abschnitt 10 und der jeweils genannte Abschnitt

### D27 – Geometrische Messregel

**Abschnitt:** 5.7 (Messregel)

Die Entfernung zur Fahrbahn wird anhand der vier Fahrzeugecken gemessen.

Für jede Fahrzeugecke, die außerhalb einer der beiden äußeren Fahrbahngrenzen liegt, wird der senkrechte Abstand zur entsprechenden, geradlinig und unendlich verlängert gedachten Fahrbahngrenze bestimmt.

Maßgeblich ist der größte dieser Abstände über alle vier Fahrzeugecken und beide Fahrbahnseiten.

### D28 – Erkennung innerhalb eines Zeitschritts

**Abschnitt:** 5.7 (Abbruchbedingung)

Die Simulation muss den ersten Zeitpunkt erkennen, an dem die Abbruchbedingung innerhalb eines Zeitschritts erreicht wird.

Die Simulation wird an diesem Zeitpunkt angehalten. Das Fahrzeug verbleibt an seiner tatsächlichen Position und Orientierung auf der berechneten Bewegungstrajektorie.

Eine nachträgliche Positionskorrektur ist nicht zulässig.

### D29 – Geometrischer Fahrzeugmittelpunkt

**Abschnitt:** 5.5 (Referenzpunkt)

Der geometrische Mittelpunkt des Fahrzeugrechtecks ist der translatorische Referenzpunkt des Fahrzeugs.

Die Position und die Rotation des Fahrzeugs beziehen sich auf diesen Mittelpunkt.

### D30 – Abbruch bei exakt 2,00 Metern

**Abschnitt:** 5.7 (Abbruchbedingung)

Die Simulation wird abgebrochen, sobald der maximale geometrische Abstand den Wert von 2,00 Metern erreicht oder überschreitet.

Die Abbruchbedingung lautet:

`d_max(t) >= 2.00 m`

Der Abbruch erfolgt somit bereits bei exakt 2,00 Metern.

## 3. Technischer Rahmen für Ausbaustufe 1

- **Frage:** TF-01
- **Status:** beschlossen
- **Entscheidungsdatum:** 02.01.2027
- **Entschieden durch:** Projektinhaber

Der Abschnitt „Technischer Rahmen“ der README ist für Ausbaustufe 1 verbindlich. Festlegungen, die nur spätere Stufen betreffen (Verkehr, neuronales Netz, Lernverfahren, Training, Speicherung), sind davon nicht erfasst.

## 4. Technische Spezifikationen (D31 bis D44)

Der Projektinhaber hat diese Entscheidungen am 02.01.2027 getroffen. Jede Frage (TF) gehört zu genau einer Entscheidung.

Die letzte Spalte nennt die technische Spezifikation und den Abschnitt ohne Dateinamen. Es gilt jeweils die freigegebene Fassung, vor der Freigabe der neueste Entwurf. „Übergreifende Grundlagen“ bezeichnet die technische Spezifikation `product`, nicht die Produktspezifikation `product-stufe-1.1.md`.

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

TF-12 bestätigt die Mindestauflösung aus D11 und braucht keinen eigenen Eintrag.

Die Kennungen TF-13 bis TF-16 gelten in dieser Zuordnung. Ältere Entwürfe und Berichte nennen D41 noch TF-05, D42 TF-13, D43 TF-14 und D44 TF-15.

## 5. Abschluss der numerischen Untersuchung der 2-Meter-Abbruchregel

### D45 – Räumliche Genauigkeit und zeitliche Einschränkung des Abbruchverfahrens

- **Status:** beschlossen
- **Entscheidungsdatum:** 02.01.2027
- **Entschieden durch:** Projektinhaber
- **Grundlage:** Prüfbericht „die letzten 24 Halbierungen“, Fassung 2, vom 02.01.2027

Für Ausbaustufe 1 wird die im Prüfbericht Fassung 2 hergeleitete räumliche Genauigkeit des bestehenden numerischen Abbruchverfahrens als ausreichend akzeptiert. Die dort angegebene räumliche Schranke von höchstens etwa 5,01 · 10⁻¹³ m für einen übersehenen Übertritt gilt im Rahmen der dokumentierten Voraussetzungen und Fehlerannahmen.

Es wird ausdrücklich als bekannte technische Einschränkung akzeptiert, dass für den Fall eines Übertritts in einem früheren, vom Verfahren nur als frei eingestuften kleinsten Suchbereich keine allgemeine zeitliche Verzögerungsgrenze gegenüber dem ersten exakten Erreichen von 2,00 m besteht. Der Abbruch kann in einem späteren Schritt erfolgen oder ausbleiben.

Diese Einschränkung hält die Umsetzung von Ausbaustufe 1 nicht auf. Sie ist zu dokumentieren und als Forschungsfrage für eine spätere Ausbaustufe beziehungsweise projektübergreifende Forschung festzuhalten. Eine weitere mathematische Untersuchung oder die Implementierung alternativer Suchverfahren ist keine Voraussetzung für die Fertigstellung von Ausbaustufe 1.

**Abgrenzung:** D28 (erster Zeitpunkt innerhalb eines Zeitschritts) und D30 (Abbruch bei d_max(t) >= 2.00 m) bleiben unverändert. D45 ändert weder die Produktregeln noch die Abbruchschwelle; die Entscheidung akzeptiert ausschließlich die beschriebene technische Einschränkung des für Stufe 1 zugelassenen numerischen Verfahrens.
