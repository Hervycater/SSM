# Produktspezifikation – Ausbaustufe 1: Fahren – Ergänzung D15 bis D20

**Status: ENTWURF – NICHT FREIGEGEBEN**

**Dokument:** `specs/product-stufe-1-ergaenzung-entwurf.md`  
**Ergänzt:** `specs/product-stufe-1-entwurf2.md` (Entwurf, Stand Commit `f485c49`, unverändert), im Folgenden „Ausgangsspezifikation“  
**Geltungsbereich:** DriveSim, Ausbaustufe 1 „Fahren“  
**Verbindlichkeit:** Erst nach Prüfung und ausdrücklicher Freigabe durch den Projektinhaber. Bis dahin ist die Datei keine Implementierungsgrundlage.

## 1. Zweck und Leseschlüssel

Diese Datei dokumentiert sechs Entscheidungen des Projektinhabers (D15 bis D20), die Lücken der Ausgangsspezifikation schließen. Sie ist neben der Ausgangsspezifikation zu lesen und ersetzt oder ändert deren Entscheidungen D1 bis D14 nicht. Wo eine neue Entscheidung mit dem bisherigen Text kollidiert, steht der Konflikt in Abschnitt 4 und bleibt bis zur Klärung durch den Projektinhaber offen.

| Kennzeichnung | Bedeutung |
|---|---|
| **[ENTSCHEIDUNG PROJEKTINHABER]** | Getroffene Produktentscheidung, inhaltlich unverändert wiedergegeben. |
| **[FOLGERUNG]** | Ergibt sich aus dem Zusammenwirken bestehender Entscheidungen. Führt keine neue Regel ein; die Herleitung ist angegeben. |
| **[PRODUKTVORSCHLAG]** | Vorschlag des Product Managers. Nicht beschlossen, auch nicht durch die Freigabe der Entscheidung, zu der er gehört. |
| **[TECHNISCHE KONKRETISIERUNG OFFEN]** | Das Verhalten ist entschieden, die technische Festlegung fehlt noch. |
| **[OFFEN – PROJEKTINHABER]** | Fachliche Frage, die nur der Projektinhaber entscheiden kann (Abschnitt 6). |

## 2. Übersicht

| Entscheidung | Thema | Betroffene Stellen der Ausgangsspezifikation | Konflikt |
|---|---|---|---|
| D15 | Ausrollen ohne Gas | 5.3 (D3); P1-005; QA-11 | keiner |
| D16 | Richtungswechsel | 4.2 (D2); 5.3 (D3); P1-004 bis P1-006; QA-06 | K2 |
| D17 | Neustart | 4.3 (D8); P1-010, P1-012, P1-013; QA-21, QA-22, QA-24 | K5 |
| D18 | Rote Markierung außerhalb der Fahrbahn | 5.5 (D5); 5.7 (D6); P1-011; QA-31 | K4 |
| D19 | Fokusverlust je Simulationszustand | 4.3 (D8); 4.4 (D14); P1-018; QA-25 | K3 |
| D20 | Geschwindigkeitsabhängige Lenkung | 5.4 (D13); P1-007; QA-14 | K1 |

## 3. Entscheidungen

### 3.1 D15 – Ausrollen ohne Gas

**[ENTSCHEIDUNG PROJEKTINHABER – D15]**

- Für Ausbaustufe 1 gilt ein vereinfachtes, antriebsunabhängiges Modell. Ein Benzin-, Diesel- oder Elektroantrieb wird nicht simuliert; es gibt weder ein konkretes Motorverhalten noch eine Unterscheidung zwischen Antriebsarten.
- Gibt der Nutzer kein Gas, verliert das Fahrzeug durch einen festgelegten Fahrwiderstand allmählich an Geschwindigkeit.
- Das Fahrzeug kommt dadurch auch ohne Bremse irgendwann zum Stillstand.

**[FOLGERUNG]**

- Heben sich Vorwärts und Rückwärts nach D2 auf, besteht kein Antriebsbefehl. Ohne Bremse rollt das Fahrzeug dann nach D15 aus.
- Ist die Bremse betätigt, gilt die Bremsverzögerung von 9 m/s² (D2, D3).
- Im Stillstand setzt der Fahrwiderstand das Fahrzeug nicht in Bewegung, denn er verringert nur vorhandene Geschwindigkeit.

**[PRODUKTVORSCHLAG – Zahlenwert und Modell]** Die Ausgangsspezifikation nennt keinen Wert für den Fahrwiderstand. Ohne Wert ist nur prüfbar, dass das Fahrzeug langsamer wird und stehen bleibt, nicht wie schnell. Vorgeschlagen wird:

- eine konstante Verzögerung von **1 m/s²**, solange weder Antrieb noch Bremse wirkt;
- keine zusätzliche Wirkung während Beschleunigung oder Bremsung, damit die entschiedenen Werte 5 m/s² und 9 m/s² unverändert gelten.

| Ausgangstempo | Zeit bis zum Stillstand | Rollstrecke |
|---|---:|---:|
| 72 km/h vorwärts (20 m/s) | 20 s | 200 m |
| 18 km/h rückwärts (5 m/s) | 5 s | 12,5 m |

Begründung: Eine konstante Verzögerung führt sicher zum Stillstand. Ein Widerstand, der nur proportional zur Geschwindigkeit wirkt, würde das Fahrzeug rechnerisch immer langsamer werden, aber nie ganz anhalten lassen. Der Wert 1 m/s² ist eine Setzung des Product Managers: deutlich schwächer als die Bremse und in der Vorführung gut sichtbar. Er ist zu bestätigen oder zu ersetzen (O1-007).

### 3.2 D16 – Richtungswechsel

**[ENTSCHEIDUNG PROJEKTINHABER – D16]** Wird während der Rückwärtsfahrt Vorwärts betätigt oder während der Vorwärtsfahrt Rückwärts, gilt:

1. Das Fahrzeug bremst zunächst mit 9 m/s² bis zum Stillstand.
2. Erst danach beginnt die Beschleunigung in die gewünschte Richtung.
3. Diese Beschleunigung beträgt 5 m/s².

Ein unmittelbarer Wechsel der Fahrtrichtung ohne vorheriges Abbremsen ist nicht vorgesehen.

**[FOLGERUNG]**

- „Vorwärtsfahrt“ und „Rückwärtsfahrt“ bezeichnen die tatsächliche Bewegung, nicht die gedrückte Taste. Während der Bremsphase bleiben deshalb das Vorzeichen der Geschwindigkeitsanzeige (D12), die Wirkrichtung der Lenkung (D13) und das maßgebliche Höchsttempo (D20) die der bisherigen Bewegung.
- Bleibt die Taste gedrückt, folgt die Beschleunigung ohne erneuten Tastendruck, weil die Eingabe nach D2 aktiv bleibt.
- Wird die Taste während der Bremsphase losgelassen, endet ihr Befehl (D2). Ist keine andere Fahr- oder Bremstaste aktiv, rollt das Fahrzeug nach D15 aus.
- Die Leertaste hat Vorrang (D2): Solange sie gedrückt ist, folgt auf den Stillstand keine Beschleunigung.

Rechenbeispiele aus den entschiedenen Werten: Aus 72 km/h vorwärts dauert das Abbremsen rund 2,2 s (rund 22,2 m), aus 18 km/h rückwärts rund 0,6 s (rund 1,4 m).

**Konflikt:** Verhalten bei gleichzeitig gedrückten Tasten Vorwärts und Rückwärts, siehe K2.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Die Berechnung im festen Zeitschritt muss den Stillstand tatsächlich erreichen und darf ihn nicht innerhalb eines Schritts überspringen (`specs/car.md`, `specs/simulation.md`).

### 3.3 D17 – Neustart der Simulation

**[ENTSCHEIDUNG PROJEKTINHABER – D17]** Bei einem Neustart gilt:

- Das Fahrzeug wird auf seine ursprüngliche Startposition zurückgesetzt.
- Es wird auf der ursprünglichen Startspur platziert.
- Die Simulation wechselt anschließend in den Bereitschaftszustand.
- Die Simulation beginnt erst nach einer erneuten Betätigung von „Start“. Ein Neustart startet sie nicht automatisch.

**[FOLGERUNG]**

- D17 konkretisiert den „definierten Anfangszustand“ aus Abschnitt 4.3 (D8). Da D8 den gesamten Fahrzeug- und Simulationszustand zurücksetzt, steht das Fahrzeug danach still, in seiner anfänglichen Ausrichtung und ohne Abbruchmeldung.
- Die Grenzen des Neustarts aus D8 gelten unverändert: Einstellungen, gespeicherte Daten und Projektdateien bleiben unberührt.

**[OFFEN – PROJEKTINHABER]** Weder D17 noch die Ausgangsspezifikation benennt die ursprüngliche Startspur, Startposition und Ausrichtung (O1-006). **[PRODUKTVORSCHLAG]** Mittlere Spur, Fahrzeug mittig in der Spur und in Vorwärtsrichtung parallel zur Straße. Begründung: Der Abstand zu beiden Fahrbahngrenzen ist gleich groß.

### 3.4 D18 – Fahrzeug teilweise oder vollständig außerhalb der Fahrbahn

**[ENTSCHEIDUNG PROJEKTINHABER – D18]** Die rote Fahrzeugmarkierung gilt bei teilweisem und bei vollständigem Verlassen der Fahrbahn:

- Sobald sich das Fahrzeug teilweise außerhalb befindet, wird es rot markiert.
- Die Markierung bleibt bestehen, wenn es vollständig neben der Fahrbahn steht.
- Sie verschwindet erst, wenn es sich wieder vollständig auf der Fahrbahn befindet.
- Die Regel gilt unabhängig davon, ob das Fahrzeug die Fahrbahn seitlich oder an einer anderen Begrenzung verlässt.

**[FOLGERUNG]** Damit deckt sich die Markierung mit dem Zustand `offRoad` (D5):

| Lage des Fahrzeugs | `offRoad` | Markierung | Statusanzeige |
|---|---|---|---|
| Vollständig auf der Fahrbahn | `false` | normal | keine Meldung „Außerhalb der Fahrbahn“ |
| Teilweise außerhalb | `true` | rot | „Außerhalb der Fahrbahn“ |
| Vollständig außerhalb | `true` | rot | „Außerhalb der Fahrbahn“ |

- Nach dem Abbruch an der 2-Meter-Grenze bleibt das Fahrzeug rot, weil es sich weiterhin außerhalb befindet. Zusätzlich erscheint die Abbruchmeldung (D6). Erst der Neustart stellt die normale Darstellung her.
- Die Oberfläche leitet die Markierung aus dem gelieferten Zustand ab und berechnet sie nicht selbst (D6).

**Konflikt:** „andere Begrenzung“, siehe K4.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Ob ein paralleles Fahrzeug vor dem Abbruch vollständig außerhalb sein kann, hängt von der Fahrzeugbreite (noch offen) und der Messregel O1-001 ab. Bei senkrechter Messung ist das nur mit einer Breite unter 2 m möglich. Die Breite wirkt sich deshalb auf die Prüfbarkeit dieses Falls aus.

### 3.5 D19 – Fokusverlust und Simulationszustand

**[ENTSCHEIDUNG PROJEKTINHABER – D19]** Das Verhalten bei Fokusverlust richtet sich nach dem aktuellen Zustand:

| Zustand beim Fokusverlust | Verhalten |
|---|---|
| Bereitschaft | Die Simulation bleibt in Bereitschaft. Kein automatischer Start, kein Zustandswechsel. |
| Laufend | Die Simulation wird automatisch pausiert. Aktive Eingaben werden zurückgesetzt. |
| Abgebrochen | Der Abbruchzustand bleibt bestehen und wird nicht in eine gewöhnliche, fortsetzbare Pause umgewandelt. |

Ein abgebrochener Simulationslauf ist nicht durch die normale Pausenfunktion fortsetzbar.

**[FOLGERUNG]**

- D19 nennt den Zustand „regulär pausiert“ nicht. Nach D14 bleibt die Simulation dort pausiert, bis der Nutzer bewusst fortsetzt.
- D14 setzt aktive Eingaben bei jedem Fokusverlust zurück. D19 wiederholt das nur für die laufende Simulation und hebt es für die übrigen Zustände nicht auf.
- Nach Rückkehr in das Fenster führt aus der Bereitschaft nur „Start“ weiter, aus der Pause „Fortsetzen“ und aus dem Abbruch nur „Neustart“ (D8, D14).

**Konflikt:** Wortlaut von D14, siehe K3.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Treffen Fokusverlust und Erreichen der Abbruchgrenze zusammen, muss das Ergebnis der Abbruchzustand sein. Die Verarbeitungsreihenfolge gehört in `specs/simulation.md`, die Erkennung des Fokusverlusts in `specs/ui.md`.

### 3.6 D20 – Geschwindigkeitsabhängige Lenkung

**[ENTSCHEIDUNG PROJEKTINHABER – D20]** Die Lenkstärke hängt von der aktuellen Geschwindigkeit und dem jeweiligen Höchsttempo ab:

- Bei sehr niedrigem Tempo ist die Lenkreaktion schwach.
- Mit zunehmender Geschwindigkeit nimmt die Lenkstärke zunächst zu.
- Bei etwa 40 % des jeweiligen Höchsttempos ist sie am größten.
- Bei weiter zunehmender Geschwindigkeit nimmt sie wieder ab.
- Bei Annäherung an das jeweilige Höchsttempo ist die Lenkung deutlich gedämpft.

Die Regel gilt für Vorwärts- und Rückwärtsfahrt und bezieht sich auf das Höchsttempo der jeweiligen Fahrtrichtung:

| Fahrtrichtung | Höchsttempo (D3) | Lenkmaximum bei etwa |
|---|---:|---:|
| Vorwärts | 72 km/h | 28,8 km/h (8 m/s) |
| Rückwärts | 18 km/h | 7,2 km/h (2 m/s) |

**[FOLGERUNG]**

- Im Stillstand bleibt das Fahrzeug nicht lenkbar (D13, Punkt 1).
- D20 regelt nur die Stärke. Die Wirkrichtung bei Rückwärtsfahrt bleibt wie in D13, Punkt 3.
- Wird ein anderes Höchsttempo konfiguriert, verschiebt sich das Lenkmaximum mit (D13, Punkt 6).
- Die Lenkstärke richtet sich nach dem tatsächlichen Tempo, unabhängig davon, ob das Fahrzeug beschleunigt, ausrollt oder bremst.

**Konflikt:** D13, Punkt 5, und QA-14, siehe K1.

**[PRODUKTVORSCHLAG – mathematische Umsetzung]** Mit `r = |v| / v_max` (aktuelles Tempo geteilt durch das Höchsttempo der tatsächlichen Fahrtrichtung, 0 bis 1) und dem Lenkfaktor `f(r)` als Anteil der maximalen Lenkstärke:

```text
für 0 ≤ r ≤ 0,4:   x = r / 0,4
                   f(r) = x · (2 − x)

für 0,4 < r ≤ 1:   y = (r − 0,4) / 0,6
                   f(r) = 1 − (1 − e) · y² · (3 − 2y)

e = Lenkfaktor beim Höchsttempo, Vorschlag: 0,3
```

| Anteil am Höchsttempo | Vorwärts | Rückwärts | Lenkfaktor (gerundet) |
|---:|---:|---:|---:|
| 0 % | 0 km/h | 0 km/h | 0,00 |
| 5 % | 3,6 km/h | 0,9 km/h | 0,23 |
| 20 % | 14,4 km/h | 3,6 km/h | 0,75 |
| 40 % | 28,8 km/h | 7,2 km/h | 1,00 |
| 60 % | 43,2 km/h | 10,8 km/h | 0,82 |
| 80 % | 57,6 km/h | 14,4 km/h | 0,48 |
| 100 % | 72 km/h | 18 km/h | 0,30 |

Eigenschaften: Die Funktion ist im Stillstand null, steigt bis 40 % durchgehend, fällt danach durchgehend und hat weder Sprung noch Knick (D13, Punkt 7). „Etwa 40 %“ wird rechnerisch als genau 40 % angesetzt. Die Werte gelten nur für diesen Vorschlag; der Endwert 0,3 ist eine Setzung für „deutlich gedämpft“ (O1-008).

**[OFFEN – PROJEKTINHABER]** Bevor eine Formel festgelegt werden kann, muss klar sein, welche beobachtbare Größe „Lenkstärke“ bezeichnet (O1-002):

- **Drehrate:** wie schnell sich die Ausrichtung ändert (Grad pro Sekunde).
- **Lenkwinkel beziehungsweise Kurvenkrümmung:** wie eng die gefahrene Kurve ist.

Beides ist nicht gleichbedeutend, denn Drehrate = Tempo × Krümmung. Liegt das Maximum der Krümmung bei 40 %, liegt das Maximum der Drehrate bei einem höheren Tempo. **[PRODUKTVORSCHLAG]** Drehrate, weil der Nutzer sie auf dem Bildschirm unmittelbar als Lenkreaktion sieht.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Der Absolutwert der maximalen Lenkstärke fehlt. Er ist je Fahrtrichtung zu prüfen: Dieselbe maximale Drehrate ergäbe rückwärts bei 2 m/s einen viermal kleineren Kurvenradius als vorwärts bei 8 m/s.

## 4. Konflikte mit der Ausgangsspezifikation

Der Product Manager löst diese Konflikte nicht auf. Die Empfehlungen sind Vorschläge.

| Nr. | Kollidierende Aussagen | Auswirkung | Empfehlung | Status |
|---|---|---|---|---|
| **K1** | **D20:** Die Lenkstärke steigt bis etwa 40 % und fällt danach. **D13, Punkt 5** (5.4), 9.1 zu P1-007, Abschnitt 12 und **QA-14:** Die Lenkempfindlichkeit sinkt mit steigendem Tempo, laut QA-14 kontinuierlich. | Zwischen sehr niedrigem Tempo und 40 % verlangen beide Texte Gegenteiliges. Ein D20-konformes Fahrzeug könnte QA-14 nicht bestehen. | D20 als maßgebliche Charakteristik bestätigen und D13, Punkt 5, sowie QA-14 auf den Bereich oberhalb von 40 % beziehen. | Offen, blockierend (O1-002) |
| **K2** | **D16:** Wird während der Fahrt die Gegenrichtung betätigt, bremst das Fahrzeug mit 9 m/s². **D2** (4.2) und **QA-06:** Vorwärts und Rückwärts gleichzeitig heben sich auf. | Hält der Nutzer Vorwärts und drückt zusätzlich Rückwärts, verlangt D16 eine Bremsung, D2 dagegen keinen Antrieb und damit nach D15 Ausrollen. | D2 behält Vorrang, solange beide Tasten gedrückt sind. D16 greift, sobald nur noch die Gegenrichtung aktiv ist. | Offen, blockierend (O1-003) |
| **K3** | **D19:** Bereitschaft und Abbruch bleiben bei Fokusverlust bestehen. **D14** (4.4), 4.3 und P1-018: Bei Fokusverlust wird die Simulation ohne Einschränkung auf einen Zustand automatisch pausiert. | Wörtlich gelesen würde D14 aus Bereitschaft oder Abbruch eine Pause machen. | Bestätigen, dass das automatische Pausieren aus D14 nur für die laufende Simulation gilt. | Offen, zu bestätigen (O1-004) |
| **K4** | **D18:** Die Regel gilt auch beim Verlassen „an einer anderen Begrenzung“. **D4, D9** (5.1): Es gibt nur zwei seitliche äußere Grenzen; in Fahrtrichtung ist die Straße endlos. | In Stufe 1 gibt es keine andere Begrenzung. Dieser Teil von D18 ist dort nicht prüfbar und darf nicht als Straßenende missverstanden werden. | Bestätigen, dass D18 keine weitere Begrenzung einführt und der Satz nur für spätere Erweiterungen vorsorgt. | Offen, zu bestätigen (O1-005) |
| **K5** | **D17:** Nach dem Neustart führt nur „Start“ weiter. **P1-010:** „Fortsetzen ist erst nach einem Neustart möglich.“ | P1-010 kann so gelesen werden, dass nach dem Neustart „Fortsetzen“ verfügbar ist. Abschnitt 2.2, Punkt 8, spricht dagegen von „gestartet“. | Bei der Konsolidierung in P1-010 „Fortsetzen“ durch „ein erneuter Start“ ersetzen. | Sprachliche Korrektur, nicht blockierend |

**Geprüft, kein Widerspruch:**

- **D15 und 5.3:** „Beim Loslassen des Antriebs bleibt die vorhandene Bewegung … zunächst bestehen“ schließt nur einen sofortigen Halt aus. Das allmähliche Ausrollen ist damit vereinbar. Bei der Konsolidierung sollte ergänzt werden, dass das Tempo dabei abnimmt; QA-11 ist entsprechend zu lesen.
- **D16 und D3:** Die Werte 9 m/s² und 5 m/s² sind identisch.
- **D17 und D8:** D17 konkretisiert den Anfangszustand.
- **D18 und D6:** D6 regelt nur „teilweise außerhalb“. D18 schließt die Lücke, ohne D6 zu ändern.

## 5. Beobachtbares Sollverhalten und Prüfvorschläge

Die Tabelle leitet Prüfungen aus D15 bis D20 ab. Sie ergänzt keine Produktregel und enthält keine Testergebnisse. Numerische Toleranzen fehlen wie in Abschnitt 9.3 der Ausgangsspezifikation und werden hier nicht erfunden.

| Prüf-ID | Bezug | Prüfschritt | Erwartetes Ergebnis | Ausführbarkeit |
|---|---|---|---|---|
| E-01 | D15 | Vorwärts beschleunigen, alle Tasten loslassen; rückwärts wiederholen. | Tempo nimmt allmählich ab, das Fahrzeug bleibt ohne Bremse stehen. | Qualitativ ja; Zeit und Strecke erst nach O1-007 |
| E-02 | D16 | Bei Vorwärtsfahrt Vorwärts loslassen und Rückwärts halten; umgekehrt wiederholen. | Verzögerung 9 m/s² bis zum Stillstand, danach Beschleunigung 5 m/s² in die neue Richtung. | Ja |
| E-03 | D16, D2 | Bei Vorwärtsfahrt Vorwärts halten und zusätzlich Rückwärts drücken. | Abhängig von K2. | Erst nach O1-003 |
| E-04 | D17 | Nach Fahrt und Abbruch „Neustart“ auslösen, dann warten, dann „Start“ betätigen. | Fahrzeug auf Startposition und Startspur, Bereitschaft; Lauf beginnt erst mit „Start“. | Konkrete Startlage erst nach O1-006 |
| E-05 | D18 | Fahrzeug teilweise, dann vollständig außerhalb, dann vollständig zurück auf die Fahrbahn bewegen. | Rot ab teilweisem Verlassen, durchgehend rot außerhalb, normal erst nach vollständiger Rückkehr. | Vollständig außerhalb nur bei passender Fahrzeugbreite |
| E-06 | D19 | In Bereitschaft, laufend, pausiert und abgebrochen jeweils den Fokus wechseln und zurückkehren. | Bereitschaft, Pause, Pause beziehungsweise Abbruch; kein automatischer Start und kein Fortsetzen nach Abbruch. | Ja; K3 vorher bestätigen |
| E-07 | D20 | Lenkstärke bei mehreren Tempi unter, bei und über 40 % vergleichen, vorwärts und rückwärts. | Anstieg bis etwa 40 % des jeweiligen Höchsttempos, danach Abnahme, nahe Höchsttempo deutlich gedämpft. | Erst nach O1-002 und technischer Lenkfunktion |

## 6. Offene Fragen an den Projektinhaber

O1-001 (Messregel der 2-Meter-Grenze) aus Abschnitt 11.1 der Ausgangsspezifikation bleibt unverändert offen und blockierend. Neu hinzu kommen:

| Nr. | Priorität | Betroffene Spezifikation | Frage |
|---|---|---|---|
| O1-002 | Blockierend | `specs/car.md` | Ersetzt der Verlauf aus D20 die Aussage „sinkt mit steigendem Tempo“ aus D13, Punkt 5, und QA-14 unterhalb von 40 % (K1)? Bezeichnet „Lenkstärke“ die Drehrate oder den Lenkwinkel? |
| O1-003 | Blockierend | `specs/car.md`, `specs/simulation.md` | Gilt bei gleichzeitig gedrücktem Vorwärts und Rückwärts die Aufhebung aus D2 oder die Bremsung aus D16 (K2)? |
| O1-004 | Zu bestätigen | `specs/simulation.md`, `specs/ui.md` | Gilt das automatische Pausieren aus D14 nur für die laufende Simulation (K3)? |
| O1-005 | Zu bestätigen | `specs/road.md` | Führt „andere Begrenzung“ in D18 für Stufe 1 keine weitere Grenze ein (K4)? |
| O1-006 | Zu klären | `specs/road.md`, `specs/simulation.md` | Welche Spur, Position und Ausrichtung sind die ursprüngliche Startlage? |
| O1-007 | Zu klären | `specs/car.md` | Wird der Fahrwiderstand als konstante Verzögerung von 1 m/s² bestätigt, oder gilt ein anderer Wert? |
| O1-008 | Zu klären | `specs/car.md` | Wird die vorgeschlagene Lenkfunktion mit einem Endwert von 30 % beim Höchsttempo bestätigt? |

## 7. Offene technische Umsetzungsdetails

Diese Punkte gehören in die Schnittstellenspezifikationen und dürfen das entschiedene Verhalten nicht ändern:

- Fahrwiderstand, Richtungswechsel und exakter Stillstand im festen Zeitschritt (`specs/car.md`, `specs/simulation.md`);
- Absolutwert der maximalen Lenkstärke je Fahrtrichtung (`specs/car.md`);
- Zustandsübergänge für Neustart, Fokusverlust und Abbruch einschließlich ihrer Reihenfolge (`specs/simulation.md`, `specs/ui.md`);
- Fahrzeugbreite und Behandlung der exakten Berührung einer Fahrbahngrenze (`specs/car.md`, `specs/road.md`);
- numerische Toleranzen und Messverfahren für E-01 bis E-07.

## 8. Status und Freigaberegel

Diese Datei bleibt **Entwurf – nicht freigegeben**. Sie ändert weder die Ausgangsspezifikation noch eine andere Datei und wird nicht eigenständig in die Ausgangsspezifikation übernommen. Ein Pull Request dient nur der Prüfung. Über Konflikte, Vorschläge, Konsolidierung und Freigabe entscheidet ausschließlich der Projektinhaber; maßgeblich ist die Freigabetabelle der README.
