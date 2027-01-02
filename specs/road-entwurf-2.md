# Technische Spezifikation – Straße

**Status: ENTWURF – Version 0.2 – NICHT FREIGEGEBEN**

**Dokument:** `specs/road-entwurf-2.md`  
**Vorgänger:** `specs/road.md` (Version 0.1), unverändert erhalten  
**Geltungsbereich:** DriveSim, Ausbaustufe 1  
**Grundlage:** `specs/product-stufe-1.1.md` (Version 1.1), 5.1, 5.6, 5.7; `docs/decisions.md`, D27, D31 und D32; Querschnittsregeln in `specs/product-entwurf-2.md`, Abschnitt 6. Kennzeichnungen siehe `specs/product-entwurf-2.md`, Abschnitt 2.

## 1. Zweck

Festlegung der Fahrbahngeometrie, des Zustands `offRoad` und der Abbruchentfernung `d_max`.

## 2. Eingaben

Lage der vier Fahrzeugecken `(x_i, y_i)` nach `car-entwurf-2.md`, 4.2.

## 3. Ausgaben

| Ausgabe | Bedeutung |
|---|---|
| Straßenmaße | Spurbreite, Fahrbahnbreite, Lage der Spuren und Außengrenzen |
| `offRoad` | Verlassen der Fahrbahn, `true` oder `false` |
| `dMax` | Abbruchentfernung in m |

## 4. Regeln

### 4.1 Spuren und Außengrenzen

Drei Spuren, gerader Verlauf, genau zwei Außengrenzen. **[P: 5.1, D4, D9, D22]**

**[TV-09]** **[E: TF-03]** Alle drei Spuren sind gleich breit: 3,50 m. Daraus folgt **[FOLGERUNG]**:

| Element | Lage |
|---|---|
| Fahrbahnbreite `W` | 10,50 m |
| linke Außengrenze | `y = +5,25 m` |
| innere Markierungen | `y = +1,75 m` und `y = −1,75 m` |
| rechte Außengrenze | `y = −5,25 m` |
| Spurmitten links, Mitte, rechts | `y = +3,50 m`, `0 m`, `−3,50 m` |

- Alle Linien haben rechnerisch die Breite null. Die gezeichnete Strichbreite ist Sache von `ui-entwurf-2.md` und hat keinen Einfluss auf die Berechnung.
- **Begründung:** 3,50 m ist eine übliche Spurbreite, das vorgeschlagene Fahrzeug passt hinein, und die Werte sind ohne Rundungsfehler darstellbar.
- **Auswirkung:** Die Spurbreite bestimmt den sichtbaren Platz neben dem Fahrzeug und die Entfernung bis zur Außengrenze.

### 4.2 Endlose Straße

Die Straße hat in Längsrichtung weder Anfang noch Ende; Nachweis durch zwei Fünf-Minuten-Tests. **[P: 5.1, D9, D10]**

**[TV-10]** Die Straße wird nicht aus Abschnitten aufgebaut, sondern als Geometrie beschrieben, die für jedes `x` gleich ist. `x` ist nach oben und unten unbegrenzt und wird nicht zurückgesetzt. `offRoad` und `d_max` hängen nicht von `x` ab.

**Grenze des Verfahrens:** `x` ist eine Zahl mit endlicher Genauigkeit. Nach fünf Minuten bei 72 km/h beträgt `x` höchstens 6.000 m, der Darstellungsfehler liegt dort unter 10⁻¹² m. Auch nach 1.000.000 km bleibt er unter 10⁻⁶ m.

### 4.3 `offRoad`

Maßgeblich ist der größte seitliche Überstand über eine Außengrenze:

```text
s_max = max über die vier Ecken von ( |y_i| − W/2 )
```

| Lage | `offRoad` | Status |
|---|---|---|
| `s_max > 0`: mindestens ein Teil ragt hinaus | `true` | **[P: 5.6, D5]** |
| `s_max < 0`: ganz zwischen den Außengrenzen, keine Berührung | `false` | **[P: 5.6, D5]** |
| `s_max = 0`: exakte Berührung, nichts ragt hinaus | `false` | **[TV-11]** **[E: TF-02]** |

- `offRoad` wird nach jedem Zeitschritt und beim Setzen des Ausgangszustands neu bestimmt.
- Innere Markierungen haben keinen Einfluss. **[P: 5.6, D22]**
- Der Vergleich erfolgt ohne Toleranz.

**Zu TV-11:** `offRoad` gilt erst, wenn das Fahrzeugrechteck tatsächlich hinausragt, also genau dann, wenn `d_max > 0` ist. Bei bloßer Berührung bleibt das Fahrzeug normal dargestellt. Die Produktspezifikation 1.1 lässt diesen Fall in 5.6 ausdrücklich technisch offen, die Antwort füllt diese Lücke. Die Abbruchgrenze nach D30 ist davon unabhängig: Dort genügt das Erreichen von 2,00 m.

### 4.4 Abbruchentfernung `d_max`

Messregel nach D27 **[P: 5.7]**, als Berechnung:

```text
d_i   = max(0, |y_i| − W/2)      für jede der vier Ecken
d_max = max(d_1, d_2, d_3, d_4)
```

- `|y_i| − W/2` ist für eine Ecke außerhalb genau der senkrechte Abstand zur überschrittenen Außengrenze, weil diese parallel zur `x`-Achse verläuft. Eine Ecke kann nicht gleichzeitig jenseits beider Grenzen liegen. **[FOLGERUNG]**
- Dass vier Ecken genügen, ist in der Analyse zu O1-001, 4.2 hergeleitet.
- Die Abbruchbedingung `d_max ≥ 2,00 m` (D30) ist gleichbedeutend mit: Für mindestens eine Ecke gilt `|y_i| ≥ W/2 + 2,00 m`. Mit TV-09 ist das `|y_i| ≥ 7,25 m`. Verglichen wird in dieser Form, weil 7,25 ohne Rundungsfehler darstellbar ist. **[FOLGERUNG]**
- Die Lage jenseits beider Außengrenzen zugleich ist mit den vorgeschlagenen Maßen nicht möglich: Die Fahrzeugdiagonale von rund 4,83 m ist kürzer als die Fahrbahnbreite. Die Formel gilt auch für andere Maße.

Wann geprüft wird, legt `simulation-entwurf-2.md`, 4.5 fest.

## 5. Fehlerfälle

Ungültige Koordinaten können nicht entstehen, weil `simulation-entwurf-2.md` ungültige Eingaben abweist. Die Straßenmaße sind feste Werte und während der Laufzeit nicht änderbar.

## 6. Zustandsänderungen

Keine. Die Regeln berechnen Werte aus der Fahrzeuglage und ändern sie nicht. Das Fahrzeug wird weder zurückgeführt noch korrigiert. **[P: 5.7]**

## 7. Akzeptanzkriterien

Alle Beispiele setzen TV-09 und TV-12 voraus.

1. Drei Spuren, zwei Außengrenzen, Lage nach 4.1. (QA-01)
2. Bei `x = ±6.000 m` liefern gleiche `y` und `θ` dieselben Werte für `offRoad` und `d_max` wie bei `x = 0`. (QA-15, QA-16)
3. Fahrzeug parallel bei `y = 4,50 m`: Überstand 0,125 m, `offRoad = true`. Spiegelbildlich bei `y = −4,50 m`. (QA-17)
4. Fahrzeug parallel bei `y = 1,75 m`: steht auf der inneren Markierung, `offRoad = false`. (QA-17)
5. Fahrzeug parallel bei `y = 4,25 m`: `offRoad = false`. (QA-18)
6. Fahrzeug parallel bei `y = 6,25 m`: vollständig außerhalb, `d_max = 1,875 m`, kein Abbruch. (QA-31)
7. Exakte Berührung, Fahrzeug parallel bei `y = 4,375 m`: `s_max = 0` ohne Rundungsfehler, `offRoad = false`. Bei `y = 4,376 m`: `offRoad = true`. Spiegelbildlich rechts. Die Produktspezifikation hat dafür keinen eigenen Prüfschritt.

## 8. Offene Punkte

Keine offene Frage zu dieser Datei. TV-10 ist ein technischer Vorschlag ohne eigene Entscheidung und wird mit der Freigabe der Datei bestätigt.

- **[TF-02], beantwortet:** `offRoad` gilt erst bei tatsächlichem Herausragen des Fahrzeugrechtecks.
