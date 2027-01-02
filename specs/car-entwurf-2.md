# Technische Spezifikation – Fahrzeug

**Status: ENTWURF – Version 0.2 – NICHT FREIGEGEBEN**

**Dokument:** `specs/car-entwurf-2.md`  
**Vorgänger:** `specs/car.md` (Version 0.1), unverändert erhalten  
**Geltungsbereich:** DriveSim, Ausbaustufe 1  
**Grundlage:** `specs/product-stufe-1.1.md` (Version 1.1), 4.2, 5.2 bis 5.5, 5.7; `docs/decisions.md`, D28, D29 und D32 bis D34; Querschnittsregeln in `specs/product-entwurf-2.md`, Abschnitt 6. Kennzeichnungen siehe `specs/product-entwurf-2.md`, Abschnitt 2.

## 1. Zweck

Festlegung der Fahrzeuggeometrie, der Fahrphysik und der Bewegungsbahn innerhalb eines Zeitschritts.

## 2. Eingaben

- Lage und Geschwindigkeit zu Schrittbeginn: `x`, `y`, `θ`, `v`
- Eingabe für den Schritt, jeweils ja oder nein: vorwärts, rückwärts, links, rechts, bremsen

## 3. Ausgaben

- Bewegungsbahn: Lage `x(τ)`, `y(τ)`, `θ(τ)` und Geschwindigkeit `v(τ)` für jedes `τ` von 0 bis `Δt`
- Lage der vier Ecken für jede dieser Lagen
- Drehrate und Bewegungsrichtung

## 4. Regeln

### 4.1 Abmessungen

Das Fahrzeug ist ein Rechteck und muss vollständig in eine Spur passen. **[P: 5.2, D4, D23]**

**[TV-12]** **[E: TF-03]** Länge `L = 4,50 m`, Breite `B = 1,75 m`.

- **Begründung:** Übliche Größe eines Pkw ohne Spiegel. In der 3,50 m breiten Spur bleiben je Seite 0,875 m. Alle Werte sind ohne Rundungsfehler darstellbar, sodass sich „genau 2,00 m“ exakt prüfen lässt.
- **Auswirkung:** Weil `B` unter 2 m liegt, kann ein parallel stehendes Fahrzeug vollständig neben der Fahrbahn stehen, bevor der Abbruch kommt. Ab 2 m Breite wäre das nicht möglich.

### 4.2 Referenzpunkt und Ecken

`(x, y)` ist der geometrische Mittelpunkt des Rechtecks; das Fahrzeug dreht sich um diesen Punkt. **[P: 5.5, D29]**

Die Ecken ergeben sich daraus **[FOLGERUNG]**, mit `a = ±L/2` (vorne +, hinten −) und `b = ±B/2` (links +, rechts −):

```text
x_i = x + a · cos θ − b · sin θ
y_i = y + a · sin θ + b · cos θ
```

Der Abstand jeder Ecke vom Mittelpunkt ist `R = √(L² + B²) / 2 ≈ 2,41415 m`.

### 4.3 Fahrbefehl und Beschleunigung

Werte und Regeln sind verbindlich: **[P: 4.2, 5.3, 5.4, D2, D3, D15, D16, D21, D24]**. Höchsttempo `V` ist 20 m/s bei Vorwärtsfahrt und 5 m/s bei Rückwärtsfahrt.

Als Ablauf, von oben nach unten; die erste zutreffende Zeile gilt:

| Nr. | Bedingung | Wirkung auf den Betrag von `v` |
|---:|---|---|
| 1 | Bremse aktiv | Abnahme mit 9 m/s² bis 0, danach 0 |
| 2 | vorwärts und rückwärts beide aktiv oder beide nicht aktiv | Abnahme mit 1 m/s² bis 0, danach 0 |
| 3 | genau eine Richtung aktiv und das Fahrzeug bewegt sich in die andere | Abnahme mit 9 m/s² bis 0, danach weiter mit Zeile 4 |
| 4 | genau eine Richtung aktiv, aus dem Stillstand oder in Bewegungsrichtung | Zunahme mit 5 m/s² bis `V`, danach `V` |

Bleibt die Gegenrichtung gedrückt, beginnt die Beschleunigung in die neue Richtung nach vollständigem Abbremsen ohne erneuten Tastendruck. **[P: 5.4]** **[E: TF-05]**

### 4.4 Wechsel innerhalb eines Zeitschritts

**[TV-13]** Die Eingabe ist während eines Schritts gleichbleibend. Erreicht das Fahrzeug innerhalb des Schritts den Stillstand oder das Höchsttempo, wird der Schritt an diesem Zeitpunkt in Abschnitte geteilt:

- Bremsen und Ausrollen: Stillstand nach `τ_s = |v| / Verzögerung`.
- Beschleunigen: Höchsttempo nach `τ_V = (V − |v|) / 5 m/s²`.
- Ab diesem Zeitpunkt gilt der nächste Zustand aus 4.3 für die restliche Zeit des Schritts. Beim Richtungswechsel beginnt die Beschleunigung in die neue Richtung also noch im selben Schritt.
- Am Ende eines solchen Abschnitts wird `v` genau auf 0 beziehungsweise genau auf `+V` oder `−V` der Bewegungsrichtung gesetzt. Dadurch gibt es weder Restgeschwindigkeit noch Überschreiten des Höchsttempos.

In jedem Abschnitt ändert sich `v` gleichmäßig. Zusätzlich wird ein Abschnitt geteilt, wenn `|v|` darin 40 % von `V` überschreitet oder unterschreitet, weil dort die Formel der Lenkfunktion wechselt.

**Auswirkung:** Zeiten und Strecken stimmen mit den Vergleichswerten in 5.3 der Produktspezifikation überein, ohne Fehler durch die Schrittlänge. Die Alternative, den Wechsel erst im nächsten Schritt wirken zu lassen, verzögert ihn um bis zu 1/60 s.

### 4.5 Lenkung

Lenkfunktion `f(r)` mit `r = |v| / V` und die Höchstdrehrate 45°/s sind verbindlich: **[P: 5.5, D13, D20, D25, D26]**. In Radiant ist `ω_max = π/4 rad/s`.

Mit der Lenkeingabe `ℓ` (links allein +1, rechts allein −1, sonst 0) und `sgn(v)` als Vorzeichen der Geschwindigkeit gilt:

```text
Drehrate  θ'(τ) = ℓ · sgn(v) · ω_max · f(|v(τ)| / V)
```

- Im Stillstand ist die Drehrate 0. **[P: 5.5, Punkt 1]**
- `V` richtet sich nach der tatsächlichen Bewegungsrichtung, auch während des Abbremsens beim Richtungswechsel. **[P: 5.4]**

**[TV-14]** **[E: TF-04]** Die Rückwärtslenkung ist relativ zur Fahrtrichtung zu verstehen. „Eine Linkseingabe führt zur Kurvenbewegung nach rechts“ (Produktspezifikation 5.5, Punkt 3) heißt: In Fahrtrichtung gesehen, also mit Blick nach hinten, fährt das Fahrzeug eine Rechtskurve. Es dreht sich dabei im Uhrzeigersinn. Das entspricht einem echten Auto mit nach links eingeschlagenen Rädern.

| Bewegung | links | rechts |
|---|---|---|
| vorwärts | `θ` nimmt zu (gegen den Uhrzeigersinn) | `θ` nimmt ab |
| rückwärts | `θ` nimmt ab (im Uhrzeigersinn) | `θ` nimmt zu |

**Sichtbare Folge:** Fährt das Fahrzeug parallel zur Straße rückwärts und lenkt links, dreht sich die Front nach rechts und das Heck nach links. Von oben gesehen verlagert es sich dabei zur linken Straßenseite; mit Blick in Fahrtrichtung ist das rechts. Die umgekehrte Lesart, Linkseingabe gleich Linkskurve in Fahrtrichtung, widerspräche der freigegebenen Produktspezifikation.

### 4.6 Bewegungsbahn innerhalb eines Zeitschritts

Der Mittelpunkt bewegt sich immer entlang der Fahrzeuglängsachse. **[P: 5.5, D29]** Damit ist die Bahn für veränderliche Geschwindigkeit und Drehrate festgelegt **[FOLGERUNG]**:

```text
x'(τ) = v(τ) · cos θ(τ)
y'(τ) = v(τ) · sin θ(τ)
θ'(τ) = Drehrate nach 4.5
```

Für `x` und `y` gibt es bei veränderlicher Drehrate keine einfache geschlossene Formel.

**[TV-15]** Berechnung je Abschnitt, mit `σ` als Zeit seit Abschnittsbeginn und `v(σ) = v_0 + a · σ`:

1. **Ausrichtung, exakt.** `f` ist innerhalb eines Abschnitts ein Polynom höchstens dritten Grades in `σ`. Die Gauß-Formel mit zwei Stützstellen ist dafür ohne Verfahrensfehler:

   ```text
   θ(σ) = θ_0 + ℓ · sgn(v) · ω_max · (σ/2) · [ f(r(σ·(1−1/√3)/2)) + f(r(σ·(1+1/√3)/2)) ]
   ```

2. **Position, mit vier Stützstellen.** Gauß-Formel mit Stützstellen `z_k` und Gewichten `w_k`, `σ_k = σ · (1 + z_k) / 2`:

   ```text
   x(σ) = x_0 + (σ/2) · Σ w_k · v(σ_k) · cos θ(σ_k)
   y(σ) = y_0 + (σ/2) · Σ w_k · v(σ_k) · sin θ(σ_k)
   ```

   | `z_k` | `w_k` |
   |---:|---:|
   | ±0,8611363115940526 | 0,3478548451374538 |
   | ±0,3399810435848563 | 0,6521451548625461 |

3. Die Endlage eines Abschnitts ist die Anfangslage des nächsten.

**Eine Bahn für alles:** Endlage des Schritts, Grenzprüfung und Halteposition werden mit derselben Berechnung bestimmt. Eine vereinfachte Bahn nur für die Grenzprüfung ist unzulässig. Ebenso unzulässig ist es, zwischen Anfangs- und Endlage geradlinig zu interpolieren.

**Genauigkeit, mit Herleitung:** Die Gauß-Formel mit vier Stützstellen hat auf einem Abschnitt der Länge `h` höchstens den Fehler

```text
h⁹ · (4!)⁴ / (9 · (8!)³) · max|g⁽⁸⁾| ≈ 5,7 · 10⁻¹⁰ · h⁹ · max|g⁽⁸⁾|      mit g = v · sin θ oder g = v · cos θ
```

`v` ist in einem Abschnitt linear und `θ` ein Polynom, `g` lässt sich also auf komplexe Zeiten fortsetzen. Im Abstand von 0,2 s um jeden Punkt des Abschnitts gilt: `|v| ≤ 22`, `|θ'| ≤ 9,6`, damit `|Im θ| ≤ 1,92` und `|sin θ|, |cos θ| ≤ 3,5`, also `|g| ≤ 77`. Nach der Abschätzung von Cauchy folgt `max|g⁽⁸⁾| ≤ 8! · 77 / 0,2⁸ ≤ 1,3 · 10¹²`. Mit `h ≤ 1/60 s` ist der Fehler je Schritt kleiner als `10⁻¹³ m`. Ein Schritt mit mehreren Abschnitten hat keinen größeren Fehler, weil die Summe der `h⁹` höchstens `Δt⁹` ist.

Eine Vergleichsrechnung mit 1.000 zufälligen Schritten bestätigt das: Die größte Abweichung von derselben Rechnung mit 64-facher Unterteilung war 4 · 10⁻¹⁵ m.

### 4.7 Eigenschaften der Bahn für die Grenzprüfung

`simulation-entwurf-2.md`, 4.5 stützt sich auf zwei Eigenschaften. Sie sind mathematisch hergeleitet, setzen die Maße und Fahrwerte dieser Datei voraus und gelten für den gesamten Schritt, auch über Abschnittsgrenzen hinweg. **[FOLGERUNG]**

**E1 – Keine Sprünge in der Eckengeschwindigkeit.** `v(τ)` ist stetig. Die Drehrate ist ebenfalls stetig, denn die Eingabe ist im Schritt fest, `f` hat bei 40 % keinen Sprung, und beim Wechsel der Bewegungsrichtung ist `f(0) = 0`. Damit ändert sich auch die seitliche Geschwindigkeit `y_i'(τ)` jeder Ecke stetig.

**E2 – Begrenzte seitliche Eckenbeschleunigung.** Außerhalb der endlich vielen Abschnittsgrenzen gilt für jede Ecke:

```text
|y_i''| ≤ |v'| + |v| · |θ'| + R · ( |θ''| + θ'² )
```

Mit `|v'| ≤ 9`, `|f| ≤ 1`, `|f'| ≤ 5` und `|θ''| ≤ ω_max · 5 · |v'| / V`:

| Bewegung | obere Schranke |
|---|---:|
| vorwärts (`V = 20`) | 9 + 15,71 + 2,41415 · (1,768 + 0,617) ≈ 30,5 m/s² |
| rückwärts (`V = 5`) | 9 + 3,93 + 2,41415 · (7,069 + 0,617) ≈ 31,5 m/s² |

Aufgerundet gilt für beide Richtungen `M = 32 m/s²`. Bei geänderten Maßen oder Fahrwerten ist `M` neu zu berechnen.

Der Mittelpunkt bewegt sich höchstens mit 20 m/s, eine Ecke höchstens mit `20 + R · ω_max ≈ 21,9 m/s`.

## 5. Fehlerfälle

Ungültige Eingaben weist `simulation-entwurf-2.md` ab. Teilungen durch null kommen nicht vor: `V` und alle Verzögerungen sind feste Werte größer null, und Abschnitte der Länge null werden übersprungen.

## 6. Zustandsänderungen

Ein Schritt ändert nur `x`, `y`, `θ`, `v` und die daraus abgeleiteten Werte. Abmessungen und Fahrwerte ändern sich zur Laufzeit nicht.

## 7. Akzeptanzkriterien

Vergleich mit den Prüftoleranzen aus `product-entwurf-2.md`, 6.7.

1. Aus dem Stillstand vorwärts: nach 60 Schritten 5 m/s, nach 240 Schritten 20 m/s, danach gleichbleibend. Rückwärts: nach 60 Schritten −5 m/s, danach gleichbleibend. (QA-02, QA-03, QA-09, QA-10)
2. Bremsen aus 20 m/s: nach 60 Schritten 11 m/s, Stillstand nach 20/9 s und rund 22,22 m. (QA-05, QA-08)
3. Ausrollen aus 20 m/s: Stillstand nach 20 s und 200 m; aus −5 m/s nach 5 s und 12,5 m. (QA-02, QA-03, QA-06, QA-11)
4. Richtungswechsel aus 0,09 m/s vorwärts bei allein rückwärts: Stillstand nach 0,01 s, am Ende des Schritts `v = −5 · (1/60 − 0,01) ≈ −0,033333 m/s`. (QA-33)
5. Vorwärts und rückwärts zugleich: Abnahme mit 1 m/s²; nach Loslassen von vorwärts Richtungswechsel mit 9 m/s². (QA-06, QA-34)
6. Drehrate nach der Formel bei allen Tempi der Tabelle in 5.5 der Produktspezifikation, vorwärts und rückwärts; im Stillstand 0. (QA-04, QA-12, QA-14)
7. Drehsinn nach der Tabelle in 4.5. (QA-07, QA-13)
8. Die aus `x`, `y`, `θ` berechneten Ecken haben während der Fahrt immer den Abstand `R` vom Mittelpunkt, und der Mittelpunkt folgt der Bahn aus 4.6. (QA-40)

## 8. Offene Punkte

Keine offene Frage zu dieser Datei. TV-13 und TV-15 sind technische Vorschläge ohne eigene Entscheidung und werden mit der Freigabe der Datei bestätigt.

- **[TF-03], beantwortet:** Die Maße aus TV-12 und die Spurbreite aus TV-09 werden wie vom Product Manager vorgeschlagen verwendet.
- **[TF-04], beantwortet:** Die Rückwärtslenkung gilt relativ zur Fahrtrichtung, umgesetzt in TV-14.
