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

**[TV-17]** Gehaltene Tasten bleiben aktiv, solange sie gedrückt sind, auch über Start, Pause, Fortsetzen und Neustart hinweg. Wer W hält und „Start“ drückt, fährt sofort los. Dieser Punkt ist noch nicht entschieden. Einzige Ausnahme ist der Fokusverlust: Er setzt alle Eingaben zurück. **[P: 6.4]** Siehe TF-05.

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

**[TV-19]** `U(τ)` ist der größte der acht Werte bei `τ`, berechnet mit der Bahn aus `car.md`, 4.6. `ρ = 10⁻¹² m` ist eine Reserve für Rechenfehler. Der Schritt ist in `2²⁰` gleiche kleinste Bereiche der Länge `δ = Δt / 2²⁰ ≈ 1,6 · 10⁻⁸ s` geteilt; ihre Randpunkte `τ_j = j · δ` heißen Rasterpunkte.

1. Ist `U(0) ≥ G`, ist `τ* = 0`. Steht das Fahrzeug während des ganzen Schritts, endet die Prüfung hier, weil sich die Lage nicht ändert.
2. Sonst wird der Bereich `[0, Δt]` untersucht:
   - **Frei:** Ist `max(U(a), U(b)) + M · (b − a)²/8 + ρ < G`, gibt es in `[a, b]` keinen Übertritt.
   - **Teilen:** Sonst wird der Bereich halbiert. Zuerst wird die linke Hälfte vollständig untersucht, die rechte nur, wenn links kein Übertritt gefunden wurde.
   - **Kleinster Bereich:** Nach 20 Halbierungen wird nicht weiter unterteilt. Ist `U(b) ≥ G`, liegt der Übertritt in diesem Bereich. Sonst gilt er als frei.
3. Im gefundenen kleinsten Bereich wird mit 24 weiteren Halbierungen zwischen einem Punkt mit `U < G` und einem Punkt mit `U ≥ G` eingegrenzt. `τ*` ist der zuletzt gefundene Punkt mit `U ≥ G`.

Die Halteposition ist die Bahn bei `τ*`. Sie wird nicht verschoben und nicht auf 2,00 m gerundet.

`ρ` und die Zahl der Halbierungen steuern nur, wie genau gesucht wird. Ein Abbruch erfolgt nie, solange der berechnete Wert unter `G` liegt.

#### Nachweis

**Rechenfehler.** Der berechnete Wert `U` weicht vom mathematisch exakten Wert höchstens um `ρ/2 = 5 · 10⁻¹³ m` ab:

| Quelle | Schranke |
|---|---:|
| Gauß-Formel, hergeleitet in `car.md`, 4.6 | 10⁻¹³ m |
| Rundung der Position: Zuwachs je Schritt höchstens 0,34 m, rund 30 Rechenschritte mit relativem Fehler 1,2 · 10⁻¹⁶ | 2 · 10⁻¹⁵ m |
| Fehler des Winkels bis 5 · 10⁻¹⁵ rad und von Sinus und Kosinus bis 10⁻¹⁵, Hebelarm höchstens 2,42 m zuzüglich 0,34 m | 2 · 10⁻¹⁴ m |
| Addition der Ecken bei Werten unter 16 m | 10⁻¹⁴ m |
| Summe | unter 1,4 · 10⁻¹³ m |

Die Anfangslage eines Schritts ist der gespeicherte Zustand und hat deshalb keinen Fehler.

**Satz.** Das Verfahren findet den ersten Rasterpunkt `τ_j` mit `U(τ_j) ≥ G`, oder es stellt richtig fest, dass es in diesem Schritt keinen gibt.

*Beweis.* Sei `[a, b]` als „frei“ eingestuft. Der exakte Wert überschreitet an den Rändern die berechneten Werte höchstens um `ρ/2`. Nach dem Hilfssatz liegt er im ganzen Bereich höchstens bei `max(U(a), U(b)) + ρ/2 + M · (b − a)²/8`. Der berechnete Wert an jedem Rasterpunkt darin liegt höchstens noch einmal `ρ/2` darüber, also unter `G`. Freie Bereiche enthalten damit keinen gesuchten Rasterpunkt. In kleinsten Bereichen wird der rechte Randpunkt direkt geprüft, der linke gehört zum Bereich davor oder ist `τ = 0`. Weil die linke Hälfte immer vollständig vor der rechten untersucht wird, ist der erste gefundene Punkt der erste überhaupt. Die Zahl der Bereiche ist endlich, das Verfahren endet also immer. ∎

**Folgen:**

- **N1.** Liegt der exakte `d_max` irgendwo im Schritt um mehr als `2 · 10⁻¹² m` über 2,00 m, wird abgebrochen. Zwischen zwei Rasterpunkten kann der exakte Wert die Randwerte höchstens um `M · δ²/8 ≈ 10⁻¹⁵ m` übersteigen.
- **N2.** Schritt 3 hält im Bereich zwischen dem letzten Rasterpunkt unter der Grenze und dem ersten an ihr. `τ*` liegt dort an einem Punkt mit berechnetem `d_max ≥ 2,00 m`, und zwar höchstens `10⁻¹² m` darüber. Ausgenommen ist ein Start jenseits der Grenze.
- **N3.** Ein Übertritt, bei dem beide Schrittenden unter 2,00 m liegen, ist höchstens `M · Δt²/8 ≈ 1,11 mm` hoch.

| Fall aus dem Auftrag | Warum abgedeckt |
|---|---|
| Beschleunigen mit Lenken | `M` enthält veränderliche Geschwindigkeit und Drehrate |
| Bremsen bis zum Stillstand mit Lenken | E1 und E2 gelten über die Abschnittsgrenze beim Stillstand hinweg |
| Rückwärtsfahrt mit Lenken | eigene Schranke in E2, kleiner als `M` |
| Richtungswechsel und 40-%-Punkt im Schritt | wie beim Stillstand, E1 und E2 |
| kurzes Überschreiten und Zurückkehren | Hilfssatz gilt für den ganzen Bereich, nicht nur für Messpunkte |
| Wechsel der maßgeblichen Ecke | alle acht Funktionen werden einzeln abgeschätzt; der Hilfssatz wird nie auf das Maximum selbst angewendet |
| beide Außengrenzen | beide Vorzeichen sind in den acht Funktionen enthalten |
| exakte Berührung von 2,00 m | an jedem Rasterpunkt entscheidet der berechnete Wert, 2,00 m genügt; zur Grenze dieser Aussage siehe unten |

Die Zeile „Frei“ darf mit `U` gerechnet werden: Jede Einzelfunktion ist an den Rändern höchstens `U(a)` beziehungsweise `U(b)`.

#### Reichweite des Nachweises

**Vollständig** ist der Nachweis für die Bahn, die die Simulation tatsächlich berechnet, mit der Zeitauflösung `δ`. Auf diese „berechnete Bewegungstrajektorie“ bezieht sich D28.

**Nicht erreichbar** ist eine fehlerfreie Aussage über die gedachte, unendlich genaue Bahn, wenn deren höchster Wert weniger als `2 · 10⁻¹² m` von 2,00 m entfernt ist. Dort kann die Simulation einen exakten Übertritt auslassen oder einen Abbruch melden, obwohl der exakte Wert um höchstens `5 · 10⁻¹³ m` darunter liegt. Ein Beispiel ist eine Ecke, die 2,00 m genau berührt und sofort umkehrt. Der Grund ist die endliche Genauigkeit der Zahlen. Kleinere Schranken verkleinern diesen Bereich, beseitigen ihn aber nicht. `2 · 10⁻¹² m` ist weniger als der Durchmesser eines Atoms.

Die zugesicherte Rechentoleranz `ε_sim = 10⁻⁹ m` (`product.md`, 6.7) ist damit mit großem Abstand eingehalten.

**Rechnerischer Beleg zusätzlich zum Nachweis:** Eine Vergleichsrechnung des Product Managers mit 40.000 zufälligen Schritten nahe der Grenze fand jeden der Übertritte, die eine Abtastung mit 401 Punkten zeigte. Darunter waren 150 Fälle, in denen `d_max` am Schrittende wieder unter 2,00 m lag. Die Halteposition lag höchstens 2 · 10⁻¹⁴ m über 2,00 m. Nötig waren höchstens rund 1.000 Lageberechnungen in einem Schritt, in den allermeisten Schritten genügen zwei.

#### Annahmen des Verfahrens

- A1: Die Eingabe ist im Schritt gleichbleibend (TV-13).
- A2: Die Straße ist gerade (D9). Für Kurven gilt weder die Messung noch der Nachweis.
- A3: `M` passt zu Maßen und Fahrwerten. Bei Änderungen ist `M` neu zu berechnen.
- A4: Sinus und Kosinus der Laufzeitumgebung sind auf `10⁻¹⁵` genau. Der JavaScript-Standard schreibt keine Genauigkeit vor. Die Annahme ist deshalb für jede unterstützte Umgebung durch Vergleich mit genauen Werten zu prüfen; sie lässt sich nicht allgemein beweisen. Selbst bei hundertfach größerem Fehler bliebe die Summe unter `ρ/2`.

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

**[TV-21]** **[E: TF-06]** In `paused` und `aborted` bleiben alle Fahrzeugwerte eingefroren, auch `speed`. Das Fahrzeug bewegt sich nicht, `speed` nennt das Tempo beim Anhalten. Nach `resume` geht die Fahrt mit diesem Tempo weiter; die Produktspezifikation verlangt, dass der Fortschritt wieder aufgenommen wird.

### 4.8 Prüfstart für QA

Die Winkel und Abstände aus QA-20 und QA-39 lassen sich durch Fahren nicht gezielt genau herstellen. Mit 0° kann ein Fahrzeug die Grenze durch Geradeausfahrt gar nicht erreichen, weil es sich nicht seitwärts bewegt.

**[TV-22]** **[E: TF-08]** QA braucht eindeutige Ausgangsbedingungen. Beim Erzeugen der Simulation kann ein Prüfstart mit `x`, `y`, `θ` und `v` angegeben werden.

- Er ersetzt nur die Lage und das Tempo im ersten Zustand `ready`. Alles andere läuft unverändert, auch die Abbruchprüfung.
- Der erste Neustart führt in den normalen Ausgangszustand nach 4.6.
- Die Oberfläche bietet ihn nicht an.
- Jeder zahlenmäßige Prüfschritt beginnt entweder im Ausgangszustand nach 4.6 oder in einem in Abschnitt 7 genannten Prüfstart.

### 4.9 Ungültige Befehle

Teil von TV-16:

- Ein ungültiger Befehl ändert nichts und löst keine Ausnahme aus.
- Jeder Befehl liefert `{ ok: true }` oder `{ ok: false, error }`.
- `error` ist `invalidState`, wenn der Befehl im aktuellen Zustand nicht möglich ist, und `invalidArgument`, wenn Angaben fehlen, zusätzliche Felder enthalten sind oder der Typ nicht stimmt.
- Eine fehlerhafte `setInput`-Meldung wird ganz verworfen; die vorige Eingabe gilt weiter.
- Nur das Erzeugen der Simulation mit ungültigem Seed oder Prüfstart schlägt mit einem `RangeError` fehl, weil es dann keine Simulation gibt.

## 5. Schnittstelle

Die Oberfläche nutzt ausschließlich `app/simulation/index.mjs` (technischer Rahmen der README, **[E: TF-01]**). Namen und Felder sind Teil von TV-16.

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

### Ausgangsbedingungen für weitere Prüfschritte

Immer `x = 0`, ohne Angabe `y = 0`, `θ = 0`. Eingabe ab dem ersten Schritt.

**QA-20**, je Winkel ein Schritt ohne Eingabe mit `v = 0`; für die rechte Seite `y` und `θ` mit umgekehrtem Vorzeichen:

| `θ` | `y` knapp darunter: kein Abbruch | `y` an der Grenze: Abbruch |
|---:|---:|---:|
| 0 | 6,374 | 6,375 (genau 2,00 m) |
| π/6 (30°) | 5,36722 | 5,36723 |
| π/4 (45°) | 5,04028 | 5,04030 |
| π/2 (90°) | 4,999 | 5 (genau 2,00 m) |

Bei 30° und 45° ist die genaue Grenzlage nicht ohne Rundung darstellbar. Die Werte liegen deshalb knapp auf beiden Seiten.

**Fahrphysik und Lenkung:**

| Prüfschritt | `v` zu Beginn | Eingabe |
|---|---:|---|
| QA-05, QA-08 | 20 und −5 | Bremse; bei QA-08 zusätzlich vorwärts, rückwärts, beide |
| QA-06 | 20 und −5 | vorwärts und rückwärts; getrennt davon links und rechts |
| QA-09, QA-10 | 0 | vorwärts; rückwärts |
| QA-11 | 20 und −5 | keine; danach Bremse |
| QA-33 | 20 und −5 | nur Gegenrichtung |
| QA-34 | 20 | erst vorwärts und rückwärts, nach 60 Schritten nur rückwärts |
| QA-12, QA-13, QA-14 | 0 sowie jedes Tempo der Tabelle in 5.5 der Produktspezifikation, rückwärts negativ | links; rechts |

Für QA-12 bis QA-14 wird `car.yawRate` nach einem Schritt mit der Formel bei dem dann gelieferten `car.speed` verglichen.

## 8. Offene Punkte

- **[TF-05], teilweise offen:** Beantwortet ist der gehaltene Richtungswechsel (`car.md`, 4.3). Offen bleibt: Wirkt eine Taste, die beim Klick auf „Start“, „Fortsetzen“ oder „Neustart“ schon gedrückt ist, sofort (TV-17), oder muss sie neu gedrückt werden?
- **[TF-06], beantwortet:** Das Tempo bleibt bei Pause und Abbruch erhalten.
- **[TF-07], zu bestätigen:** Der Projektinhaber verlangt einen vollständigen Nachweis der 2-Meter-Regel, andernfalls einen Forschungsmeilenstein. Genügt der Nachweis in 4.5, der für die berechnete Bahn vollständig ist?
- **[TF-08], beantwortet:** QA erhält eindeutige Ausgangsbedingungen über den Prüfstart und die Tabellen in Abschnitt 7.
