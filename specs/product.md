# Technische Spezifikation – Übergreifende Grundlagen

**Status: ENTWURF – Version 0.1 – NICHT FREIGEGEBEN**

**Dokument:** `specs/product.md`  
**Geltungsbereich:** DriveSim, Ausbaustufe 1  
**Grundlage:** `specs/product-stufe-1.1.md` (Version 1.1, freigegeben), `docs/decisions.md` (D27 bis D30), README

## 1. Zweck

Dieses Dokument legt die Regeln fest, die für alle technischen Spezifikationen der Ausbaustufe 1 gelten: Einheiten, Koordinaten, Zeit, Zufall, Kennungen und Toleranzen. Was das Produkt leisten muss, steht ausschließlich in `specs/product-stufe-1.1.md`. Bei einem Widerspruch gilt die Produktspezifikation, und der Widerspruch wird gemeldet.

## 2. Kennzeichnung

| Kennzeichnung | Bedeutung |
|---|---|
| **[P: …]** | Freigegebene Produktregel aus `product-stufe-1.1.md`, mit Abschnitt oder Entscheidung. Verbindlich. |
| **[E: TF-nn]** | Antwort des Projektinhabers vom 02.01.2027 auf die genannte Frage. Inhaltlich entschieden; verbindlich für die Umsetzung wird sie mit der Freigabe dieser Datei. |
| **[TV-nn]** | Technischer Vorschlag. Nicht freigegeben, außer ein Zusatz [E: …] sagt etwas anderes. |
| **[TF-nn]** | Offene Frage an den Projektinhaber. |
| **[FOLGERUNG]** | Ergibt sich rechnerisch aus den genannten Regeln und Vorschlägen. |

`TV` und `TF` sind über alle fünf Dateien fortlaufend nummeriert. Jede Nummer wird genau einmal festgelegt; andere Stellen verweisen nur darauf. Wird diese Datei freigegeben, gelten die darin festgelegten `TV` als verbindlich, sofern der Projektinhaber nichts anderes bestimmt.

## 3. Aufteilung der Spezifikationen

| Datei | Inhalt | TV | TF |
|---|---|---|---|
| `specs/product.md` | Einheiten, Koordinaten, Zeit, Zufall, Kennungen, Toleranzen | TV-01 bis TV-08 | TF-01 |
| `specs/road.md` | Fahrbahn, Außengrenzen, `offRoad`, `d_max` | TV-09 bis TV-11 | TF-02 |
| `specs/car.md` | Abmessungen, Ecken, Fahrphysik, Lenkung, Bewegungsbahn | TV-12 bis TV-15 | TF-03, TF-04 |
| `specs/simulation.md` | Zustände, Befehle, Schrittablauf, Abbruch, Zustandsfelder | TV-16 bis TV-22 | TF-05 bis TF-08 (offen: Rest von TF-05) |
| `specs/ui.md` | Eingaben, Darstellung, Meldungen, Anzeigen | TV-23 bis TV-30 | TF-09 bis TF-12 |

## 4. Zuordnung der Produktanforderungen

| Anforderung | Technische Regel |
|---|---|
| P1-001 | road 4.1 |
| P1-002 | road 4.1, 4.2; ui 4.3 |
| P1-003 | car 4.1; simulation 5.2 |
| P1-004 | car 4.3; simulation 5.1; ui 4.1 |
| P1-005 | car 4.3, 4.4 |
| P1-006 | car 4.3, 4.4 |
| P1-007 | car 4.5 |
| P1-008 | road 4.3 |
| P1-009 | simulation 4.3 |
| P1-010 | road 4.4; car 4.6; simulation 4.4, 4.5 |
| P1-011 | ui 4.5 |
| P1-012 | simulation 4.1, 4.2; ui 4.4 |
| P1-013 | simulation 4.6 |
| P1-014 | ui 4.3 |
| P1-015 | ui 4.4 |
| P1-016 | ui 4.6 |
| P1-017 | simulation 5.2; ui 4.7 |
| P1-018 | simulation 4.7; ui 4.2 |
| P1-019 | road 4.2; ui 4.3 |
| P1-020 | ui 4.3, 4.4, 4.8 |
| P1-021 | car 4.3, 4.4 |
| P1-022 | car 4.3, 4.4 |
| P1-023 | car 4.3 |
| P1-024 | ui 4.1 |
| P1-025 | simulation 5; ui 3 |
| P1-026 | product 6.3; ui 4.8 |

## 5. Eingaben, Ausgaben, Fehlerfälle und Zustandsänderungen

Dieses Dokument beschreibt keine eigene Schnittstelle. Eingaben, Ausgaben, Fehlerfälle und Zustandsänderungen stehen in den anderen vier Spezifikationen.

## 6. Querschnittsregeln

Die README verweist für Determinismus, Seed, Zufallsquelle, Einheiten, Zeitangaben und Kennungen auf diesen Abschnitt.

### 6.1 Einheiten und Zahlenformate

**[TV-01]** Innerhalb der Simulation und an ihrer Schnittstelle gelten ausschließlich diese Einheiten:

| Größe | Einheit |
|---|---|
| Länge, Position, Abstand | Meter (m) |
| Zeit | Sekunde (s) |
| Geschwindigkeit | m/s |
| Beschleunigung, Verzögerung | m/s² |
| Winkel | Radiant (rad) |
| Drehrate | rad/s |

Nur die Oberfläche rechnet für die Anzeige um: 1 m/s = 3,6 km/h, 1 rad = 180/π Grad. Diese Umrechnung ist keine Physikberechnung.

**[TV-02]** Alle Werte sind JavaScript-Zahlen mit doppelter Genauigkeit. Die Simulation rundet nicht. Gerundet wird nur für die Anzeige. `NaN`, unendliche Werte und `-0` kommen im ausgegebenen Zustand nicht vor.

### 6.2 Koordinatensystem, Vorzeichen und Winkel

**[TV-03]** Ansicht von oben, rechtwinkliges Koordinatensystem:

| Größe | Festlegung |
|---|---|
| `x` | Längsrichtung der Straße. Positiv in Vorwärtsrichtung des Ausgangszustands. |
| `y` | Querrichtung. `y = 0` ist die Fahrbahnmitte, positiv nach links in Blickrichtung `+x`. |
| `θ` | Ausrichtung des Fahrzeugs gegenüber der `x`-Achse. `θ = 0` heißt parallel zur Straße, Front nach `+x`. |
| Drehsinn | Positiv gegen den Uhrzeigersinn, also nach links. |
| Wertebereich | −π < `θ` ≤ π. Normiert wird am Ende eines Zeitschritts. |
| `v` | Geschwindigkeit entlang der Fahrzeuglängsachse: vorwärts positiv, rückwärts negativ, Stillstand genau 0. |

Hinweis: Die Analyse zu O1-001 nennt die Grenze bei `y = +W/2` rechts. Hier liegt sie links. Die Messregel ist zu beiden Seiten gleich, die Ergebnisse ändern sich dadurch nicht.

### 6.3 Zeitmodell

**[TV-04]** **[E: TF-10]** Die Simulation rechnet mit dem festen Zeitschritt `Δt = 1/60 s`.

- Die Simulationszeit nach `n` vollständigen Schritten ist `t = n · Δt`. Sie wird aus der Schrittzahl berechnet und nicht aufsummiert.
- Ein Zeitpunkt innerhalb eines Schritts heißt `τ`, mit `0 ≤ τ ≤ Δt`.
- Eine Eingabe gilt jeweils für einen ganzen Schritt.
- Die Zeit schreitet nur im Zustand „Läuft“ fort.
- Ergebnisse hängen nur vom Ausgangszustand und von der Eingabe je Schritt ab, nicht von Bildrate, Fenstergröße oder Systemuhr. **[P: 7.2, D11]**

Auswirkung: 1/60 s passt zur üblichen Bildrate. Ein kleinerer Schritt ändert die Regeln nicht, erhöht aber den Rechenaufwand. Die Schranken in `simulation.md`, 4.5 sind bei einer Änderung neu zu berechnen.

### 6.4 Determinismus

**[TV-05]** **[E: TF-01]** Gleiche Version, gleicher Ausgangszustand und gleiche Eingabe je Schritt ergeben in derselben Browser- oder Node.js-Version denselben Zustand. Zwischen Versionen sind kleinste Rundungsunterschiede möglich (README). Die Simulation verwendet weder `Math.random()` noch die Systemuhr.

### 6.5 Zufall und Seed

**[TV-06]** **[E: TF-01]** In Ausbaustufe 1 gibt es keinen Zufall, und es wird kein Zufallsgenerator gebaut. Die Simulation nimmt beim Erzeugen einen Seed an, weil die README das für die Schnittstelle vorsieht.

- Der Seed ist eine ganze Zahl von 0 bis 4294967295; ohne Angabe gilt 0.
- Er steht unverändert im Zustand und hat in Stufe 1 keine Wirkung auf das Ergebnis.
- Verfahren und getrennte Zufallsfolgen werden erst mit der Stufe festgelegt, die Zufall braucht.

### 6.6 Kennungen

**[TV-07]**

- Namen von Zuständen, Befehlen und Feldern sind englisch in `camelCase` und stehen in `simulation.md`. Sichtbare Texte sind deutsch und stehen in `ui.md`.
- Objekte tragen eine unveränderliche Textkennung. Das einzige Fahrzeug der Stufe 1 hat die Kennung `car-1`.
- Die vier Zustände heißen: Bereit = `ready`, Läuft = `running`, Pausiert = `paused`, Abgebrochen = `aborted`.

### 6.7 Toleranzen

**[TV-08]** Es gibt zwei getrennte Toleranzen. Keine von ihnen ändert die Abbruchbedingung `d_max(t) ≥ 2,00 m`. **[P: D30]**

**a) Rechentoleranz der Simulation: `ε_sim = 10⁻⁹ m`.** Sie beschreibt, wie genau das Verfahren in `simulation.md`, 4.5 arbeiten muss:

- Abgebrochen wird nur an einem Punkt der Bewegungsbahn, für den `d_max ≥ 2,00 m` berechnet wurde. Ein Abbruch unter 2,00 m ist unzulässig.
- An der Halteposition gilt `2,00 m ≤ d_max ≤ 2,00 m + ε_sim`. Ausnahme: Ein Prüfstart (`simulation.md`, 4.8) kann schon jenseits von 2,00 m beginnen.
- Ein kurzer Übertritt, dessen höchster Wert 2,00 m um mehr als `ε_sim` übersteigt, muss erkannt werden.

**b) Prüftoleranzen für QA.** Sie gelten nur für den Vergleich eines Ergebnisses mit dem Sollwert:

| Größe | Prüftoleranz | Begründung |
|---|---:|---|
| `d_max` und Position | 10⁻⁶ m | tausendmal größer als `ε_sim`; erfasst Rundung beim Nachrechnen, bleibt aber weit unter dem Überschwinger einer reinen Endprüfung (bis rund 0,34 m) |
| Winkel | 10⁻⁶ rad | wie Position |
| Geschwindigkeit | 10⁻⁶ m/s | wie Position |
| Drehrate | 10⁻⁶ rad/s gegenüber der Formel; 0,05°/s gegenüber den gerundeten Tabellenwerten | Tabelle in 5.5 der Produktspezifikation ist auf 0,1°/s gerundet |
| Zeitpunkt innerhalb eines Schritts | 10⁻⁶ s | bei langsamer Annäherung wirkt sich ein Positionsfehler stärker auf die Zeit aus |

**Prüfregel für 2,00 m:** QA berechnet `d_max` aus den ungerundeten Zustandsfeldern und den Ecken nach `car.md`, 4.2, nie aus gerundeten Anzeigen.

| Nachgerechnetes `d_max` | Erwartung |
|---|---|
| unter 2,00 m − 10⁻⁶ m | nicht abgebrochen |
| von 2,00 m − 10⁻⁶ m bis 2,00 m + 10⁻⁶ m | abgebrochen oder nicht; allein daraus folgt kein Befund |
| über 2,00 m + 10⁻⁶ m | Befund, denn die Simulation hätte vorher anhalten müssen |

Ein abgebrochener Lauf muss im mittleren Bereich liegen. Für die Prüfung „bei genau 2,00 m“ gibt es Ausgangslagen, die ohne Rundungsfehler darstellbar sind (`simulation.md`, 7). Dort gilt der Sollwert ohne Toleranz.

## 7. Akzeptanzkriterien

1. Alle Zustandsfelder verwenden die Einheiten und Vorzeichen aus 6.1 und 6.2. (QA-37, QA-40)
2. Zwei Läufe mit gleicher Eingabe je Schritt liefern denselben Zustand. (QA-38)
3. Unterschiedliche Seeds ändern in Stufe 1 nichts außer dem Seed-Feld. (kein eigener QA-Schritt in der Produktspezifikation)
4. Abbruchprüfungen verwenden die Prüfregel aus 6.7. (QA-20, QA-39)

## 8. Offene Punkte

- **[TF-01], beantwortet:** Der technische Rahmen der README ist für Ausbaustufe 1 verbindlich, und D1 bis D26 werden zusätzlich in `docs/decisions.md` eingetragen. Laut README wird der Rahmen mit dem Eintrag durch den Projektinhaber wirksam. Betroffen sind hier TV-04 bis TV-06 sowie TV-16 (Verbindung über `index.mjs`) und TV-25 (Canvas 2D).
