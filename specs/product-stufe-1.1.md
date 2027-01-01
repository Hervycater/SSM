# Produktspezifikation – Ausbaustufe 1: Fahren

**Status: Version 1.1 – FREIGEGEBEN**

**Dokument:** `specs/product-stufe-1.1md`  
**Geltungsbereich:** DriveSim, Ausbaustufe 1 „Fahren“ (auch „Produktstufe 1“)  
**Entscheidungsgrundlage:** README und die vom Projektinhaber bestätigten Entscheidungen D1 bis D30  
**Offene Produktpunkte:** keine. O1-001 (Messregel der 2-Meter-Abbruchgrenze) ist durch D27 bis D30 entschieden (Abschnitt 10).  


## 1. Zweck und Leseschlüssel

Diese Spezifikation beschreibt vollständig, welches Verhalten Ausbaustufe 1 aus Nutzersicht haben muss und woran es geprüft wird. Sie ist eigenständig lesbar. Die früheren Entwürfe (Anhang A) werden zum Verständnis nicht benötigt.

Hinter jeder Regel steht ihre Quelle:

| Kennzeichnung | Bedeutung |
|---|---|
| **[README]** | Vorgabe der README für Ausbaustufe 1. |
| **[D1] bis [D30]** | Bestätigte Entscheidung des Projektinhabers. |
| **[FOLGERUNG]** | Ergibt sich zwingend aus den genannten Entscheidungen. Keine zusätzliche Produktregel. |
| **[TECHNISCH OFFEN]** | Das Produktverhalten ist festgelegt; die technische Festlegung gehört in eine Schnittstellenspezifikation (Abschnitt 9). |

Kennungen: `P1-…` sind Anforderungen, `QA-…` sind Prüfschritte. P1-001 bis P1-020 und QA-01 bis QA-32 behalten die Nummern aus `specs/history/product-stufe-1/product-stufe-1-entwurf2.md`. Höhere Nummern sind neu.

### Begriffe

| Begriff | Bedeutung in diesem Dokument |
|---|---|
| Fahrbahn | Fläche der drei Fahrspuren zwischen den beiden seitlichen Außengrenzen |
| Außengrenze | Eine der beiden seitlichen äußeren Fahrbahngrenzen; innere Spurmarkierungen gehören nicht dazu |
| Gas | Aktive Vorwärts- oder Rückwärtseingabe |
| Bewegungsrichtung | Tatsächliche Fahrtrichtung des Fahrzeugs, unabhängig von der gedrückten Taste |
| Gegenrichtung | Fahreingabe entgegen der aktuellen Bewegungsrichtung |
| Jeweiliges Höchsttempo | 20 m/s bei Vorwärtsfahrt, 5 m/s bei Rückwärtsfahrt |
| Drehrate | Drehgeschwindigkeit der Fahrzeugausrichtung (Yaw-Rate) in Grad pro Sekunde |
| Lenkfaktor | Anteil der maximalen Drehrate, 0 bis 1 |
| `offRoad` | Simulationszustand: mindestens ein Teil des Fahrzeugs liegt außerhalb der Fahrbahn; die exakte Berührung einer Außengrenze ist technisch offen (5.6) |
| Abbruchgrenze | Grenze von 2,00 Metern außerhalb der Fahrbahn, bei der die Simulation endet |
| Abbruchentfernung | Größter senkrechter Abstand einer außerhalb liegenden Fahrzeugecke zur jeweiligen Außengrenze, `d_max`; Definition in 5.7 |
| Referenzpunkt | Geometrischer Mittelpunkt des Fahrzeugrechtecks; Bezugspunkt für Position und Drehung |

## 2. Produktziel und Nutzererlebnis

### 2.1 Produktziel

Nach Abschluss von Ausbaustufe 1 kann der Projektinhaber DriveSim im Browser öffnen und ein einzelnes Fahrzeug auf einer geraden, dreispurigen und endlosen Straße mit der Tastatur steuern. Das Fahrzeug fährt vorwärts und rückwärts, bremst und lenkt. Die Simulation erkennt das Verlassen der Straße. **[README, D9]**

### 2.2 Erwartetes Erlebnis

Der Nutzer kann im Browser:

1. die Anwendung in einem unterstützten Browser öffnen und eine gerade, dreispurige Straße mit genau einem steuerbaren Fahrzeug sehen;
2. die Simulation ausdrücklich starten, pausieren, fortsetzen und neu starten;
3. das Fahrzeug mit WASD oder den Pfeiltasten steuern und mit der Leertaste bremsen;
4. Beschleunigung, Ausrollen, Bremsen, Richtungswechsel und Lenkung an der Fahrzeugbewegung beurteilen;
5. Geschwindigkeit, Ausrichtung und Vorwärts- oder Rückwärtsfahrt ablesen;
6. das Fahrzeug absichtlich teilweise oder vollständig über eine Außengrenze bewegen und die Rückmeldung sehen;
7. außerhalb der Fahrbahn weiterfahren, solange die Abbruchgrenze nicht erreicht ist;
8. erkennen, dass die Simulation an der Abbruchgrenze endet und erst nach „Neustart“ und einem erneuten „Start“ wieder läuft.

### 2.3 Erfolg aus Produktsicht

Stufe 1 erfüllt ihr Ziel, wenn alle Anforderungen aus Abschnitt 3 umgesetzt und die Abnahmekriterien aus Abschnitt 8 prüfbar erfüllt sind. Eine statische Darstellung reicht nicht aus: Steuerung, Fahrphysik, Anzeigen und Erkennung des Straßenverlassens müssen tatsächlich funktionieren.

Die README nennt kein zahlenbasiertes Erfolgskriterium für Stufe 1. Das dort vorgeschlagene Kriterium von 8 aus 10 Testfahrten über 60 Sekunden betrifft das spätere Training und ist kein Abnahmekriterium dieser Stufe.

## 3. Umfang

### 3.1 Anforderungen

| ID | Quelle | Anforderung | Details |
|---|---|---|---|
| P1-001 | README, D4, D9 | Die Straße hat genau drei Fahrspuren. | 5.1 |
| P1-002 | README, D9, D22 | Die Straße ist gerade und in beide Fahrtrichtungen endlos befahrbar. | 5.1 |
| P1-003 | README | Es gibt genau ein vom Nutzer steuerbares Fahrzeug. | 5.2 |
| P1-004 | README, D1, D2 | Das Fahrzeug fährt auf Tastatureingabe vorwärts und rückwärts. | 4.1, 4.2 |
| P1-005 | README, D3 | Das Fahrzeug beschleunigt mit 5 m/s² und erreicht höchstens 72 km/h vorwärts und 18 km/h rückwärts. Es erreicht das Höchsttempo nicht augenblicklich. | 5.3 |
| P1-006 | README, D1–D3 | Die Leertaste bremst das Fahrzeug mit 9 m/s² und hat Vorrang vor dem Gas. | 4.2, 5.3 |
| P1-007 | README, D13, D20, D25, D26, D29 | Das Fahrzeug lenkt abhängig vom Tempo relativ zum jeweiligen Höchsttempo. | 5.5 |
| P1-008 | README, D4, D5, D22 | Das Verlassen der Fahrbahn wird an beiden Außengrenzen anhand des Fahrzeugrechtecks als fortlaufender Zustand erkannt. | 5.6 |
| P1-009 | D4, D7 | Außerhalb der Fahrbahn bleibt das Fahrzeug bis zur Abbruchgrenze voll steuerbar. | 5.7 |
| P1-010 | D4, D7, D8, D17, D27, D28, D30 | Die Simulation hält am ersten Zeitpunkt an, an dem die Abbruchentfernung 2,00 m erreicht, auch innerhalb eines Simulationsschritts. Fortsetzen ist nicht möglich. Weitergefahren wird erst nach „Neustart“ und erneutem „Start“. | 5.7, 6 |
| P1-011 | D6, D18 | Teilweises und vollständiges Verlassen der Fahrbahn sowie der Abbruch werden sichtbar angezeigt. | 5.8 |
| P1-012 | D8, D17 | Die Anwendung beginnt im Zustand „Bereit“ und bietet Start, Pause, Fortsetzen und Neustart. | 6.1, 6.2 |
| P1-013 | D8, D17, D23 | Ein Neustart stellt den festgelegten Ausgangszustand her, startet die Simulation nicht und verändert nichts außer Fahrzeug- und Simulationszustand. | 6.3 |
| P1-014 | D11 | Unterstützt werden die aktuellen stabilen Versionen von Chrome, Firefox und Edge ab 1280 × 720 Pixel. | 7.1 |
| P1-015 | D11 | Die Oberfläche ist deutsch, Schaltflächen sind mit der Maus bedienbar. Touchsteuerung ist nicht erforderlich. | 7.1 |
| P1-016 | D12 | Die Geschwindigkeit wird in km/h angezeigt: vorwärts positiv, rückwärts negativ, im Stillstand 0 km/h. | 5.9 |
| P1-017 | D12 | Die Fahrzeugausrichtung wird angezeigt; Vorwärts- und Rückwärtsfahrt sind unterscheidbar. | 5.9 |
| P1-018 | D14, D19 | Bei Fokusverlust werden aktive Eingaben zurückgesetzt und eine laufende Simulation wird pausiert. Die Zustände „Bereit“ und „Abgebrochen“ bleiben erhalten. | 6.4 |
| P1-019 | D10 | Es sind getrennte, ununterbrochene Fahrtests von je mindestens fünf Minuten vorwärts und rückwärts möglich. | 5.1 |
| P1-020 | README | Die Stufe ist im Browser ausführbar und vom Projektinhaber beurteilbar. | 2.2 |
| P1-021 | D15, D24 | Ohne Gas und Bremse verliert das Fahrzeug konstant 1 m/s² bis zum Stillstand. | 5.3 |
| P1-022 | D16 | Bei ausschließlicher Gegenrichtung bremst das Fahrzeug mit 9 m/s² bis zum Stillstand und beschleunigt erst dann mit 5 m/s² in die neue Richtung. | 5.4 |
| P1-023 | D2, D21 | Gleichzeitiges Vorwärts und Rückwärts hebt sich auf und löst keinen Richtungswechsel aus. | 4.2, 5.4 |
| P1-024 | D1 | Die Oberfläche stellt die verfügbaren Tasten verständlich dar. | 4.1 |
| P1-025 | D6, D12 | Die Simulation berechnet alle Zustände und Werte; die Oberfläche zeigt sie nur an. | 7.2 |
| P1-026 | D11 | Bildrate und Fenstergröße beeinflussen die Simulationsberechnung nicht. | 7.1, 7.2 |

### 3.2 Nicht-Ziele

Nicht zu Ausbaustufe 1 gehören:

| Funktion | Abgrenzung |
|---|---|
| Verkehr und weitere Fahrzeuge | Es wird kein weiteres Fahrzeug erzeugt oder bewegt. |
| Unfallerkennung | Ohne andere Fahrzeuge gibt es keine Kollisionen zwischen Fahrzeugen. |
| Sensorik | Keine Abstandsmessung, keine Sensorstrahlen. |
| Neuronales Netz | Keine automatische Steuerung. |
| Automatisches Fahren und Training | Das Fahrzeug fährt nur durch Nutzereingaben. |
| Generationen, Fitness, Lernkurven | Keine Bewertung und keine Lernanzeige. |
| Speichern und Laden von Netzen | Keine Netzdateien, kein Import oder Export. |
| Kurven | Die Straße ist ausschließlich gerade. Eine spätere Erweiterung bleibt möglich. **[D9]** |
| Weitere Grenztypen | Es gibt nur die beiden seitlichen Außengrenzen. Weitere sind späteren Stufen vorbehalten. **[D22]** |
| Motorsimulation | Kein Benzin-, Diesel- oder Elektromodell, kein Motorverhalten. **[D15]** |
| Touchsteuerung | Nicht erforderlich. **[D11]** |

Gegner, Hindernisse, Missionen, Punkte, Level, Dekoration, Benutzerkonten, Cloud-Synchronisierung, Online-Mehrspielerbetrieb und Hosting sind keine Anforderungen dieser Stufe.

## 4. Steuerung und Eingaben

### 4.1 Tastenbelegung [D1]

| Aktion | WASD | Pfeiltasten |
|---|---|---|
| Vorwärts | W | ↑ |
| Rückwärts | S | ↓ |
| Links lenken | A | ← |
| Rechts lenken | D | → |
| Bremsen | Leertaste | Leertaste |

- Beide Belegungen sind gleichwertig und ohne Änderung einer Einstellung nutzbar.
- Die Leertaste ist unabhängig von der gewählten Belegung die Bremse.
- Die Oberfläche stellt die Steuerungsmöglichkeiten verständlich dar.

### 4.2 Verarbeitung der Eingaben [D2, D21]

1. Eine Eingabe ist aktiv, solange ihre Taste gedrückt ist. Loslassen beendet nur den Befehl dieser Taste.
2. Mehrere Tasten werden gleichzeitig verarbeitet. Eingaben aus WASD und Pfeiltasten werden zusammengeführt.
3. Links und Rechts gleichzeitig heben sich auf: kein Lenkbefehl.
4. Vorwärts und Rückwärts gleichzeitig heben sich auf: kein Fahrbefehl, keine Beschleunigung und keine Richtungswechselbremsung. Ein bewegtes Fahrzeug rollt aus.
5. Die Bremse hat Vorrang: Solange sie gedrückt ist, wirkt kein Antrieb. Gasbefehle können die Bremswirkung nicht aufheben.
6. Fahren und Lenken wirken zusammen; Bremsen und Lenken ebenso.
7. Die Steuerung darf keine physikalisch unmöglichen Zustände erzeugen.

Das Fahrverhalten bei laufender Simulation ergibt sich damit vollständig aus dieser Tabelle **[FOLGERUNG aus D2, D3, D15, D16, D21, D24]**:

| Bremse | Fahreingabe | Verhalten |
|---|---|---|
| gedrückt | keine, eine oder beide | Bremsung mit 9 m/s² bis zum Stillstand, kein Antrieb |
| – | keine | Ausrollen mit 1 m/s² bis zum Stillstand |
| – | Vorwärts und Rückwärts | Ausrollen mit 1 m/s² bis zum Stillstand |
| – | eine Richtung, aus dem Stillstand oder in Bewegungsrichtung | Beschleunigung mit 5 m/s² bis zum jeweiligen Höchsttempo |
| – | nur Gegenrichtung | Richtungswechsel nach 5.4 |

## 5. Produktverhalten

### 5.1 Straße [README, D4, D9, D10, D22]

- Die Straße hat genau drei Fahrspuren und verläuft ausschließlich gerade.
- Sie hat genau zwei Begrenzungen: die linke und die rechte Außengrenze.
- Innere Spurmarkierungen sind keine Außengrenzen. Spurwechsel sind erlaubt.
- In Längsrichtung ist die Straße unendlich. Es gibt keine Anfangs- oder Endgrenze. Vorwärts und rückwärts darf kein Straßenende sichtbar oder erreichbar sein.
- Der Nachweis erfolgt durch zwei getrennte Tests: mindestens fünf Minuten Vorwärtsfahrt und mindestens fünf Minuten Rückwärtsfahrt, jeweils ununterbrochen, ohne Pause und ohne Neustart. Die Zeit zählt erst, wenn die Simulation läuft. Die Tests sind ein vereinbarter praktischer Nachweis, kein mathematischer Beweis.

**[TECHNISCH OFFEN]** Breite der Spuren und der Fahrbahn, visuelle Markierung der Grenzen.

### 5.2 Fahrzeuggeometrie [D4]

Das Fahrzeug wird als Rechteck mit Länge und Breite behandelt. Dieses Rechteck ist maßgeblich für das Verlassen der Fahrbahn und die Abbruchgrenze.

**[FOLGERUNG aus D23]** Das Fahrzeug muss vollständig in eine Fahrspur passen.

**[TECHNISCH OFFEN]** Länge und Breite des Fahrzeugs.

### 5.3 Fahrphysik [D3, D15, D24]

| Eigenschaft | Wert |
|---|---:|
| Beschleunigung | 5 m/s² |
| Höchstgeschwindigkeit vorwärts | 20 m/s (72 km/h) |
| Höchstgeschwindigkeit rückwärts | 5 m/s (18 km/h) |
| Bremsverzögerung | 9 m/s² |
| Ausrollverzögerung | 1 m/s² |

- Das Fahrzeug ist träge: Geschwindigkeit und Bewegungsrichtung ändern sich nicht augenblicklich.
- Beim Loslassen des Gases bleibt die Bewegung zunächst bestehen und nimmt mit konstant 1 m/s² bis zum vollständigen Stillstand ab.
- Die Ausrollverzögerung gilt nur, wenn kein Fahrbefehl und keine Bremse wirkt. Sie ist unabhängig von einem Antriebssystem und verändert die Werte für Beschleunigung und Bremsung nicht.
- „Bis zum Stillstand bremsen“ bedeutet Verzögerung mit 9 m/s², keinen sofortigen Halt.

Rechnerische Vergleichswerte **[FOLGERUNG]**:

| Vorgang | Zeit | Strecke |
|---|---:|---:|
| Ausrollen aus 72 km/h vorwärts | 20 s | 200 m |
| Ausrollen aus 18 km/h rückwärts | 5 s | 12,5 m |
| Bremsen aus 72 km/h vorwärts | rund 2,2 s | rund 22,2 m |
| Bremsen aus 18 km/h rückwärts | rund 0,6 s | rund 1,4 m |

**[TECHNISCH OFFEN]** Mathematische Umsetzung im Zeitschritt, exaktes Erreichen von Stillstand und Höchsttempo.

### 5.4 Richtungswechsel [D16, D21]

Wird bei Vorwärtsfahrt ausschließlich Rückwärts oder bei Rückwärtsfahrt ausschließlich Vorwärts betätigt:

1. Das Fahrzeug bremst mit 9 m/s² bis zum Stillstand.
2. Erst danach beginnt die Beschleunigung in die gewünschte Richtung.
3. Die Beschleunigung beträgt 5 m/s².

Ein unmittelbarer Wechsel der Fahrtrichtung ohne Abbremsen ist unzulässig. Sind beide Richtungen gleichzeitig gedrückt, liegt kein Richtungswechsel vor; es gilt 4.2, Punkt 4. Der Richtungswechsel beginnt erst, wenn nur noch die Gegenrichtung gedrückt ist.

**[FOLGERUNG]**

- Bleibt die Gegenrichtung gedrückt, folgt die Beschleunigung ohne erneuten Tastendruck. Wird sie vor dem Stillstand losgelassen, rollt das Fahrzeug aus. **[D2, D15]**
- Bis zum Stillstand richten sich Geschwindigkeitsvorzeichen, Lenkrichtung und jeweiliges Höchsttempo nach der tatsächlichen Bewegung. **[D12, D13, D20]**

### 5.5 Lenkung [D13, D20, D25, D26]

**Grundregeln**

1. Im Stillstand ändern Lenkeingaben die Ausrichtung nicht.
2. Bei Vorwärtsfahrt lenkt das Fahrzeug in Eingaberichtung.
3. Bei Rückwärtsfahrt ist die Lenkwirkung entgegengesetzt: Eine Linkseingabe führt zur Kurvenbewegung nach rechts und umgekehrt.
4. Die Lenkstärke wird als Drehrate gemessen, nicht als Kurvenkrümmung.
5. Bei sehr niedrigem Tempo ist die Lenkung schwach. Sie nimmt bis 40 % des jeweiligen Höchsttempos zu, erreicht dort ihr Maximum und nimmt darüber wieder ab.
6. Die maximale Drehrate beträgt 45°/s. Beim jeweiligen Höchsttempo beträgt der Lenkfaktor 30 %, also 13,5°/s.
7. Das gilt für Vorwärts- und Rückwärtsfahrt, jeweils relativ zum jeweiligen Höchsttempo.
8. Maßgeblich ist das konfigurierte Höchsttempo, kein fest eingebauter Wert. Würde das Vorwärts-Höchsttempo später auf 180 km/h erhöht, läge das Lenkmaximum bei 72 km/h.
9. Die Lenkreaktion ist kontinuierlich und nachvollziehbar. Sprunghafte oder unkontrollierbare Richtungswechsel sind unzulässig.
10. Das Lenkmodell muss später um weitere physikalische Faktoren erweiterbar sein.

**Verbindliche Lenkfunktion [D26]**

```text
r = |v| / v_max        (v_max = jeweiliges Höchsttempo)

für 0 ≤ r ≤ 0,4:       x = r / 0,4
                       f(r) = x · (2 − x)

für 0,4 < r ≤ 1:       y = (r − 0,4) / 0,6
                       f(r) = 1 − 0,7 · y² · (3 − 2y)

Drehrate:              ω(v) = 45°/s · f(r)
```

`ω(v)` ist der Betrag der Drehrate bei genau einer aktiven Lenkrichtung. Ohne wirksamen Lenkbefehl ist die Drehrate null **[FOLGERUNG aus D2]**. Die Funktion hat weder Sprung noch Knick. Sie fällt oberhalb von 40 % durchgehend, aber nicht linear; maßgeblich ist die Formel.

Sollwerte, aus der Funktion berechnet und gerundet **[FOLGERUNG]**:

| Anteil am Höchsttempo | Vorwärts | Rückwärts | Lenkfaktor | Drehrate |
|---:|---:|---:|---:|---:|
| 0 % | 0 km/h | 0 km/h | 0,00 | 0°/s |
| 5 % | 3,6 km/h | 0,9 km/h | 0,23 | 10,5°/s |
| 20 % | 14,4 km/h | 3,6 km/h | 0,75 | 33,8°/s |
| 40 % | 28,8 km/h | 7,2 km/h | 1,00 | 45°/s |
| 60 % | 43,2 km/h | 10,8 km/h | 0,82 | 36,8°/s |
| 80 % | 57,6 km/h | 14,4 km/h | 0,48 | 21,7°/s |
| 100 % | 72 km/h | 18 km/h | 0,30 | 13,5°/s |

**Referenzpunkt [D29]:** Position und Drehung des Fahrzeugs beziehen sich auf den geometrischen Fahrzeugmittelpunkt. Lenken dreht das Fahrzeug um diesen Punkt, während er sich in Fahrtrichtung weiterbewegt.

**[TECHNISCH OFFEN]** Interne Winkeleinheit.

### 5.6 Verlassen der Fahrbahn [D4, D5, D22]

| `offRoad` | Bedingung |
|---|---|
| `false` | Das gesamte Fahrzeugrechteck liegt zwischen den beiden Außengrenzen und berührt keine von ihnen. |
| `true` | Mindestens ein Teil des Fahrzeugrechtecks ragt über eine Außengrenze hinaus. |
| nicht festgelegt | Das Fahrzeugrechteck berührt eine Außengrenze exakt, ohne über eine Außengrenze hinauszuragen. |

- Das Verlassen ist ein fortlaufender Simulationszustand, kein einmaliges Ereignis. Er wird bei jedem relevanten Simulationsschritt aktualisiert.
- `offRoad` bleibt `true`, solange ein Teil des Rechtecks über eine Außengrenze hinausragt. Spätestens wenn das gesamte Rechteck wieder zwischen den Außengrenzen liegt und keine berührt, ist `offRoad` `false`.
- Die Regel gilt an beiden Außengrenzen und unabhängig von der Bewegungsrichtung.
- Innere Spurmarkierungen lösen den Zustand nicht aus.

**[TECHNISCH OFFEN]** Ob `offRoad` bei exakter Berührung einer Außengrenze `true` oder `false` ist. Dieses Dokument legt das an keiner Stelle fest, auch nicht durch Wörter wie „innerhalb“, „außerhalb“ oder „vollständig auf der Fahrbahn“. D30 entscheidet nur über die Abbruchgrenze von 2,00 m. Auch `d_max = 0` (5.7) sagt nichts über den Wert von `offRoad` bei Berührung aus.

### 5.7 Fahren außerhalb der Fahrbahn und Abbruchgrenze [D4, D5, D7]

- Das Fahrzeug darf die Fahrbahn verlassen. Bis zur Abbruchgrenze läuft die Simulation normal weiter; Beschleunigen, Bremsen und Lenken bleiben möglich.
- Es gibt keine automatische Rückführung und keine automatische Korrektur von Position oder Bewegungsrichtung.
- Maßgeblich für die Abbruchgrenze ist die größte Entfernung zwischen der äußeren Fahrbahngrenze und dem äußersten Punkt des Fahrzeugrechtecks. Sie wird nach der folgenden Messregel bestimmt.

**Messregel [D27]**

1. Für jede der vier Fahrzeugecken, die außerhalb einer Außengrenze liegt, wird der senkrechte Abstand zu dieser Außengrenze gemessen. Die Außengrenze gilt dabei als in Längsrichtung unendlich fortgesetzte Gerade.
2. Die Abbruchentfernung `d_max` ist der größte dieser Abstände über alle vier Ecken und beide Außengrenzen. Abstände zu beiden Seiten werden weder addiert noch verrechnet.
3. Liegt keine Ecke außerhalb, ist `d_max = 0`.

Die vier Ecken genügen: Bei einer geraden Außengrenze liegt der äußerste Punkt eines Rechtecks immer auf mindestens einer Ecke. Die Messung entspricht dem größten seitlichen Überstand des Fahrzeugs. **[FOLGERUNG]**

**Abbruchbedingung [D28, D30]**

```text
d_max(t) ≥ 2,00 m
```

1. Die Simulation bricht am ersten Zeitpunkt ab, an dem die Bedingung erfüllt ist. Exakt 2,00 m genügen.
2. Dieser Zeitpunkt wird auch innerhalb eines Simulationsschritts erkannt. Eine Prüfung nur am Ende des Schritts genügt nicht.
3. Die Bewegung wird nur bis zu diesem Zeitpunkt berechnet. Das Fahrzeug bleibt in der dort tatsächlich erreichten Lage stehen; der Rest des Schritts wird nicht ausgeführt.
4. Die Fahrzeugposition wird nicht nachträglich korrigiert. Insbesondere wird keine weiter außen liegende Lage berechnet und danach auf die Abbruchgrenze zurückgesetzt.
5. Die Simulation wechselt in den Zustand „Abgebrochen“ (Abschnitt 6).

**[TECHNISCH OFFEN]** Bewegungsbahn innerhalb eines Simulationsschritts, Verfahren zur Bestimmung des ersten Zeitpunkts und numerische Toleranz. Das Verfahren muss bei gleichen Eingaben dasselbe Ergebnis liefern.

### 5.8 Sichtbare Rückmeldung [D6, D18, D22]

| Situation | `offRoad` | Fahrzeugdarstellung | Anzeige |
|---|---|---|---|
| Vollständig auf der Fahrbahn | `false` | normal | keine Meldung zum Straßenverlassen |
| Teilweise außerhalb | `true` | deutlich rot markiert | „Außerhalb der Fahrbahn“ |
| Vollständig außerhalb | `true` | deutlich rot markiert | „Außerhalb der Fahrbahn“ |
| Abbruchgrenze erreicht | `true` | deutlich rot markiert | zusätzlich „Simulation beendet – Fahrbahnbegrenzung überschritten“ |

- Die rote Markierung ist genau dann sichtbar, wenn `offRoad` `true` ist. Das gilt an beiden Außengrenzen. Für die exakte Berührung folgt sie der technischen Festlegung zu 5.6.
- **[FOLGERUNG]** Nach einem Abbruch bleibt die Markierung bis zum Neustart bestehen, weil das Fahrzeug weiterhin außerhalb steht.

### 5.9 Geschwindigkeits- und Richtungsanzeige [D12]

- **Geschwindigkeit:** in km/h; vorwärts mit positivem, rückwärts mit negativem Vorzeichen, im Stillstand 0 km/h.
- **Richtung:** zeigt die aktuelle Ausrichtung des Fahrzeugs und unterscheidet Vorwärts- von Rückwärtsfahrt.
- Beide Anzeigen werden fortlaufend aus dem Simulationszustand aktualisiert.

**[TECHNISCH OFFEN]** Rundung, Gestaltung und Darstellung der Richtungsanzeige im Stillstand.

## 6. Simulationszustände und Ablauf

### 6.1 Zustände [D8, D17, D19]

| Zustand | Bedeutung | Bewegt sich das Fahrzeug? |
|---|---|---|
| **Bereit** (Ready) | Anfang nach dem Öffnen und nach jedem Neustart. Wartet auf „Start“. | nein |
| **Läuft** (Running) | Die Simulation rechnet und verarbeitet Eingaben. | ja |
| **Pausiert** (Paused) | Reguläre Pause durch den Nutzer oder durch Fokusverlust. Fortsetzbar. | nein |
| **Abgebrochen** (Aborted) | Endzustand nach Erreichen der Abbruchgrenze. Nicht fortsetzbar. | nein |

Die deutschen Namen gelten in diesem Dokument. **[TECHNISCH OFFEN]** Interne Bezeichnungen legt `specs/simulation.md` fest; die Unterscheidung der vier Zustände darf dabei nicht entfallen.

### 6.2 Übergänge [D7, D8, D14, D17, D19]

| Ausgangszustand | Start | Pause | Fortsetzen | Neustart | Fokusverlust | Abbruchgrenze erreicht |
|---|---|---|---|---|---|---|
| Bereit | → Läuft | – | – | → Bereit | bleibt Bereit | – |
| Läuft | – | → Pausiert | – | → Bereit | → Pausiert | → Abgebrochen |
| Pausiert | – | – | → Läuft | → Bereit | bleibt Pausiert | – |
| Abgebrochen | – | – | nicht möglich | → Bereit | bleibt Abgebrochen | – |

„–“ bedeutet: kein Zustandswechsel. Nur „Start“ und „Fortsetzen“ bringen die Simulation zum Laufen, und beide erfordern eine bewusste Handlung des Nutzers.

**[FOLGERUNG]** D8 beschränkt den Neustart auf keinen Zustand; er führt daher aus jedem Zustand nach „Bereit“.

### 6.3 Neustart und Ausgangszustand [D8, D17, D23]

Ein Neustart setzt Fahrzeug und Simulation vollständig auf diesen Ausgangszustand zurück:

| Eigenschaft | Festlegung |
|---|---|
| Fahrspur | Mittlere der drei Fahrspuren |
| Längsposition | Festgelegte Startposition |
| Seitliche Position | Mittig und vollständig innerhalb der Fahrspur |
| Ausrichtung | Parallel zur Fahrbahn, vorwärts |
| Geschwindigkeit | 0 km/h |
| Simulationszustand | Bereit |

- Die Simulation läuft nach einem Neustart **nicht** automatisch weiter. Der Nutzer muss erneut „Start“ drücken.
- **[FOLGERUNG]** Derselbe Ausgangszustand gilt beim ersten Öffnen. Nach dem Neustart sind `offRoad`, rote Markierung und Abbruchmeldung zurückgesetzt.
- Der Neustart ist eine Aktion innerhalb der laufenden Anwendung. Er darf nicht: Projekteinstellungen oder technische Konfigurationen verändern oder zurücksetzen, Spezifikationen oder Projektdateien verändern, gespeicherte Daten löschen oder überschreiben, die Anwendung neu laden, zurücksetzen oder neu konfigurieren.

**[TECHNISCH OFFEN]** Koordinatenwert der Startposition in Längsrichtung.

### 6.4 Fokusverlust [D14, D19]

Ein Fokusverlust liegt vor, wenn das Browserfenster den Fokus verliert, der Tab gewechselt oder das Fenster minimiert wird.

| Zustand | Verhalten bei Fokusverlust | Weiter nach der Rückkehr |
|---|---|---|
| Bereit | bleibt Bereit, kein automatischer Start | „Start“ |
| Läuft | wird automatisch Pausiert | „Fortsetzen“ |
| Pausiert | bleibt Pausiert | „Fortsetzen“ |
| Abgebrochen | bleibt Abgebrochen, wird nicht zu einer fortsetzbaren Pause | „Neustart“, danach „Start“ |

- In jedem Zustand werden aktive Tastatureingaben zurückgesetzt. Zuvor gedrückte Tasten geben dem Fahrzeug keine weiteren Antriebs- oder Lenkbefehle.
- Die Simulation läuft während des Fokusverlusts nicht weiter und setzt bei der Rückkehr nicht von selbst fort.
- **[FOLGERUNG]** Treffen Fokusverlust und Abbruch zusammen, ist das Ergebnis „Abgebrochen“.

## 7. Plattform, Qualität und Systemgrenzen

### 7.1 Browser und Bedienbarkeit [D11]

| Bereich | Festlegung |
|---|---|
| Browser | Aktuelle stabile Version von Google Chrome, Mozilla Firefox und Microsoft Edge |
| Mindestauflösung | 1280 × 720 Pixel |
| Fenstergröße | Darstellung passt sich innerhalb des unterstützten Bereichs an |
| Eingabe | Tastatur (WASD und Pfeiltasten), Maus für Schaltflächen |
| Sprache | Deutsch |

- Die Fahransicht bleibt im unterstützten Bereich vollständig bedienbar.
- Eine Änderung der Fenstergröße darf die Simulation nicht destabilisieren.

### 7.2 Systemgrenzen

- Die Simulation berechnet Fahrphysik, Geschwindigkeit, Bewegungsrichtung, `offRoad` und Abbruch. Die Oberfläche zeigt diese Werte an und berechnet sie nicht selbst, auch nicht aus der gezeichneten Darstellung. **[D6, D12]**
- Die Simulationsberechnung ist unabhängig von der Bildrate. **[D11]**
- Der technische Rahmen der README (unter anderem Canvas 2D, fester Zeitschritt, Verbindung über `app/simulation/index.mjs`) hat dort den Status Vorschlag. Dieses Dokument erklärt ihn nicht für verbindlich.

## 8. Abnahmekriterien

### 8.1 Regeln für die Prüfung

- QA leitet Abnahmetests erst aus freigegebenen Spezifikationen ab. Die folgenden Schritte sind Teil dieser Spezifikation und keine Testergebnisse.
- Je Test dokumentiert QA Spezifikationsversion, Browser und Version, Fenstergröße, Schritte sowie erwartetes und tatsächliches Ergebnis.
- Zahlenwerte sind Sollwerte. Numerische Toleranzen und Messverfahren sind **[TECHNISCH OFFEN]**. Fehlt eine nötige Toleranz, erfindet QA keine, sondern meldet die Prüfung als nicht vollständig ausführbar.

### 8.2 Prüfschritte

**Straße und Umfang**

| ID | Bezug | Prüfschritt | Erwartetes Ergebnis |
|---|---|---|---|
| QA-01 | P1-001 bis P1-003 | Anwendung öffnen, Fahransicht ohne Eingabe ansehen. | Gerade Straße mit genau drei Spuren und genau einem Fahrzeug. |
| QA-15 | P1-002, P1-019 | Mindestens fünf Minuten ununterbrochen vorwärts fahren. | Kein sichtbares oder erreichbares Straßenende; keine Pause, kein Neustart. |
| QA-16 | P1-002, P1-019 | Getrennt davon mindestens fünf Minuten ununterbrochen rückwärts fahren. | Wie QA-15. |
| QA-32 | 3.2 | Fahransicht auf ausgeschlossene Funktionen prüfen. | Keine Funktion aus 3.2 ist enthalten. |

**Eingaben und Fahrphysik**

| ID | Bezug | Prüfschritt | Erwartetes Ergebnis |
|---|---|---|---|
| QA-02 | P1-004, P1-021 | W halten und loslassen; mit ↑ wiederholen. | Vorwärtsfahrt; nach dem Loslassen endet der Befehl und das Fahrzeug rollt aus. |
| QA-03 | P1-004, P1-021 | S halten und loslassen; mit ↓ wiederholen. | Rückwärtsfahrt; nach dem Loslassen endet der Befehl und das Fahrzeug rollt aus. |
| QA-04 | P1-004, P1-007 | Während der Fahrt A und ← sowie D und → getrennt prüfen. | Beide Belegungen lenken gleichwertig. |
| QA-05 | P1-006 | Während der Fahrt die Leertaste halten. | Tempo sinkt mit 9 m/s² bis zum Stillstand, kein sofortiger Halt. |
| QA-06 | P1-023 | Während der Fahrt W und S zugleich halten; getrennt davon A und D zugleich. | W+S: keine Beschleunigung, keine Bremsung mit 9 m/s², Ausrollen mit 1 m/s². A+D: keine Lenkwirkung. |
| QA-07 | P1-004, P1-007 | W+A, W+D, S+A, S+D halten. | Fahren und Lenken wirken zugleich; rückwärts ist die Lenkwirkung entgegengesetzt. |
| QA-08 | P1-006 | Während der Fahrt Leertaste mit W, mit S und mit W+S halten. | Kein Antrieb; Bremsung mit 9 m/s² bis zum Stillstand, danach keine Beschleunigung. |
| QA-09 | P1-005 | Vorwärts aus dem Stillstand beschleunigen. | 5 m/s²; höchstens 20 m/s (72 km/h). |
| QA-10 | P1-005 | Rückwärts aus dem Stillstand beschleunigen. | 5 m/s²; betragsmäßig höchstens 5 m/s (18 km/h). |
| QA-11 | P1-006, P1-021 | Gas loslassen und bis zum Stillstand rollen; erneut fahren, Gas loslassen und bremsen. | Ausrollen mit 1 m/s² bis zum Stillstand; beim Bremsen 9 m/s². |
| QA-33 | P1-022 | Bei Vorwärtsfahrt nur S halten; bei Rückwärtsfahrt nur W halten. | 9 m/s² bis zum Stillstand, danach 5 m/s² in die neue Richtung. |
| QA-34 | P1-022, P1-023 | Bei Vorwärtsfahrt W halten, S hinzunehmen, dann W loslassen. | Erst Ausrollen mit 1 m/s², nach dem Loslassen von W Richtungswechsel wie QA-33. |
| QA-35 | P1-024 | Oberfläche ohne Vorkenntnisse ansehen. | Beide Tastenbelegungen und die Bremse sind verständlich dargestellt. |

**Lenkung**

| ID | Bezug | Prüfschritt | Erwartetes Ergebnis |
|---|---|---|---|
| QA-12 | P1-007 | Im Stillstand lenken, dann bei Vorwärtsfahrt. | Im Stillstand 0°/s; in Fahrt Drehung in Eingaberichtung. |
| QA-13 | P1-007 | Bei Rückwärtsfahrt links und rechts lenken. | Entgegengesetzte Lenkwirkung nach 5.5, Punkt 3. |
| QA-14 | P1-007 | Drehrate bei den Tempi der Tabelle in 5.5 bestimmen, vorwärts und rückwärts. | Anstieg bis 45°/s bei 40 % des jeweiligen Höchsttempos, danach durchgehende Abnahme auf 13,5°/s; Werte nach 5.5. |

**Verlassen der Fahrbahn und Abbruch**

| ID | Bezug | Prüfschritt | Erwartetes Ergebnis |
|---|---|---|---|
| QA-17 | P1-008 | Fahrzeug an jeder der beiden Außengrenzen knapp teilweise hinausbewegen, ohne die Abbruchgrenze zu erreichen; außerdem nur eine innere Markierung überfahren. | Außengrenze: `offRoad = true`. Innere Markierung: `offRoad = false`. |
| QA-18 | P1-008 | Fahrzeug nach QA-17 wieder vollständig auf die Fahrbahn bewegen. | `offRoad` bleibt `true`, solange ein Teil hinausragt, und ist `false`, wenn das gesamte Rechteck ohne Berührung zwischen den Außengrenzen liegt. |
| QA-19 | P1-009 | Außerhalb der Fahrbahn, unterhalb der Abbruchgrenze, beschleunigen, bremsen und lenken. | Voll steuerbar; keine Rückführung, keine Korrektur. |
| QA-20 | P1-010, P1-011 | Abbruchgrenze an beiden Außengrenzen mit parallelem und gedrehtem Fahrzeug anfahren (0°, 30°, 45°, 90°); dabei `d_max` bei knapp unter und bei genau 2,00 m aus den Eckpositionen nachrechnen. | Unter 2,00 m läuft die Simulation weiter. Ab genau 2,00 m ist sie abgebrochen und zeigt exakt „Simulation beendet – Fahrbahnbegrenzung überschritten“. |
| QA-21 | P1-010, P1-012, P1-013 | Nach dem Abbruch „Fortsetzen“ versuchen, dann „Neustart“, warten, dann „Start“. | Fortsetzen bleibt wirkungslos; Neustart führt in den Ausgangszustand nach 6.3; die Simulation läuft erst nach „Start“. |
| QA-31 | P1-008, P1-011 | Fahrzeug teilweise hinaus-, möglichst vollständig hinaus- und vollständig zurückbewegen. | Ab teilweisem Verlassen durchgehend rot mit „Außerhalb der Fahrbahn“; beides bleibt, solange ein Teil hinausragt, und ist beendet, wenn das Fahrzeug ohne Berührung zwischen den Außengrenzen steht. |
| QA-39 | P1-010 | Die Abbruchgrenze so anfahren, dass sie innerhalb eines Simulationsschritts erreicht wird; außerdem einen Fall prüfen, in dem `d_max` innerhalb des Schritts 2,00 m erreicht, an dessen rechnerischem Ende aber darunter läge. | In beiden Fällen Abbruch am ersten Zeitpunkt. Das Fahrzeug steht in der dort erreichten Lage mit `d_max` = 2,00 m; keine Korrektur der Position. |
| QA-40 | P1-007, P1-010 | Während der Fahrt lenken und die Lage der vier Ecken aus Position und Ausrichtung nachrechnen. | Die Drehung erfolgt um den geometrischen Fahrzeugmittelpunkt. |

Zu QA-31: Ein parallel zur Straße stehendes Fahrzeug kann vor dem Abbruch nur bei einer Breite unter 2 m vollständig außerhalb der Fahrbahn stehen. Bei genau 2 m berührt die innere Fahrzeugkante im Moment des Abbruchs gerade die Außengrenze, darüber kommt der Abbruch zuerst. **[FOLGERUNG aus D27, D30]**

QA-17, QA-18 und QA-31 prüfen die exakte Berührung nicht. Dafür ist zuerst die technische Festlegung zu 5.6 nötig.

**Ablauf und Fokusverlust**

| ID | Bezug | Prüfschritt | Erwartetes Ergebnis |
|---|---|---|---|
| QA-22 | P1-012 | Anwendung öffnen, Fahrtaste drücken und loslassen, dann „Start“. | Zustand Bereit, Fahrzeug steht; die Simulation läuft erst nach „Start“. |
| QA-23 | P1-012 | Laufende Simulation pausieren und fortsetzen. | Fortschritt hält an und wird danach wieder aufgenommen. |
| QA-24 | P1-013 | Ausgangszustand beim Öffnen festhalten, fahren und lenken, neu starten. | Zustand entspricht 6.3 und dem ersten Öffnen; Simulation startet nicht; Einstellungen und gespeicherte Daten sind unverändert. |
| QA-25 | P1-018 | Bei gehaltenen Tasten in „Läuft“ Fenster wechseln, Tab wechseln und minimieren; jeweils zurückkehren. | Eingaben zurückgesetzt, Zustand Pausiert, weiter erst nach „Fortsetzen“. |
| QA-36 | P1-018 | Fokusverlust in Bereit, Pausiert und Abgebrochen auslösen. | Der Zustand bleibt jeweils erhalten; nach einem Abbruch ist kein Fortsetzen möglich. |

**Anzeigen und Plattform**

| ID | Bezug | Prüfschritt | Erwartetes Ergebnis |
|---|---|---|---|
| QA-26 | P1-014, P1-015, P1-020 | Anwendung in aktuellem Chrome, Firefox und Edge bei 1280 × 720 öffnen. | Fahransicht und Bedienung sind überall vollständig verfügbar. |
| QA-27 | P1-014, P1-026 | Fenstergröße im unterstützten Bereich während der Fahrt ändern. | Darstellung passt sich an; die Simulation bleibt stabil. |
| QA-28 | P1-015 | Sprache prüfen, Schaltflächen mit der Maus bedienen. | Oberfläche deutsch, alle Schaltflächen per Maus bedienbar. |
| QA-29 | P1-016 | Vorwärtsfahrt, Rückwärtsfahrt und Stillstand herstellen. | Anzeige positiv, negativ beziehungsweise 0 km/h, fortlaufend aktualisiert. |
| QA-30 | P1-017 | Ausrichtung ändern, vorwärts und rückwärts fahren. | Ausrichtung wird angezeigt, Fahrtrichtungen sind unterscheidbar. |
| QA-37 | P1-025 | Angezeigte Werte mit den von der Simulation gelieferten Werten vergleichen. | Geschwindigkeit, Richtung, `offRoad` und Abbruch stimmen überein; die Oberfläche berechnet sie nicht selbst. |
| QA-38 | P1-026 | Dieselbe Eingabefolge bei unterschiedlichen Bildraten ausführen. | Die Simulationsergebnisse hängen nicht von der Bildrate ab. |

### 8.3 Abnahme

Die Abnahme trifft ausschließlich der Projektinhaber. Als unverbindlicher Vorschlag des Product Managers, nicht als Produktregel: Vorlage zur Abnahme, wenn alle Anforderungen umgesetzt, alle ausführbaren Prüfschritte bestanden, nicht ausführbare Prüfungen dokumentiert und keine abnahmerelevanten QA-Befunde offen sind und die Browser-Vorführung Steuerung, Fahrphysik und Straßenverlassen nachvollziehbar zeigt.

## 9. Technische Konkretisierung in anderen Spezifikationen

Die folgenden Punkte sind keine offenen Produktentscheidungen. Würde ihre Festlegung das hier beschriebene Verhalten ändern, ist der Projektinhaber zu fragen.

| Spezifikation | Festzulegen | Anforderungen |
|---|---|---|
| `specs/simulation.md` | Zustandsnamen, Übergänge und Verarbeitungsreihenfolge; Befehle und Zustandsfelder einschließlich `offRoad`, Abbruch, Geschwindigkeit, Ausrichtung und Bewegungsrichtung; Einheiten; Zeitfortschreibung; Erkennung des Abbruchzeitpunkts innerhalb eines Schritts einschließlich Toleranz; Koordinatenwert der Startposition | P1-004 bis P1-013, P1-016 bis P1-018, P1-021 bis P1-023, P1-025, P1-026 |
| `specs/road.md` | Breite von Spuren und Fahrbahn; Lage der Außengrenzen; technische Umsetzung der Endlosigkeit; exakte Berührung einer Grenze bei `offRoad`; Umsetzung der Messregel | P1-001, P1-002, P1-008 bis P1-011, P1-019 |
| `specs/car.md` | Länge und Breite; Umsetzung von Beschleunigung, Bremsung, Ausrollen und Richtungswechsel; exakter Stillstand und Begrenzung auf das Höchsttempo; Umsetzung der Lenkfunktion mit Drehung um den Fahrzeugmittelpunkt; Bewegungsbahn innerhalb eines Simulationsschritts | P1-003 bis P1-010, P1-021 bis P1-023 |
| `specs/ui.md` | Tastenerfassung und Fokuserkennung; Schaltflächen; Darstellung der Tastenbelegung; Fahransicht und Skalierung; rote Markierung und Meldungen; Rundung und Gestaltung der Anzeigen | P1-011 bis P1-020, P1-024, P1-025 |
| `specs/product.md` | Übergreifende Regeln zu Einheiten und Zeitangaben, soweit vom Projektinhaber vorgesehen | alle |

Zusätzlich sind numerische Toleranzen und reproduzierbare Messverfahren festzulegen. Dieses Dokument ändert keine dieser Dateien und erteilt keinen Implementierungsauftrag. Laut README wird zuerst die Simulation nach `main` zusammengeführt, danach die Oberfläche umgesetzt.

## 10. Entschieden: O1-001, Messregel der 2-Meter-Abbruchgrenze

O1-001 war bis Version 1 der einzige offene Produktpunkt. Der Projektinhaber hat ihn am 01.01.2027 entschieden. Grundlage war die Analyse des Simulations-Agenten in `reports/simulation-berichte.md`.

| Entscheidung | Frage | Festlegung |
|---|---|---|
| D27 | Wie wird gemessen? | Größter senkrechter Abstand einer der vier Fahrzeugecken zur jeweiligen Außengrenze |
| D28 | Wann wird geprüft? | Erster Grenzübertritt innerhalb eines Simulationsschritts; keine nachträgliche Korrektur der Position |
| D29 | Worauf beziehen sich Position und Drehung? | Geometrischer Fahrzeugmittelpunkt |
| D30 | Ab wann wird abgebrochen? | Bereits bei exakt 2,00 m: `d_max(t) ≥ 2,00 m` |

Die verbindlichen Regeln stehen in 5.5 (Referenzpunkt) und 5.7 (Messregel und Abbruch), die Prüfschritte in 8.2 (QA-19 bis QA-21, QA-31, QA-39, QA-40). Die Messregel gilt für die gerade Straße der Ausbaustufe 1. Für spätere Kurven ist sie neu zu prüfen.

Damit enthält diese Spezifikation keinen offenen Produktpunkt. Die technischen Festlegungen aus Abschnitt 9 stehen weiterhin aus.

## 11. Nachweis der Entscheidungen

| Entscheidung | Inhalt | Abschnitte |
|---|---|---|
| D1 | Tastenbelegung | 4.1 |
| D2 | Halten, Loslassen, gleichzeitige Eingaben, Bremsvorrang | 4.2 |
| D3 | Grundwerte der Fahrphysik, Trägheit | 5.3 |
| D4 | Fahrbahngeometrie, Fahrzeugrechteck, 2-Meter-Grenze | 5.1, 5.2, 5.6, 5.7, 10 |
| D5 | Fortlaufender Zustand `offRoad` | 5.6 |
| D6 | Darstellung des Verlassens, Meldungen, Trennung von Simulation und Oberfläche | 5.8, 7.2 |
| D7 | Steuerbarkeit außerhalb, Abbruch ohne Fortsetzen | 5.7, 6.2 |
| D8 | Start, Pause, Fortsetzen, Neustart | 6.1 bis 6.3 |
| D9 | Gerade, endlose Straße ohne Kurven | 5.1, 3.2 |
| D10 | Fünf-Minuten-Tests | 5.1, QA-15, QA-16 |
| D11 | Browser, Auflösung, Eingabegeräte, Sprache | 7.1, 7.2 |
| D12 | Geschwindigkeits- und Richtungsanzeige | 5.9, 7.2 |
| D13 | Grundregeln der Lenkung | 5.5 |
| D14 | Fokusverlust: Eingaben zurücksetzen, pausieren, bewusst fortsetzen | 6.4 |
| D15 | Ausrollen durch antriebsunabhängigen Widerstand | 5.3, 3.2 |
| D16 | Richtungswechsel | 5.4 |
| D17 | Neustart führt nach „Bereit“, kein automatischer Start | 6.2, 6.3 |
| D18 | Rote Markierung bei teilweisem und vollständigem Verlassen | 5.8 |
| D19 | Fokusverlust je Zustand | 6.2, 6.4 |
| D20 | Tempoabhängige Lenkstärke mit Maximum bei 40 % | 5.5 |
| D21 | Vorwärts und Rückwärts gleichzeitig | 4.2, 5.4 |
| D22 | Ausschließlich zwei seitliche Außengrenzen | 5.1, 5.6, 5.8, 3.2 |
| D23 | Konkreter Ausgangszustand | 6.3 |
| D24 | Ausrollverzögerung 1 m/s² | 5.3 |
| D25 | Lenkfaktor 30 % beim Höchsttempo | 5.5 |
| D26 | Mathematische Lenkfunktion | 5.5 |
| D27 | Messregel der Abbruchentfernung | 5.7, 10 |
| D28 | Erkennung des ersten Grenzübertritts innerhalb eines Simulationsschritts, keine Positionskorrektur | 5.7, 10 |
| D29 | Fahrzeugmittelpunkt als Referenzpunkt | 5.5, 10 |
| D30 | Abbruch bereits bei exakt 2,00 m | 5.7, 10 |

## 12. Freigaberegel

Version 1 wurde am 01.01.2027 freigegeben. Version 1.1 wurde am 01.01.2027 freigegeben.

## Anhang A: Herkunft und aufgelöste Widersprüche

Grundlagen: `product-stufe-1-entwurf.md`, `product-stufe-1-entwurf2.md`, `product-stufe-1-ergaenzung-entwurf.md` und `product-stufe-1-ergaenzung-entwurf2.md`, archiviert unter `specs/history/product-stufe-1/`.

| Frühere Aussage | Auflösung | Grundlage |
|---|---|---|
| Lenkempfindlichkeit sinkt mit steigendem Tempo (D13, Punkt 5; QA-14) | Anstieg bis 40 % des jeweiligen Höchsttempos, erst darüber Abnahme | D20, D26 |
| Lenkformel ist noch technisch festzulegen | Formel ist festgelegt | D26 |
| Gegenrichtung bremst immer / gegenläufige Eingaben heben sich auf | Gleichzeitig: Aufhebung und Ausrollen. Ausschließlich Gegenrichtung: Richtungswechsel | D16, D21 |
| Fokusverlust pausiert ohne Einschränkung (D14) | Nur „Läuft“ wird pausiert; die übrigen Zustände bleiben erhalten | D19 |
| Rote Markierung nur bei teilweisem Verlassen (D6) | Auch bei vollständigem Verlassen | D18 |
| Verlassen „an einer anderen Begrenzung“ (frühere Fassung von D18) | Nur zwei seitliche Außengrenzen | D22 |
| „Fortsetzen ist erst nach einem Neustart möglich“ (D7, D8, P1-010) | Nach dem Neustart ist „Start“ erforderlich, nicht „Fortsetzen“ | D17, D23 |
| Bewegung bleibt nach dem Loslassen „zunächst bestehen“ (D3) | Sie bleibt bestehen und nimmt mit 1 m/s² ab | D15, D24 |
| Keine automatische Reaktion auf das Straßenverlassen (erster Entwurf) | Weiterfahrt bis 2 Meter, dann Abbruch | D4, D7 |
| Bedienung, Fahrphysik, Anzeigen, Kurven, Browser offen (erster Entwurf) | Entschieden | D1 bis D14 |
| Messregel der Abbruchgrenze offen (O1-001, Version 1) | Entschieden | D27 bis D30 |

Die Abnahmekriterien AC1 bis AC11 des ersten Entwurfs sind so aufgegangen: AC1 in QA-22 und QA-26, AC2 in QA-01, AC3 in QA-02, AC4 in QA-03, AC5 in QA-05, AC6 in QA-04, QA-12 und QA-13, AC7 in QA-15, AC8 in QA-16, AC9 in QA-17 und QA-20, AC10 in QA-31, AC11 in QA-32.

Nicht als Regel übernommen, weil nie bestätigt: der Vorschlag des ersten Entwurfs, dass Bedienung und Beurteilung ohne Quellcodeänderung und ohne Entwicklerwerkzeuge möglich sein sollen, sowie die Abnahmeregel. Letztere steht als unverbindlicher Vorschlag in 8.3. Beides hält die Umsetzung nicht auf und ist kein offener Produktpunkt.
