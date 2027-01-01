# Technische Spezifikation – Simulation

**Status: ENTWURF – Version 0.1 – NICHT FREIGEGEBEN**

**Dokument:** `specs/simulation.md`  
**Geltungsbereich:** DriveSim, Ausbaustufe 1  
**Grundlage:** `specs/product-stufe-1.1.md` (Version 1.1), 5.6, 5.7, 6, 7.2; `docs/decisions.md`, D27 bis D30; Querschnittsregeln in `specs/product.md`, Abschnitt 6; Geometrie in `specs/road.md`; Bewegung in `specs/car.md`. Kennzeichnungen siehe `specs/product.md`, Abschnitt 2.

## 1. Zweck

Festlegung der Zustände, des Ablaufs eines Zeitschritts, der Abbruchprüfung und der Schnittstelle zur Oberfläche.

## 2. Eingaben

Befehle nach 5.1. Die Simulation greift weder auf den Browser noch auf die Systemuhr zu.

## 3. Ausgaben

Schreibgeschützter Zustand nach 5.2 und eine Rückmeldung je Befehl.

## 4. Regeln

### 4.1 Zustände

Es gibt genau die vier Zustände `ready`, `running`, `paused` und `aborted` mit der Bedeutung aus der Produktspezifikation. **[P: 6.1]** Nur in `running` werden Zeitschritte gerechnet.

### 4.2 Übergänge

Verbindlich nach **[P: 6.2]**, hier mit den technischen Namen:

| Zustand | `start` | `pause` | `resume` | `restart` | `focusLost` | Abbruch im Schritt |
|---|---|---|---|---|---|---|
| `ready` | `running` | ungültig | ungültig | `ready` | `ready` | – |
| `running` | ungültig | `paused` | ungültig | `ready` | `paused` | `aborted` |
| `paused` | ungültig | ungültig | `running` | `ready` | `paused` | – |
| `aborted` | ungültig | ungültig | ungültig | `ready` | `aborted` | – |

„ungültig“ heißt: kein Zustandswechsel, Rückmeldung nach 4.9.

### 4.3 Eingaben

Halten, Loslassen, Zusammenführen und Vorrang: **[P: 4.2]**, Umsetzung in `car.md`, 4.3 und 4.5. Außerhalb der Fahrbahn gelten bis zum Abbruch dieselben Regeln. **[P: 5.7, D7]**

**[TV-16]** Die Oberfläche meldet mit `setInput` immer alle fünf Eingaben zusammen. Die Meldung ersetzt die vorige vollständig und gilt ab dem nächsten Schritt. Eingaben werden in jedem Zustand angenommen; eine Wirkung haben sie nur in `running`.

**[TV-17]** Gehaltene Tasten bleiben aktiv, solange sie gedrückt sind, auch über Start, Pause, Fortsetzen und Neustart hinweg. Wer W hält und „Start“ drückt, fährt sofort los. Einzige Ausnahme ist der Fokusverlust: Er setzt alle Eingaben zurück. **[P: 6.4]** Siehe TF-05.

### 4.4 Ablauf eines Zeitschritts

**[TV-18]** `step()` in `running` arbeitet in dieser Reihenfolge:

1. Zuletzt gemeldete Eingabe für den ganzen Schritt übernehmen.
2. Bewegungsbahn nach `car.md`, 4.4 bis 4.6 bestimmen.
3. Ersten Zeitpunkt `τ*` mit `d_max ≥ 2,00 m` nach 4.5 suchen.
4. Ohne Abbruch: Lage und Geschwindigkeit für `τ = Δt` übernehmen, Schrittzahl um 1 erhöhen.
5. Mit Abbruch: Lage und Geschwindigkeit für `τ*` übernehmen, Zeit auf `n · Δt + τ*` setzen, Zustand `aborted`. Der Rest des Schritts wird nicht ausgeführt.
6. `θ` normieren, `offRoad`, `dMax`, Drehrate und Bewegungsrichtung aus der übernommenen Lage bestimmen.

Befehle werden nacheinander und nie während eines Schritts verarbeitet.

### 4.5 Erkennen des Abbruchs im Zeitschritt

#### Verbindliche Vorgaben

Abbruch am ersten Zeitpunkt mit `d_max(t) ≥ 2,00 m`, auch innerhalb eines Schritts; das Fahrzeug bleibt in der dort erreichten Lage auf der berechneten Bahn; keine nachträgliche Korrektur. **[P: 5.7, D27, D28, D30]**

#### Warum einfache Verfahren nicht genügen

- Eine Prüfung nur am Schrittende hält bis zu rund 0,34 m zu spät an und übersieht kurze Übertritte. Dieselbe Größenordnung nennt die Analyse zu O1-001.
- Auch zusätzliche feste Messpunkte im Schritt lassen Lücken. Zwischen zwei Punkten kann `d_max` kurz 2,00 m erreichen und wieder sinken, zum Beispiel beim Gegenlenken nahe der Grenze.

Nötig ist deshalb eine Aussage über den gesamten Bereich zwischen zwei Messpunkten.

#### Mathematische Grundlage

Für jede der vier Ecken und beide Seiten wird `u(τ) = y_i(τ)` beziehungsweise `u(τ) = −y_i(τ)` betrachtet. Das sind acht Funktionen. Der Abbruch ist erreicht, sobald eine davon `G = W/2 + 2,00 m = 7,25 m` erreicht (`road.md`, 4.4).

**Hilfssatz.** Ist `u'` auf `[a, b]` stetig und außer an endlich vielen Stellen `|u''| ≤ M`, dann gilt für jedes `τ` in `[a, b]`:

```text
u(τ) ≤ max(u(a), u(b)) + M · (b − a)² / 8
```

*Beweis.* Sei `g(τ)` die Gerade durch `(a, u(a))` und `(b, u(b))` und `q(τ) = M/2 · (τ − a) · (b − τ)`. Dann ist `h = u − g − q` an beiden Rändern null und hat eine stetige erste Ableitung. Wegen `h'' = u'' + M ≥ 0` nimmt `h'` nicht ab, `h` ist also konvex und damit auf `[a, b]` höchstens null. Folglich ist `u ≤ g + q`. `g` ist höchstens der größere Randwert, `q` höchstens `M · (b − a)² / 8`. ∎

Die Voraussetzungen sind mit E1 und E2 aus `car.md`, 4.7 für den ganzen Schritt erfüllt, mit `M = 32 m/s²`.

#### Verfahren

**[TV-19]** `U(τ)` ist der größte der acht Werte bei `τ`. `ρ = 10⁻¹² m` ist eine Reserve für Rundung.

1. Ist `U(0) ≥ G`, ist `τ* = 0`.
2. Sonst wird der Bereich `[0, Δt]` untersucht:
   - **Frei:** Ist `max(U(a), U(b)) + M · (b − a)²/8 + ρ < G`, gibt es in `[a, b]` keinen Übertritt.
   - **Teilen:** Sonst wird der Bereich halbiert. Zuerst wird die linke Hälfte vollständig untersucht, die rechte nur, wenn links kein Übertritt gefunden wurde.
   - **Kleinster Bereich:** Nach 20 Halbierungen (`δ = Δt / 2²⁰ ≈ 1,6 · 10⁻⁸ s`) wird nicht weiter unterteilt. Ist `U(b) ≥ G`, liegt der Übertritt in diesem Bereich. Sonst gilt er als frei.
3. Im gefundenen kleinsten Bereich wird mit 24 weiteren Halbierungen zwischen einem Punkt mit `U < G` und einem Punkt mit `U ≥ G` eingegrenzt. `τ*` ist der zuletzt gefundene Punkt mit `U ≥ G`.

Die Halteposition ist die Bahn bei `τ*`. Sie wird nicht verschoben und nicht auf 2,00 m gerundet.

`ρ` und die Zahl der Halbierungen steuern nur, wie genau gesucht wird. Ein Abbruch erfolgt nie, solange der berechnete Wert unter `G` liegt.

#### Was nachgewiesen ist

Der Nachweis gilt für die mathematisch exakte Bahn und exakte Rechnung:

- **N1.** Als „frei“ eingestufte Bereiche enthalten keinen Übertritt. Das folgt direkt aus dem Hilfssatz.
- **N2.** Weil links zuerst vollständig gesucht wird, liegt vor dem gefundenen kleinsten Bereich kein Übertritt, der 2,00 m um mehr als `M · δ²/8 ≈ 10⁻¹⁵ m` übersteigt. `τ*` liegt höchstens `δ` nach dem ersten solchen Übertritt.
- **N3.** Ein Übertritt innerhalb eines Schritts, der an beiden Schrittenden unter 2,00 m liegt, ist höchstens `M · Δt²/8 ≈ 1,11 mm` hoch.

| Fall aus dem Auftrag | Warum abgedeckt |
|---|---|
| Beschleunigen mit Lenken | `M` enthält veränderliche Geschwindigkeit und Drehrate |
| Bremsen bis zum Stillstand mit Lenken | E1 und E2 gelten über die Abschnittsgrenze beim Stillstand hinweg |
| Rückwärtsfahrt mit Lenken | eigene Schranke in E2, kleiner als `M` |
| Richtungswechsel und 40-%-Punkt im Schritt | wie beim Stillstand, E1 und E2 |
| kurzes Überschreiten und Zurückkehren | Hilfssatz gilt für den ganzen Bereich, nicht nur für Messpunkte |
| Wechsel der maßgeblichen Ecke | alle acht Funktionen werden einzeln abgeschätzt; der Hilfssatz wird nie auf das Maximum selbst angewendet |
| beide Außengrenzen | beide Vorzeichen sind in den acht Funktionen enthalten |

Die Zeile „Frei“ darf mit `U` gerechnet werden: Jede Einzelfunktion ist an den Rändern höchstens `U(a)` beziehungsweise `U(b)`.

#### Was nicht nachgewiesen ist

- **G1 – Berührung im Rundungsbereich.** Erreicht eine Bahn 2,00 m nur gerade eben und kehrt dann um, kann das Verfahren einen Übertritt übersehen, der im Bereich der Rundung liegt, oder ihn durch Rundung um diesen Betrag zu früh melden. Das betrifft auch die exakte Berührung von 2,00 m an einem Umkehrpunkt. D30 verlangt dort den Abbruch; garantiert werden kann er mit Zahlen endlicher Genauigkeit nicht. Siehe TF-07.
- **G2 – Rundungsfehler.** Dass die Rundungsfehler der Lageberechnung unter `ρ = 10⁻¹² m` bleiben, ist angenommen und nicht bewiesen. Seitliche Werte bleiben im zweistelligen Meterbereich, dort beträgt der Darstellungsfehler rund 10⁻¹⁵ m. Die Annahme lässt damit einen Abstand von etwa drei Größenordnungen.
- **G3 – Näherung der Position.** Der Nachweis setzt die exakte Bahn voraus. Die Gauß-Formel aus `car.md`, 4.6 weicht rechnerisch um weniger als 10⁻¹⁴ m davon ab; das ist belegt, aber nicht bewiesen.

G1 bis G3 zusammen begründen die zugesicherte Rechentoleranz `ε_sim = 10⁻⁹ m` (`product.md`, 6.7).

**Rechnerischer Beleg, kein Beweis:** Eine Vergleichsrechnung des Product Managers mit 40.000 zufälligen Schritten nahe der Grenze fand jeden der Übertritte, die eine Abtastung mit 401 Punkten zeigte. Darunter waren 150 Fälle, in denen `d_max` am Schrittende wieder unter 2,00 m lag. Die Halteposition lag höchstens 2 · 10⁻¹⁴ m über 2,00 m. Nötig waren höchstens rund 1.000 Lageberechnungen in einem Schritt, in den allermeisten Schritten genügen zwei.

#### Annahmen des Verfahrens

- A1: Die Eingabe ist im Schritt gleichbleibend (TV-13).
- A2: Die Straße ist gerade (D9). Für Kurven gilt weder die Messung noch der Nachweis.
- A3: `M` passt zu Maßen und Fahrwerten. Bei Änderungen ist `M` neu zu berechnen.
- A4: G2 und G3.

Ein anderes Verfahren ist zulässig, wenn es dieselben Zusicherungen aus `product.md`, 6.7 erfüllt und für den Bereich zwischen Messpunkten einen gleichwertigen Nachweis führt.

#### Mehrere Ereignisse zugleich

- Erreichen mehrere Ecken oder beide Seiten die Grenze im selben Zeitpunkt, ist das ein einziger Abbruch. `abort.side` nennt `left`, `right` oder `both`.
- Treffen Fokusverlust und Abbruch zusammen, ist das Ergebnis `aborted`. **[P: 6.4]** Technisch: `focusLost` wird nach dem laufenden Schritt verarbeitet und ändert `aborted` nicht. Kommt `focusLost` vor dem Schritt an, wird nicht weitergerechnet; ein Abbruch ist dann nicht eingetreten.
- Ein gleichzeitig gewählter Neustart wird nach dem Schritt verarbeitet und führt nach `ready`.

### 4.6 Ausgangszustand

Mittlere Spur, mittig, parallel, Front vorwärts, Tempo 0, Zustand Bereit; gilt beim Öffnen und nach jedem Neustart. **[P: 6.3, D17, D23]**

**[TV-20]** `x = 0`, `y = 0`, `θ = 0`, `v = 0`, Schrittzahl 0, `offRoad = false`, `dMax = 0`, `abort = null`. Der Seed bleibt erhalten. Ein Neustart erzeugt, löscht oder speichert keine Daten außerhalb des Simulationszustands.

### 4.7 Fokusverlust

`focusLost` setzt in jedem Zustand alle fünf Eingaben auf `false` und führt `running` nach `paused`. **[P: 6.4, D14, D19]** Mehrfache Meldungen haben keine weitere Wirkung. Die Rückkehr des Fokus ist kein Befehl und ändert nichts.

**[TV-21]** In `paused` und `aborted` bleiben alle Fahrzeugwerte eingefroren, auch `speed`. Das Fahrzeug bewegt sich nicht, `speed` nennt das Tempo beim Anhalten. Nach `resume` geht die Fahrt mit diesem Tempo weiter; die Produktspezifikation verlangt, dass der Fortschritt wieder aufgenommen wird. Siehe TF-06.

### 4.8 Prüfstart für QA

Die Winkel und Abstände aus QA-20 und QA-39 lassen sich durch Fahren nicht gezielt genau herstellen. Mit 0° kann ein Fahrzeug die Grenze durch Geradeausfahrt gar nicht erreichen, weil es sich nicht seitwärts bewegt.

**[TV-22]** Beim Erzeugen der Simulation kann ein Prüfstart mit `x`, `y`, `θ` und `v` angegeben werden.

- Er ersetzt nur die Lage und das Tempo im ersten Zustand `ready`. Alles andere läuft unverändert, auch die Abbruchprüfung.
- Der erste Neustart führt in den normalen Ausgangszustand nach 4.6.
- Die Oberfläche bietet ihn nicht an. Siehe TF-08.

### 4.9 Ungültige Befehle

Teil von TV-16:

- Ein ungültiger Befehl ändert nichts und löst keine Ausnahme aus.
- Jeder Befehl liefert `{ ok: true }` oder `{ ok: false, error }`.
- `error` ist `invalidState`, wenn der Befehl im aktuellen Zustand nicht möglich ist, und `invalidArgument`, wenn Angaben fehlen, zusätzliche Felder enthalten sind oder der Typ nicht stimmt.
- Eine fehlerhafte `setInput`-Meldung wird ganz verworfen; die vorige Eingabe gilt weiter.
- Nur das Erzeugen der Simulation mit ungültigem Seed oder Prüfstart schlägt mit einem `RangeError` fehl, weil es dann keine Simulation gibt.

## 5. Schnittstelle

Die Oberfläche nutzt ausschließlich `app/simulation/index.mjs` (Vorschlag der README). Namen und Felder sind Teil von TV-16.

### 5.1 Befehle

| Befehl | Angaben | Wirkung |
|---|---|---|
| `createSimulation({ seed, testStart })` | beide freiwillig; `testStart`: `{ x, y, heading, speed }`, endliche Zahlen, −π < `heading` ≤ π, −5 ≤ `speed` ≤ 20 | erzeugt eine Simulation in `ready` |
| `start()` | – | 4.2 |
| `pause()` | – | 4.2 |
| `resume()` | – | 4.2 |
| `restart()` | – | 4.2, 4.6 |
| `focusLost()` | – | 4.7 |
| `setInput({ forward, backward, left, right, brake })` | alle fünf, `true` oder `false` | 4.3 |
| `step()` | – | rechnet genau einen Schritt; außerhalb von `running` `invalidState` |
| `getState()` | – | liefert den Zustand nach 5.2 |

### 5.2 Zustand

`getState()` liefert eine schreibgeschützte Momentaufnahme. Spätere Schritte ändern sie nicht, und Änderungsversuche wirken nicht auf die Simulation zurück.

| Feld | Inhalt | Einheit oder Werte |
|---|---|---|
| `status` | Zustand | `ready`, `running`, `paused`, `aborted` |
| `seed` | Seed | ganze Zahl |
| `stepCount` | vollständig gerechnete Schritte | ganze Zahl |
| `time` | Simulationszeit | s |
| `input` | wirksame Eingabe mit fünf Feldern wie in `setInput` | `true`, `false` |
| `road.laneCount`, `road.laneWidth`, `road.width` | Straßenmaße | 3, m, m |
| `car.id` | Kennung | `car-1` |
| `car.length`, `car.width` | Abmessungen | m |
| `car.x`, `car.y` | Mittelpunkt | m |
| `car.heading` | Ausrichtung `θ` | rad |
| `car.speed` | Geschwindigkeit `v` mit Vorzeichen | m/s |
| `car.yawRate` | Drehrate mit Vorzeichen für `car.speed` und die wirksame Eingabe; außerhalb von `running` der letzte Wert | rad/s |
| `car.travelDirection` | Bewegungsrichtung aus dem Vorzeichen von `v` | `forward`, `backward`, `standstill` |
| `car.offRoad` | `road.md`, 4.3 | `true`, `false` |
| `car.dMax` | `road.md`, 4.4 | m |
| `abort` | `null` oder `{ time, side }` | s; `left`, `right`, `both` |

Für `aborted` nennt `stepCount` die Zahl der vollständigen Schritte, `time` den Abbruchzeitpunkt.

### 5.3 Trennung von Simulation und Oberfläche

Die Simulation allein berechnet Bewegung, Tempo, Bewegungsrichtung, `offRoad` und Abbruch. **[P: 7.2]** Sie weiß nichts von Tasten, Schaltflächen, Farben oder Bildrate. Wann wie viele Schritte aufgerufen werden, bestimmt die Oberfläche nach `ui.md`, 4.8; das Ergebnis eines Schritts hängt davon nicht ab.

## 6. Zustandsänderungen

| Auslöser | Änderung |
|---|---|
| `start`, `pause`, `resume` | nur `status` |
| `restart` | gesamter Zustand nach 4.6, außer Seed und gehaltenen Eingaben |
| `focusLost` | Eingaben, gegebenenfalls `status` |
| `setInput` | nur Eingaben |
| `step` | Zeit, Schrittzahl, Fahrzeugwerte, gegebenenfalls `status` und `abort` |
| `getState` | keine |

Andere Seiteneffekte gibt es nicht.

## 7. Akzeptanzkriterien

1. Alle Zellen der Tabelle in 4.2 verhalten sich wie angegeben. (QA-21, QA-22, QA-23, QA-36)
2. Neustart ergibt denselben Zustand wie das erste Öffnen. (QA-24)
3. Fokusverlust nach 4.7. (QA-25, QA-36)
4. Gleiche Eingabe je Schritt ergibt denselben Zustand. (QA-38)
5. Außerhalb der Fahrbahn und unter 2,00 m wirken alle Eingaben wie auf der Fahrbahn. (QA-19)
6. Ungültige Befehle nach 4.9 ändern nichts.
7. Die folgenden Prüffälle liefern die Sollwerte innerhalb der Prüftoleranzen aus `product.md`, 6.7. (QA-20, QA-39, QA-40)

### Prüffälle zum Abbruch

Prüfstart mit `x = 0`, dann `start()`, Eingabe setzen und **ein** Schritt. Maße nach TV-09 und TV-12. Werte in m, rad, m/s und ms.

| Fall | `y` | `θ` | `v` | Eingabe | Erwartung |
|---|---:|---:|---:|---|---|
| F1 Beschleunigen, links lenken | 5,35 | 0,5 | 10 | vorwärts, links | Abbruch, `side = left` |
| F2 wie F1, rechte Grenze | −5,35 | −0,5 | 10 | vorwärts, rechts | Abbruch, `side = right` |
| F3 Bremsen bis zum Stillstand, links lenken | 5,4031 | 0,5 | 0,1 | Bremse, links | Abbruch vor dem Stillstand |
| F4 Rückwärts, links lenken | 5,37 | −0,5 | −4 | rückwärts, links | Abbruch mit hinterer linker Ecke |
| F5 kurzer Übertritt | 5,93525 | 0,205 | 8 | vorwärts, rechts | Abbruch, obwohl `d_max` am Schrittende 1,999762 wäre |
| F6 Wechsel der Ecke | 6,3681 | −0,003 | 8 | vorwärts, links | Abbruch mit vorderer linker Ecke; zu Beginn lag die hintere linke außen |
| F7 genau 2,00 m, parallel | 6,375 | 0 | 0 | keine | Abbruch bei `τ* = 0`, `d_max` genau 2 |
| F8 knapp darunter, parallel | 6,374 | 0 | 0 | keine | kein Abbruch, `d_max = 1,999` |
| F9 wie F5, ohne Übertritt | 5,9351 | 0,205 | 8 | vorwärts, rechts | kein Abbruch; höchster Wert im Schritt 1,999927 |
| F10 genau 2,00 m, 90° | 5 | π/2 | 0 | keine | Abbruch bei `τ* = 0`, `d_max` genau 2 |

Sollwerte am Ende:

| Fall | `τ*` in ms | `x` | `y` | `θ` | `v` |
|---|---:|---:|---:|---:|---:|
| F1 | 8,921750 | 0,078327375 | 5,393128897 | 0,506636151 | 10,044608748 |
| F2 | 8,921750 | 0,078327375 | −5,393128897 | −0,506636151 | 10,044608748 |
| F3 | 5,100180 | 0,000344852 | 5,403288411 | 0,500076776 | 0,054098384 |
| F4 | 13,276581 | −0,046928012 | 5,395788299 | −0,504914156 | −4,066382905 |
| F5 | 1,325515 | 0,010387507 | 5,937404138 | 0,203958943 | 8,006627577 |
| F6 | 7,725443 | 0,061952651 | 6,368102243 | 0,003067504 | 8,038627212 |
| F9 | – | 0,131396485 | 5,961522575 | 0,191910471 | 8,083333333 |

Die Werte für F1, F3 bis F6 und F9 wurden mit einem zweiten, unabhängigen Rechenverfahren (Runge-Kutta mit 40.000 Teilschritten) auf neun Nachkommastellen bestätigt. F2 ist das Spiegelbild von F1.

Für QA-20 bei 30° und 45° liegt die Grenze bei `y ≈ 5,367227772` und `y ≈ 5,040291309`. Diese Lagen sind nicht ohne Rundung darstellbar; geprüft wird dort mit Abständen von mindestens 10⁻⁵ m zur Grenze auf beiden Seiten.

## 8. Offene Punkte

- **[TF-05]** Sollen gehaltene Tasten nach „Start“, „Fortsetzen“ und „Neustart“ sofort wirken (TV-17), oder muss neu gedrückt werden?
- **[TF-06]** Welches Tempo soll nach Pause und Abbruch angezeigt werden: das Tempo beim Anhalten (TV-21) oder 0 km/h? Das Fahrzeug bewegt sich in beiden Zuständen nicht, und die Produktspezifikation nennt nur für den Stillstand 0 km/h.
- **[TF-07]** Ist die in G1 beschriebene Grenze von höchstens 10⁻⁹ m bei einer bloßen Berührung akzeptabel? Technisch lässt sie sich verkleinern, aber mit üblichen Zahlen nicht beseitigen.
- **[TF-08]** Darf es den Prüfstart (TV-22) geben? Ohne ihn sind QA-20 und QA-39 nicht wie beschrieben ausführbar.
