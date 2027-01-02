# Technische Spezifikation – Übergreifende Grundlagen

**Status: ENTWURF – Version 0.4.1 – NICHT FREIGEGEBEN**

**Dokument:** `specs/product-entwurf-4.md`  
**Vorgänger:** `specs/product-entwurf-3.md` (Version 0.3), unverändert erhalten  
**Geltungsbereich:** DriveSim, Ausbaustufe 1  
**Grundlage:** `specs/product-stufe-1.1.md` (Version 1.1, freigegeben), `docs/decisions.md` (D1 bis D44), README

## Korrekturen in Version 0.4.1

Grundlage: Arbeitsauftrag des Projektinhabers vom 02.01.2027, „Letzte Korrekturen“.

| Stelle | Korrektur |
|---|---|
| 2 | Kennzeichnung für die Entscheidung zur Toleranz ergänzt |
| 3 | Hinweis zur Übertragung nach `docs/decisions.md` aktualisiert |
| 6.7 | zulässige vorzeitige Auslösung und Genauigkeitsprüfung ergänzt |
| 9.1 | Ablauf der Genauigkeitsprüfung ergänzt |
| 9.2, QA-26 und QA-27 | Prüfgrößen unterhalb von 1280 × 720 entfernt |
| 9.2, QA-35 | Fensterfläche 1280 × 720, gleiche Messweise wie QA-26 |
| 9.2, QA-39 | Prüfungen der Fehlergrenze und der Genauigkeit von Sinus und Kosinus ergänzt |

## Änderungen von Version 0.3 zu 0.4

Nur die Nummern der Fragen (TF) und die Verweise wurden angepasst. Regeln, Vorschläge, Werte und QA-Fälle sind inhaltlich unverändert. Die inhaltlichen Änderungen von Version 0.2 zu 0.3 stehen in der Vorgängerdatei.

| Stelle | Änderung |
|---|---|
| 2, 8 | Nummern und Eintragungsstand der Fragen |
| 3 | Nummern in der Dateitabelle, neue Gegenüberstellung der früheren und jetzigen Nummern |
| 9.1 | gehaltene Tasten: TF-13 statt TF-05; Prüfstart: TF-14 statt TF-13 |
| 9.2, QA-31 und QA-38 | TF-14 statt TF-13 |
| 9.2, QA-35 | TF-15 statt TF-14 |
| Verweise | auf die aktuellen Fassungen umgestellt |

## 1. Zweck

Dieses Dokument legt die Regeln fest, die für alle technischen Spezifikationen der Ausbaustufe 1 gelten: Einheiten, Koordinaten, Zeit, Zufall, Kennungen und Toleranzen. Was das Produkt leisten muss, steht ausschließlich in `specs/product-stufe-1.1.md`. Bei einem Widerspruch gilt die Produktspezifikation, und der Widerspruch wird gemeldet.

## 2. Kennzeichnung

| Kennzeichnung | Bedeutung |
|---|---|
| **[P: …]** | Freigegebene Produktregel aus `product-stufe-1.1.md`, mit Abschnitt oder Entscheidung. Verbindlich. |
| **[E: TF-nn]** | Antwort des Projektinhabers vom 02.01.2027 auf die genannte Frage. Eingetragen als D31 bis D44 in `docs/decisions.md`, TF-01 im Abschnitt „Technischer Rahmen“. Die technische Ausarbeitung dazu wird erst mit der Freigabe dieser Datei verbindlich. |
| **[E: Toleranz]** | Entscheidung des Projektinhabers im Arbeitsauftrag vom 02.01.2027, „Letzte Korrekturen“, Abschnitt 5: Eine vorzeitige Abbruchauslösung innerhalb der hergeleiteten Fehlergrenze wird akzeptiert. Sie hat keine eigene Nummer in `docs/decisions.md`. |
| **[TV-nn]** | Technischer Vorschlag. Nicht freigegeben, außer ein Zusatz [E: …] sagt etwas anderes. |
| **[TF-nn]** | Offene Frage an den Projektinhaber. |
| **[FOLGERUNG]** | Ergibt sich rechnerisch aus den genannten Regeln und Vorschlägen. |

`TV` und `TF` sind über alle fünf Dateien fortlaufend nummeriert. Jede Nummer wird genau einmal festgelegt; andere Stellen verweisen nur darauf. Wird diese Datei freigegeben, gelten die darin festgelegten `TV` als verbindlich, sofern der Projektinhaber nichts anderes bestimmt.

## 3. Aufteilung der Spezifikationen

| Datei | Inhalt | TV | TF |
|---|---|---|---|
| `specs/product-entwurf-4.md` | Einheiten, Koordinaten, Zeit, Zufall, Kennungen, Toleranzen, QA-Matrix | TV-01 bis TV-08, TV-31 | TF-01 |
| `specs/road-entwurf-2.md` | Fahrbahn, Außengrenzen, `offRoad`, `d_max` | TV-09 bis TV-11 | TF-02 |
| `specs/car-entwurf-2.md` | Abmessungen, Ecken, Fahrphysik, Lenkung, Bewegungsbahn | TV-12 bis TV-15 | TF-03, TF-04 |
| `specs/simulation-entwurf-4.md` | Zustände, Befehle, Schrittablauf, Abbruch, Zustandsfelder | TV-16 bis TV-22 | TF-05 bis TF-08, TF-13 |
| `specs/ui-entwurf-4.md` | Eingaben, Darstellung, Meldungen, Anzeigen | TV-23 bis TV-30 | TF-09 bis TF-12, TF-14 bis TF-16 |

`road-entwurf-2.md` und `car-entwurf-2.md` sind von den Entscheidungen zu TF-14 bis TF-16 nicht betroffen und gelten in Version 0.2 weiter. Nennen sie `product-entwurf-2.md`, `simulation-entwurf-2.md` oder `ui-entwurf-2.md`, ist die Fassung `-entwurf-4.md` gemeint. Die Abschnittsnummern sind gleich.

**Nummern der Fragen:** TF-13 bis TF-16 folgen der Zuordnung des Projektinhabers vom 02.01.2027. In älteren Entwürfen und Berichten stehen noch die früheren Nummern. In `docs/decisions.md` ist die neue Zuordnung eingetragen.

| Sachverhalt | Entscheidung | früher | jetzt |
|---|---|---|---|
| Gehaltene Tasten beim Start und Fortsetzen | D41 | TF-05, zweiter Teil | TF-13 |
| Prüfstart und schrittgenaue Eingaben nur an der Simulation | D42 | TF-13 | TF-14 |
| Sichtbarkeitskriterium für QA-35 | D43 | TF-14 | TF-15 |
| Hinterlegung bei gerundet 0 km/h | D44 | TF-15 | TF-16 |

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

Auswirkung: 1/60 s passt zur üblichen Bildrate. Ein kleinerer Schritt ändert die Regeln nicht, erhöht aber den Rechenaufwand. Die Schranken in `simulation-entwurf-4.md`, 4.5 sind bei einer Änderung neu zu berechnen.

### 6.4 Determinismus

**[TV-05]** **[E: TF-01]** Gleiche Version, gleicher Ausgangszustand und gleiche Eingabe je Schritt ergeben in derselben Browser- oder Node.js-Version denselben Zustand. Zwischen Versionen sind kleinste Rundungsunterschiede möglich (README). Die Simulation verwendet weder `Math.random()` noch die Systemuhr.

### 6.5 Zufall und Seed

**[TV-06]** **[E: TF-01]** In Ausbaustufe 1 gibt es keinen Zufall, und es wird kein Zufallsgenerator gebaut. Die Simulation nimmt beim Erzeugen einen Seed an, weil die README das für die Schnittstelle vorsieht.

- Der Seed ist eine ganze Zahl von 0 bis 4294967295; ohne Angabe gilt 0.
- Er steht unverändert im Zustand und hat in Stufe 1 keine Wirkung auf das Ergebnis.
- Verfahren und getrennte Zufallsfolgen werden erst mit der Stufe festgelegt, die Zufall braucht.

### 6.6 Kennungen

**[TV-07]**

- Namen von Zuständen, Befehlen und Feldern sind englisch in `camelCase` und stehen in `simulation-entwurf-4.md`. Sichtbare Texte sind deutsch und stehen in `ui-entwurf-4.md`.
- Objekte tragen eine unveränderliche Textkennung. Das einzige Fahrzeug der Stufe 1 hat die Kennung `car-1`.
- Die vier Zustände heißen: Bereit = `ready`, Läuft = `running`, Pausiert = `paused`, Abgebrochen = `aborted`.

### 6.7 Toleranzen

**[TV-08]** Es gibt zwei getrennte Toleranzen. Keine von ihnen ändert die Abbruchbedingung `d_max(t) ≥ 2,00 m`. **[P: D30]**

**a) Rechentoleranz der Simulation: `ε_sim = 10⁻⁹ m`.** Sie beschreibt, wie genau das Verfahren in `simulation-entwurf-4.md`, 4.5 arbeiten muss:

- Abgebrochen wird nur an einem Punkt der Bewegungsbahn, für den `d_max ≥ 2,00 m` berechnet wurde. Liegt der berechnete Wert darunter, ist ein Abbruch unzulässig.
- Der exakte Wert darf an diesem Punkt wegen Rechenfehlern höchstens `5 · 10⁻¹³ m` unter 2,00 m liegen. Diese vorzeitige Auslösung ist eine akzeptierte technische Einschränkung der Umsetzung, keine Änderung von D30. **[E: Toleranz]** Herleitung und Bedingungen stehen in `simulation-entwurf-4.md`, 4.5, Punkt 9.
- An der Halteposition gilt `2,00 m ≤ d_max ≤ 2,00 m + ε_sim`. Ausnahme: Ein Prüfstart (`simulation-entwurf-4.md`, 4.8) kann schon jenseits von 2,00 m beginnen.
- Ein kurzer Übertritt, dessen höchster Wert 2,00 m um mehr als `ε_sim` übersteigt, muss erkannt werden.
- Für niedrigere Übertritte und für eine exakte Berührung zwischen zwei Prüfzeitpunkten wird nichts zugesichert. Das vorgeschlagene Verfahren erreicht tatsächlich `2 · 10⁻¹² m`; Herleitung und Grenzen stehen in `simulation-entwurf-4.md`, 4.5.

**b) Prüftoleranzen für QA.** Sie gelten nur für den Vergleich eines Ergebnisses mit dem Sollwert:

| Größe | Prüftoleranz | Begründung |
|---|---:|---|
| `d_max` und Position | 10⁻⁶ m | tausendmal größer als `ε_sim`; erfasst Rundung beim Nachrechnen, bleibt aber weit unter dem Überschwinger einer reinen Endprüfung (bis rund 0,34 m) |
| Winkel | 10⁻⁶ rad | wie Position |
| Geschwindigkeit | 10⁻⁶ m/s | wie Position |
| Drehrate | 10⁻⁶ rad/s gegenüber der Formel; 0,05°/s gegenüber den gerundeten Tabellenwerten | Tabelle in 5.5 der Produktspezifikation ist auf 0,1°/s gerundet |
| Zeitpunkt innerhalb eines Schritts | 10⁻⁶ s | bei langsamer Annäherung wirkt sich ein Positionsfehler stärker auf die Zeit aus |

**Genauigkeitsprüfung:** Die Grenze von `5 · 10⁻¹³ m` wird nicht mit den Prüftoleranzen aus b) geprüft, sondern in QA-39 mit einer Vergleichsrechnung von mindestens 30 Dezimalstellen.

**Prüfregel für 2,00 m:** QA berechnet `d_max` aus den ungerundeten Zustandsfeldern und den Ecken nach `car-entwurf-2.md`, 4.2, nie aus gerundeten Anzeigen.

| Nachgerechnetes `d_max` | Erwartung |
|---|---|
| unter 2,00 m − 10⁻⁶ m | nicht abgebrochen |
| von 2,00 m − 10⁻⁶ m bis 2,00 m + 10⁻⁶ m | abgebrochen oder nicht; allein daraus folgt kein Befund |
| über 2,00 m + 10⁻⁶ m | Befund, denn die Simulation hätte vorher anhalten müssen |

Ein abgebrochener Lauf muss im mittleren Bereich liegen. Für die Prüfung „bei genau 2,00 m“ gibt es Ausgangslagen, die ohne Rundungsfehler darstellbar sind (QA-20 in Abschnitt 9 sowie F7 und F10 in `simulation-entwurf-4.md`, 7). Dort gilt der Sollwert ohne Toleranz.

## 7. Akzeptanzkriterien

1. Alle Zustandsfelder verwenden die Einheiten und Vorzeichen aus 6.1 und 6.2. (QA-37, QA-40)
2. Zwei Läufe mit gleicher Eingabe je Schritt liefern denselben Zustand. (QA-38)
3. Unterschiedliche Seeds ändern in Stufe 1 nichts außer dem Seed-Feld. (kein eigener QA-Schritt in der Produktspezifikation)
4. Abbruchprüfungen verwenden die Prüfregel aus 6.7. (QA-20, QA-39)
5. Jeder QA-Fall wird nach Abschnitt 9 ausgeführt und bewertet. (QA-01 bis QA-40)

## 8. Offene Punkte

- **[TF-01], beantwortet:** Der technische Rahmen der README ist für Ausbaustufe 1 verbindlich, und D1 bis D26 stehen zusätzlich in `docs/decisions.md`. Beides ist seit dem 02.01.2027 dort eingetragen. Betroffen sind hier TV-04 bis TV-06 sowie TV-16 (Verbindung über `index.mjs`) und TV-25 (Canvas 2D).
- **[TF-14] bis [TF-16], beantwortet:** Der Projektinhaber hat sie am 02.01.2027 entschieden. Inhalt und Umsetzung stehen in `ui-entwurf-4.md`, Abschnitt 8. Eingetragen sind sie als D42 bis D44. TF-13 (gehaltene Tasten beim Start, D41) steht in `simulation-entwurf-4.md`, Abschnitt 8.
- **Dateinamen:** Die README nennt für Querschnittsregeln `specs/product.md`, Abschnitt 6. Ob nach einer Freigabe die neuen Dateinamen gelten oder die Dateien umbenannt werden, legt der Projektinhaber fest.

## 9. QA-Matrix

Dieser Abschnitt legt für QA-01 bis QA-40 fest, womit ein Prüfschritt beginnt, was getan wird und wann er bestanden ist. Inhalt und Nummern der Prüfschritte stammen aus der Produktspezifikation, 8.2 **[P: 8.2]**, die bei einem Widerspruch gilt.

**[TV-31]** Ausgangslagen, Abläufe, Sollwerte und Bestehenskriterien dieses Abschnitts sind ein Vorschlag des Product Managers im Rahmen von **[E: TF-08]**. Sie setzen die übrigen technischen Vorschläge voraus, besonders die Maße (TV-09, TV-12), den Zeitschritt (TV-04), den Prüfstart (TV-22) und den Lesezugriff (TV-30). Ändert sich einer davon, sind die Sollwerte neu zu berechnen.

### 9.1 Gemeinsame Regeln

- **Prüfebene S (Simulation):** Der Test ruft `app/simulation/index.mjs` direkt auf, ohne Oberfläche, und zählt jeden Schritt einzeln. Hier werden alle genauen Zahlenwerte geprüft.
- **Prüfebene B (Browser):** Der Test bedient die Oberfläche mit Tastatur und Maus und liest `drivesim.getState()`. Zeitangaben mit „etwa“ müssen nicht genau getroffen werden, weil das Bestehenskriterium vom abgelesenen Zustand ausgeht.
- **A0** ist der normale Ausgangszustand aus `simulation-entwurf-4.md`, 4.6: `x = 0`, `y = 0`, `θ = 0`, `v = 0`, `t = 0`, `ready`. In B wird er durch Öffnen der Anwendung oder „Neustart“ mit losgelassenen Tasten hergestellt.
- Andere Ausgangslagen werden nur in S mit dem **Prüfstart** aus `simulation-entwurf-4.md`, 4.8 hergestellt. Er ist die technische Test-Schnittstelle dafür. Der Browser bietet weder einen Prüfstart noch schrittgenaue Eingaben. **[E: TF-14]** Jeder Lauf und jede Variante beginnt mit einer neuen Simulation.
- `ready` als Simulationszustand heißt: Der Zustand gilt vor dem ersten Befehl der Durchführung. In S folgt auf jeden Prüfstart zuerst `start`, auch wenn es nicht eigens genannt ist.
- „n Schritte `forward`“ heißt: `setInput` mit `forward = true` und allen anderen Feldern `false`, dann n-mal `step`. „Ohne Eingabe“ heißt: alle fünf Felder `false`.
- Längen stehen in m, Winkel in rad, Tempo in m/s, sofern nichts anderes angegeben ist. Sollwerte sind auf sechs Nachkommastellen gerundet; verglichen wird mit 6.7.
- **Genauigkeitsprüfung:** Ausgangslage und Tempo zu Beginn des letzten Schritts und `τ*` als exakte Zahlen übernehmen. Aus ihnen die Bahn nach `car-entwurf-2.md`, 4.3 bis 4.6 mit mindestens 30 Dezimalstellen neu berechnen, die Position mit einer Quadratur, deren eigener Fehler unter `10⁻²⁰ m` liegt. Daraus `d_max` bei `τ*` bestimmen. Weil ein Lauf hier aus einem einzigen Schritt besteht, ist `τ* = abort.time`.
- **Abbruchfahrt links:** in A0 W und A drücken und halten, dann „Start“ klicken. Gehaltene Tasten wirken ab dem ersten Schritt **[E: TF-13]**, deshalb ist das Ergebnis auch im Browser genau festgelegt: Abbruch links nach 113 vollen Schritten und 10,267508 ms, `t = 1,893601 s`, `x = 7,045421`, `y = 4,857433`, `θ = 1,066084`, `v = 9,468004`. `offRoad` ist ab dem Ende von Schritt 99 `true`. Mit W und D entsteht das Spiegelbild, **Abbruchfahrt rechts**.
- „Nicht relevant“ steht, wo eine Angabe das Ergebnis nicht beeinflusst.

**Einordnung der Fälle**

| Einstufung | Bedeutung |
|---|---|
| vollständig spezifiziert | Ausgangslage, Ablauf, Sollwert und Bestehenskriterium sind eindeutig; es fehlt keine Entscheidung |
| teilweise spezifiziert | Ein Teil ist ausführbar und entscheidbar; für einen benannten Teil fehlt eine Festlegung |
| offen | Der Fall ist ohne weitere Festlegung nicht ausführbar |

„Vollständig spezifiziert“ heißt nicht „freigegeben“ oder „bestanden“. Für alle Fälle fehlen noch die Freigabe dieser Dateien und eine lauffähige Anwendung.

### 9.2 Die 40 Prüffälle

#### QA-01 – Straße und Fahrzeug

| Information | Angabe |
|---|---|
| QA-ID | QA-01 |
| Zugehörige Anforderung | P1-001, P1-002, P1-003; road 4.1, car 4.1 |
| Testziel | Die Fahransicht zeigt die richtige Straße und genau ein Fahrzeug. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. Anwendung öffnen, nichts eingeben. 2. Ansicht betrachten und `drivesim.getState()` lesen. |
| Erwartetes Ergebnis | Gerade Straße mit drei Spuren, zwei durchgezogenen Außengrenzen und zwei gestrichelten Markierungen. Ein Fahrzeug steht mittig in der mittleren Spur. |
| Bestehenskriterium | Bestanden, wenn genau 3 Spuren und genau 1 Fahrzeug zu sehen sind, `road.laneCount = 3`, `road.laneWidth = 3,5` und `road.width = 10,5` gelten und die Straße keine Krümmung zeigt. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-02 – Vorwärtsfahrt mit W und ↑

| Information | Angabe |
|---|---|
| QA-ID | QA-02 |
| Zugehörige Anforderung | P1-004, P1-021; car 4.3, ui 4.1 |
| Testziel | W und ↑ lösen Vorwärtsfahrt aus; Loslassen beendet den Befehl. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. S: `start`, 60 Schritte `forward`, danach 301 Schritte ohne Eingabe. 2. B: „Start“, W etwa 2 s halten, loslassen, bis zum Stillstand warten. `drivesim.getState()` beim Halten und nach dem Loslassen lesen. 3. B: „Neustart“ und denselben Ablauf mit ↑. |
| Erwartetes Ergebnis | S: nach 60 Schritten `v = 5`, `x = 2,5`; nach insgesamt 120 Schritten `v = 4`, `x = 7`; nach 361 Schritten `v = 0`, `x = 15`. B: Vorwärtsfahrt, danach Ausrollen bis 0 km/h. |
| Bestehenskriterium | Bestanden, wenn die S-Werte innerhalb der Prüftoleranzen aus 6.7 stimmen und `v` nach 361 Schritten genau 0 ist, und wenn in B bei beiden Tasten `input.forward` beim Halten `true` und danach `false` ist und das Fahrzeug ausrollt. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

#### QA-03 – Rückwärtsfahrt mit S und ↓

| Information | Angabe |
|---|---|
| QA-ID | QA-03 |
| Zugehörige Anforderung | P1-004, P1-021; car 4.3, ui 4.1 |
| Testziel | S und ↓ lösen Rückwärtsfahrt aus; Loslassen beendet den Befehl. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. S: `start`, 60 Schritte `backward`, danach 301 Schritte ohne Eingabe. 2. B: „Start“, S etwa 2 s halten, loslassen, bis zum Stillstand warten. `drivesim.getState()` beim Halten und nach dem Loslassen lesen. 3. B: „Neustart“ und denselben Ablauf mit ↓. |
| Erwartetes Ergebnis | S: nach 60 Schritten `v = −5`, `x = −2,5`; nach insgesamt 120 Schritten `v = −4`, `x = −7`; nach 361 Schritten `v = 0`, `x = −15`. B: Rückwärtsfahrt, danach Ausrollen bis 0 km/h. |
| Bestehenskriterium | Bestanden, wenn die S-Werte innerhalb der Prüftoleranzen aus 6.7 stimmen und `v` nach 361 Schritten genau 0 ist, und wenn in B bei beiden Tasten `input.backward` beim Halten `true` und danach `false` ist und das Fahrzeug ausrollt. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

#### QA-04 – Lenktasten sind gleichwertig

| Information | Angabe |
|---|---|
| QA-ID | QA-04 |
| Zugehörige Anforderung | P1-004, P1-007; ui 4.1, car 4.5 |
| Testziel | A und ← lenken gleich, D und → lenken gleich. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | W wird ab Beginn gehalten |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. W drücken und halten, „Start“ klicken. 2. Nach etwa 1 s zusätzlich A halten, nach etwa 0,5 s „Pause“ klicken, Zustand lesen. 3. „Neustart“, Ablauf nacheinander mit ←, D und → wiederholen. |
| Erwartetes Ergebnis | A und ← drehen das Fahrzeug nach links, D und → nach rechts. |
| Bestehenskriterium | Bestanden, wenn bei A und ← `input.left = true`, `input.right = false` und `car.heading > 0` sind, bei D und → umgekehrt `input.right = true`, `input.left = false` und `car.heading < 0`. Die Winkel der Läufe werden nicht verglichen, weil Tastendrücke von Hand zeitlich nicht genau gleich sind. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-05 – Bremsen mit der Leertaste

| Information | Angabe |
|---|---|
| QA-ID | QA-05 |
| Zugehörige Anforderung | P1-006; car 4.3 |
| Testziel | Die Bremse verzögert mit 9 m/s² bis zum Stillstand. |
| Ausgangsposition | `x = 0`, `y = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | a) +20 m/s; b) −5 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. S: je Variante Prüfstart, `start`, 134 Schritte `brake`. 2. B: ab A0 „Start“, W etwa 2 s halten, loslassen, Leertaste bis zum Stillstand halten. |
| Erwartetes Ergebnis | S a) nach 30 Schritten `v = 15,5`, `x = 8,875`; nach 134 Schritten `v = 0`, `x = 22,222222`. S b) nach 30 Schritten `v = −0,5`, `x = −1,375`; nach 134 Schritten `v = 0`, `x = −1,388889`. B: gleichmäßiges Abbremsen, kein sofortiger Halt. |
| Bestehenskriterium | Bestanden, wenn die S-Werte innerhalb der Prüftoleranzen aus 6.7 stimmen und in B `input.brake = true` ist, mindestens ein Zwischenwert ungleich 0 erscheint und das Fahrzeug danach steht. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

#### QA-06 – Gegensätzliche Eingaben

| Information | Angabe |
|---|---|
| QA-ID | QA-06 |
| Zugehörige Anforderung | P1-023; car 4.3, 4.5 |
| Testziel | W+S hebt sich auf und lässt ausrollen; A+D hebt sich auf. |
| Ausgangsposition | `x = 0`, `y = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | a) +20 m/s; b) −5 m/s; c) +8 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. a) und b) Prüfstart, `start`, 60 Schritte `forward` und `backward` zugleich. 2. c) Prüfstart, `start`, 60 Schritte `forward`, `left` und `right` zugleich. |
| Erwartetes Ergebnis | a) `v = 19`, `x = 19,5`. b) `v = −4`, `x = −4,5`. c) `v = 13`, `x = 10,5`, `θ = 0`, Drehrate 0. |
| Bestehenskriterium | Bestanden, wenn alle Werte innerhalb der Prüftoleranzen aus 6.7 stimmen und in c) `θ` und `car.yawRate` in jedem Schritt genau 0 sind. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-07 – Fahren und Lenken zugleich

| Information | Angabe |
|---|---|
| QA-ID | QA-07 |
| Zugehörige Anforderung | P1-004, P1-007; car 4.3, 4.5 |
| Testziel | Längs- und Lenkeingabe wirken gleichzeitig; rückwärts ist die Lenkwirkung umgekehrt. |
| Ausgangsposition | `x = 0`, `y = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | vorwärts +8 m/s; rückwärts −2 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. S: vier Läufe mit je 30 Schritten: `forward`+`left`, `forward`+`right` (Beginn +8), `backward`+`left`, `backward`+`right` (Beginn −2). 2. B: ab A0 W+A, W+D, S+A und S+D jeweils etwa 1 s halten, dazwischen „Neustart“ und „Start“; beim Halten `input` lesen. |
| Erwartetes Ergebnis | W+A: `x = 4,503284`, `y = 0,923498`, `θ = 0,382011`, `v = 10,5`. W+D: wie W+A mit umgekehrtem `y` und `θ`. S+A: `x = −1,592989`, `y = 0,294527`, `θ = −0,281343`, `v = −4,5`. S+D: wie S+A mit umgekehrtem `y` und `θ`. |
| Bestehenskriterium | Bestanden, wenn die S-Werte innerhalb der Prüftoleranzen aus 6.7 stimmen und in B jeweils genau die beiden gedrückten Eingaben `true` sind. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

#### QA-08 – Bremse hat Vorrang

| Information | Angabe |
|---|---|
| QA-ID | QA-08 |
| Zugehörige Anforderung | P1-006; car 4.3 |
| Testziel | Die Bremse geht jeder Fahrtaste vor. |
| Ausgangsposition | `x = 0`, `y = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | a) +20 m/s; b) −5 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | Für a) und b) je drei Läufe mit 200 Schritten: `brake`+`forward`, `brake`+`backward`, `brake`+`forward`+`backward`. |
| Erwartetes Ergebnis | In allen drei Läufen gleich: a) nach 30 Schritten `v = 15,5`, `x = 8,875`; nach 200 Schritten `v = 0`, `x = 22,222222`. b) nach 30 Schritten `v = −0,5`, `x = −1,375`; nach 200 Schritten `v = 0`, `x = −1,388889`. |
| Bestehenskriterium | Bestanden, wenn die Werte innerhalb der Prüftoleranzen aus 6.7 stimmen und `v` ab dem ersten Stillstand bis Schritt 200 genau 0 bleibt. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-09 – Beschleunigen vorwärts

| Information | Angabe |
|---|---|
| QA-ID | QA-09 |
| Zugehörige Anforderung | P1-005; car 4.3 |
| Testziel | 5 m/s² bis höchstens 20 m/s. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | `start`, 300 Schritte `forward`. |
| Erwartetes Ergebnis | `v` nach 60, 120, 240 und 300 Schritten: 5, 10, 20, 20. `x`: 2,5; 10; 40; 60. |
| Bestehenskriterium | Bestanden, wenn die Werte innerhalb der Prüftoleranzen aus 6.7 stimmen und `v` in keinem Schritt über 20 liegt. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-10 – Beschleunigen rückwärts

| Information | Angabe |
|---|---|
| QA-ID | QA-10 |
| Zugehörige Anforderung | P1-005; car 4.3 |
| Testziel | 5 m/s² bis betragsmäßig höchstens 5 m/s. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | `start`, 120 Schritte `backward`. |
| Erwartetes Ergebnis | `v` nach 30, 60 und 120 Schritten: −2,5; −5; −5. `x`: −0,625; −2,5; −7,5. |
| Bestehenskriterium | Bestanden, wenn die Werte innerhalb der Prüftoleranzen aus 6.7 stimmen und `v` in keinem Schritt unter −5 liegt. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-11 – Ausrollen und Bremsen im Vergleich

| Information | Angabe |
|---|---|
| QA-ID | QA-11 |
| Zugehörige Anforderung | P1-006, P1-021; car 4.3 |
| Testziel | Ohne Gas 1 m/s², mit Bremse 9 m/s². |
| Ausgangsposition | `x = 0`, `y = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | a) und c) +20 m/s; b) −5 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. a) 1.201 Schritte ohne Eingabe. 2. b) 301 Schritte ohne Eingabe. 3. c) 60 Schritte ohne Eingabe, dann 127 Schritte `brake`. |
| Erwartetes Ergebnis | a) Stillstand nach 20 s bei `x = 200`. b) Stillstand nach 5 s bei `x = −12,5`. c) nach 60 Schritten `v = 19`, `x = 19,5`; nach 120 Schritten `v = 10`, `x = 34`; nach 187 Schritten `v = 0`, `x = 39,555556`. |
| Bestehenskriterium | Bestanden, wenn die Werte innerhalb der Prüftoleranzen aus 6.7 stimmen und `v` am Ende jeder Variante genau 0 ist. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-12 – Lenken im Stillstand und vorwärts

| Information | Angabe |
|---|---|
| QA-ID | QA-12 |
| Zugehörige Anforderung | P1-007; car 4.5 |
| Testziel | Im Stillstand dreht sich das Fahrzeug nicht, vorwärts dreht es in Eingaberichtung. |
| Ausgangsposition | `x = 0`, `y = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | a) 0; b) +8 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. a) 60 Schritte `left`, in einem zweiten Lauf `right`. 2. b) 30 Schritte `left`, in einem zweiten Lauf `right`. |
| Erwartetes Ergebnis | a) Lage unverändert, Drehrate 0. b) links: `x = 3,777909`, `y = 0,742673`, `θ = 0,392188`, `v = 7,5`; rechts: `y` und `θ` mit umgekehrtem Vorzeichen. |
| Bestehenskriterium | Bestanden, wenn in a) `x`, `y`, `θ` und `car.yawRate` genau 0 bleiben und in b) die Werte innerhalb der Prüftoleranzen aus 6.7 stimmen. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-13 – Lenken rückwärts

| Information | Angabe |
|---|---|
| QA-ID | QA-13 |
| Zugehörige Anforderung | P1-007; car 4.5 |
| Testziel | Rückwärts ist die Lenkwirkung entgegengesetzt (Lesart nach D33). |
| Ausgangsposition | `x = 0`, `y = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | −2 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. 30 Schritte `left`. 2. Neuer Lauf: 30 Schritte `right`. |
| Erwartetes Ergebnis | links: `x = −0,854769`, `y = 0,160060`, `θ = −0,384518`, `v = −1,5`; rechts: `y` und `θ` mit umgekehrtem Vorzeichen. |
| Bestehenskriterium | Bestanden, wenn die Werte innerhalb der Prüftoleranzen aus 6.7 stimmen. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-14 – Drehrate nach Tempo

| Information | Angabe |
|---|---|
| QA-ID | QA-14 |
| Zugehörige Anforderung | P1-007; car 4.5; Produktspezifikation 5.5 |
| Testziel | Die Drehrate folgt der verbindlichen Lenkfunktion. |
| Ausgangsposition | `x = 0`, `y = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | Je Zeile der Tabelle unter diesem Fall |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. Je Zeile Prüfstart mit dem Starttempo, `start`, **ein** Schritt mit der angegebenen Eingabe, `car.speed` und `car.yawRate` lesen. 2. Je Zeile mit `right` statt `left` wiederholen. |
| Erwartetes Ergebnis | Werte der Tabelle; bei `right` umgekehrtes Vorzeichen. |
| Bestehenskriterium | Bestanden, wenn `car.speed` und `car.yawRate` je Zeile auf 10⁻⁶ stimmen. Die Drehrate in °/s darf zusätzlich höchstens um 0,05 von der gerundeten Tabelle der Produktspezifikation abweichen. |
| Prüfebene und Stand | S; vollständig spezifiziert |

| Tempo nach dem Schritt | Starttempo | Eingabe | Drehrate in rad/s | Drehrate in °/s |
|---:|---:|---|---:|---:|
| 0 | 0 | `left` | 0 | 0 |
| 1 | 1 + 1/60 | `left` | 0,184078 | 10,546875 |
| 4 | 4 + 1/60 | `left` | 0,589049 | 33,75 |
| 8 | 8 + 1/60 | `left` | 0,785398 | 45 |
| 12 | 12 + 1/60 | `left` | 0,642863 | 36,833333 |
| 16 | 16 + 1/60 | `left` | 0,378155 | 21,666667 |
| 20 | 20 | `forward`+`left` | 0,235619 | 13,5 |
| −0,25 | −0,25 − 1/60 | `left` | −0,184078 | −10,546875 |
| −1 | −1 − 1/60 | `left` | −0,589049 | −33,75 |
| −2 | −2 − 1/60 | `left` | −0,785398 | −45 |
| −3 | −3 − 1/60 | `left` | −0,642863 | −36,833333 |
| −4 | −4 − 1/60 | `left` | −0,378155 | −21,666667 |
| −5 | −5 | `backward`+`left` | −0,235619 | −13,5 |

Das Starttempo gleicht das Ausrollen von 1/60 m/s in einem Schritt aus.

#### QA-15 – Fünf Minuten vorwärts

| Information | Angabe |
|---|---|
| QA-ID | QA-15 |
| Zugehörige Anforderung | P1-002, P1-019; road 4.2, ui 4.3 |
| Testziel | Die Straße endet nicht. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | Beginn bei `t = 0`, Dauer mindestens 300 s Simulationszeit |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. S: `start`, 18.000 Schritte `forward`. 2. B: „Start“, W ununterbrochen halten, bis `drivesim.getState().time ≥ 300` ist. Das Fenster behält den Fokus. |
| Erwartetes Ergebnis | S: `status = running`, `x = 5.960`, `y = 0`, `v = 20`. B: Straße und Markierungen laufen durchgehend, kein Ende, kein Sprung. |
| Bestehenskriterium | Bestanden, wenn der S-Wert innerhalb der Prüftoleranzen aus 6.7 stimmt und in B während der 300 s kein Straßenende erscheint und der Zustand ohne Unterbrechung `running` bleibt. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

#### QA-16 – Fünf Minuten rückwärts

| Information | Angabe |
|---|---|
| QA-ID | QA-16 |
| Zugehörige Anforderung | P1-002, P1-019; road 4.2, ui 4.3 |
| Testziel | Die Straße endet nicht. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | Beginn bei `t = 0`, Dauer mindestens 300 s Simulationszeit |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. S: `start`, 18.000 Schritte `backward`. 2. B: „Start“, S ununterbrochen halten, bis `drivesim.getState().time ≥ 300` ist. Das Fenster behält den Fokus. |
| Erwartetes Ergebnis | S: `status = running`, `x = −1.497,5`, `y = 0`, `v = −5`. B: Straße und Markierungen laufen durchgehend, kein Ende, kein Sprung. |
| Bestehenskriterium | Bestanden, wenn der S-Wert innerhalb der Prüftoleranzen aus 6.7 stimmt und in B während der 300 s kein Straßenende erscheint und der Zustand ohne Unterbrechung `running` bleibt. QA-15 und QA-16 sind getrennte Läufe. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

#### QA-17 – `offRoad` an Außengrenze und Markierung

| Information | Angabe |
|---|---|
| QA-ID | QA-17 |
| Zugehörige Anforderung | P1-008; road 4.3 |
| Testziel | `offRoad` wird nur an den Außengrenzen wahr. |
| Ausgangsposition | a) `y = 4`; b) `y = −4`; c) `y = 1`; jeweils `x = 0` |
| Ausrichtung | a) +0,1; b) −0,1; c) +0,1 rad |
| Geschwindigkeit | +5 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. a) und b) 20 Schritte ohne Eingabe. 2. c) 120 Schritte ohne Eingabe. |
| Erwartetes Ergebnis | a) nach 19 Schritten `offRoad = false`, `dMax = 0`; nach 20 Schritten `offRoad = true`, `dMax = 0,006097`, `y = 4,160843`. b) spiegelbildlich. c) `offRoad = false` in jedem Schritt, am Ende `y = 1,798667`. |
| Bestehenskriterium | Bestanden, wenn der Wechsel in a) und b) genau in Schritt 20 erfolgt, der Zustand `running` bleibt, in c) nie `true` erscheint und die Zahlen innerhalb der Prüftoleranzen aus 6.7 stimmen. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-18 – Rückkehr auf die Fahrbahn

| Information | Angabe |
|---|---|
| QA-ID | QA-18 |
| Zugehörige Anforderung | P1-008; road 4.3 |
| Testziel | `offRoad` endet erst, wenn nichts mehr hinausragt. |
| Ausgangsposition | a) `y = 4,5`; b) `y = −4,5`; jeweils `x = 0` |
| Ausrichtung | a) −0,1; b) +0,1 rad |
| Geschwindigkeit | +5 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 33 Schritte `forward`. Zu Beginn ragt das Fahrzeug teilweise hinaus, wie am Ende von QA-17. |
| Erwartetes Ergebnis | a) `offRoad = true` bis einschließlich Schritt 32 (`dMax = 0,008039`), `false` nach Schritt 33 (`y = 4,149959`, `dMax = 0`). b) spiegelbildlich. |
| Bestehenskriterium | Bestanden, wenn der Wechsel genau in Schritt 33 erfolgt und die Zahlen innerhalb der Prüftoleranzen aus 6.7 stimmen. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-19 – Steuerbar neben der Fahrbahn

| Information | Angabe |
|---|---|
| QA-ID | QA-19 |
| Zugehörige Anforderung | P1-009; simulation 4.3, road 6 |
| Testziel | Außerhalb wirken alle Eingaben wie auf der Fahrbahn. |
| Ausgangsposition | a) `y = 5,5`; b) Vergleichslauf `y = 0`; jeweils `x = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | +8 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | Beide Läufe mit derselben Folge: 30 Schritte `forward`, 15 `brake`, 10 `forward`+`left`, 10 `forward`+`right`. |
| Erwartetes Ergebnis | a) nach 30 Schritten `v = 10,5`, `y = 5,5`; nach 45 `v = 8,25`; nach 55 `y = 5,595486`, `θ = 0,129984`; nach 65 `x = 9,987919`, `y = 5,698687`, `θ = 0,003105`, `v = 9,916667`. `dMax` liegt an den Schrittenden zwischen 1,125 und 1,504747. b) gleiche Werte, `y` um 5,5 kleiner. |
| Bestehenskriterium | Bestanden, wenn a) durchgehend `offRoad = true` und `running` ist, die Zahlen innerhalb der Prüftoleranzen aus 6.7 stimmen und sich a) und b) in jedem Schritt nur um 5,5 in `y` sowie in `offRoad` und `dMax` unterscheiden. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-20 – Abbruchgrenze bei 0°, 30°, 45° und 90°

| Information | Angabe |
|---|---|
| QA-ID | QA-20 |
| Zugehörige Anforderung | P1-010, P1-011; road 4.4, simulation 4.5, ui 4.5 |
| Testziel | Unter 2,00 m läuft die Simulation, ab 2,00 m ist sie abgebrochen. |
| Ausgangsposition | Tabellen unter diesem Fall |
| Ausrichtung | 0, π/6, π/4, π/2; rechte Seite mit umgekehrtem Vorzeichen |
| Geschwindigkeit | Teil 1: 0; Teil 2: +5 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. S Teil 1, Grenzlage: je Zeile Prüfstart, `start`, ein Schritt ohne Eingabe; `d_max` aus `x`, `y`, `θ` nachrechnen. 2. S Teil 2, Anfahren: je Zeile Prüfstart, `start`, Schritte ohne Eingabe bis `aborted`. 3. Beide Teile für die rechte Seite mit umgekehrtem `y` und `θ` wiederholen. 4. B: ab A0 W und A gedrückt halten, dann „Start“ klicken, bis zum Abbruch warten. „Neustart“, mit W und D wiederholen. |
| Erwartetes Ergebnis | S: Werte der Tabellen. B: Abbruch links beziehungsweise rechts, Fahrzeug rot, beide Meldungen. |
| Bestehenskriterium | Bestanden, wenn Teil 1 die Erwartung jeder Zeile trifft, in Teil 2 `d_max` im Bereich 2,00 m ± 10⁻⁶ m liegt und die Zahlen innerhalb der Toleranzen aus 6.7 stimmen, und wenn in B genau „Simulation beendet – Fahrbahnbegrenzung überschritten“ erscheint. Für 0° gibt es kein Anfahren, weil ein paralleles Fahrzeug sich nicht seitlich bewegt. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

Teil 1, Grenzlage (`x = 0`, `v = 0`, linke Seite):

| `θ` | `y` knapp darunter: `running` | `y` an der Grenze: `aborted` |
|---:|---:|---:|
| 0 | 6,374 | 6,375 (genau 2,00 m) |
| π/6 (30°) | 5,36722 | 5,36723 |
| π/4 (45°) | 5,04028 | 5,04030 |
| π/2 (90°) | 4,999 | 5 (genau 2,00 m) |

Bei 30° und 45° ist die genaue Grenzlage nicht ohne Rundung darstellbar. Die Werte liegen deshalb knapp auf beiden Seiten. In Teil 1 ist `d_max` an der Grenze bis zu 10⁻⁵ m größer als 2,00 m, weil der Prüfstart dort schon jenseits liegt (Ausnahme nach 6.7).

Teil 2, Anfahren (`x = 0`, `v = +5`, keine Eingabe, linke Seite):

| `θ` | `y` zu Beginn | volle Schritte | `τ*` in ms | `x` | `y` beim Abbruch | `v` |
|---:|---:|---:|---:|---:|---:|---:|
| π/6 | 5,267 | 2 | 6,919807 | 0,173600 | 5,367228 | 4,959747 |
| π/4 | 4,94 | 1 | 11,780926 | 0,100291 | 5,040291 | 4,971552 |
| π/2 | 4,9 | 1 | 3,373494 | 0 | 5 | 4,979960 |

#### QA-21 – Nach dem Abbruch

| Information | Angabe |
|---|---|
| QA-ID | QA-21 |
| Zugehörige Anforderung | P1-010, P1-012, P1-013; simulation 4.2, 4.6 |
| Testziel | Aus dem Abbruch führt nur der Neustart. |
| Ausgangsposition | `x ≈ 7,045421`, `y ≈ 4,857433` nach Abbruchfahrt links (9.1) |
| Ausrichtung | `θ ≈ 1,066084` |
| Geschwindigkeit | ≈ +9,468004 m/s (eingefroren) |
| Tastenstatus | Nach dem Abbruch alle Tasten losgelassen |
| Simulationszeit | `t ≈ 1,893601 s` |
| Simulationszustand | `aborted` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. „Fortsetzen“ anklicken. 2. „Neustart“ klicken, 5 s warten. 3. „Start“ klicken, 1 s warten. |
| Erwartetes Ergebnis | „Fortsetzen“ ist deaktiviert und wirkungslos. Nach „Neustart“ steht das Fahrzeug im Ausgangszustand, Markierung und Meldungen sind weg, die Simulation läuft nicht. Nach „Start“ läuft sie. |
| Bestehenskriterium | Bestanden, wenn der Zustand nach „Fortsetzen“ vollständig unverändert ist, nach den 5 s `status = ready`, `stepCount = 0` und A0 gelten und erst nach „Start“ `running` mit steigendem `stepCount` folgt. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-22 – Kein Start durch Tasten

| Information | Angabe |
|---|---|
| QA-ID | QA-22 |
| Zugehörige Anforderung | P1-012; simulation 4.1, 4.2 |
| Testziel | Die Simulation beginnt nur mit „Start“. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. Anwendung öffnen, W drücken, 1 s halten, loslassen, 2 s warten. 2. „Start“ klicken, 1 s ohne Eingabe warten. |
| Erwartetes Ergebnis | Vor „Start“ bleibt das Fahrzeug stehen, Anzeige „Bereit“. Danach „Läuft“; ohne Eingabe bleibt das Fahrzeug stehen. |
| Bestehenskriterium | Bestanden, wenn vor „Start“ `status = ready`, `stepCount = 0`, `x = 0` und `v = 0` bleiben und danach `status = running` ist und `stepCount` steigt. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-23 – Pause und Fortsetzen

| Information | Angabe |
|---|---|
| QA-ID | QA-23 |
| Zugehörige Anforderung | P1-012; simulation 4.2, 4.7 |
| Testziel | Die Pause hält an, Fortsetzen nimmt den Stand wieder auf. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. S: `start`, 60 Schritte `forward`, `pause`, einmal `step`, `resume`, ein Schritt `forward`. 2. B: W halten, „Start“, nach etwa 2 s „Pause“, Zustand zweimal im Abstand von 5 s lesen, „Fortsetzen“. |
| Erwartetes Ergebnis | S: in der Pause `v = 5`, `x = 2,5`; `step` liefert `invalidState`; danach `stepCount = 61`, `v = 5,083333`, `x = 2,584028`. B: in der Pause bewegt sich nichts, danach geht die Fahrt weiter. |
| Bestehenskriterium | Bestanden, wenn die S-Werte innerhalb der Prüftoleranzen aus 6.7 stimmen, beide Ablesungen in der Pause gleich sind und `stepCount` nach „Fortsetzen“ vom alten Wert aus weiterzählt. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

#### QA-24 – Neustart stellt den Ausgangszustand her

| Information | Angabe |
|---|---|
| QA-ID | QA-24 |
| Zugehörige Anforderung | P1-013; simulation 4.6 |
| Testziel | Neustart entspricht dem ersten Öffnen und ändert nichts anderes. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Relevant: 7 in S (muss erhalten bleiben); in B der Vorgabewert 0 |
| Testdurchführung | 1. S: Simulation mit `seed = 7` erzeugen, Zustand festhalten, `start`, 60 Schritte `forward`+`left`, alle Eingaben auf `false`, `restart`, Zustand vergleichen. 2. B: Zustand sowie Cookies, Local Storage, Session Storage und IndexedDB festhalten. „Start“, W+A etwa 1 s halten, loslassen, „Neustart“, 5 s warten, alles vergleichen. |
| Erwartetes Ergebnis | S: vor dem Neustart `x = 2,432712`, `y = 0,504683`, `θ = 0,388608`, `v = 5`; danach genau der festgehaltene Zustand. B: wie beim Öffnen, kein automatischer Start, keine Seite neu geladen. |
| Bestehenskriterium | Bestanden, wenn alle Felder nach dem Neustart denen beim Öffnen gleichen, `seed` unverändert ist, `status = ready` bleibt und die Speicherinhalte des Browsers unverändert sind. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

#### QA-25 – Fokusverlust während der Fahrt

| Information | Angabe |
|---|---|
| QA-ID | QA-25 |
| Zugehörige Anforderung | P1-018; simulation 4.7, ui 4.2 |
| Testziel | Fokusverlust pausiert und setzt die Eingaben zurück. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | W und A werden gehalten |
| Simulationszeit | Auslösen etwa 0,5 s nach „Start“, vor dem Abbruch bei 1,89 s |
| Simulationszustand | `running`, hergestellt mit „Start“ ab A0 |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. Mit gehaltenem W und A in ein anderes Fenster wechseln, 5 s warten, zurückkehren, Zustand lesen. 2. W und A weiter halten und „Fortsetzen“ klicken, 1 s warten, Zustand lesen. Danach W loslassen und neu drücken. 3. „Neustart“, denselben Ablauf mit Tabwechsel und dann mit Minimieren. |
| Erwartetes Ergebnis | Zustand „Pausiert“, alle Eingaben zurückgesetzt, kein Fortschritt während der 5 s. Nach „Fortsetzen“ rollt das Fahrzeug aus; W wirkt erst nach erneutem Drücken. |
| Bestehenskriterium | Bestanden, wenn bei allen drei Auslösern nach der Rückkehr `status = paused` und alle fünf `input`-Felder `false` sind, `stepCount` stillsteht, nach „Fortsetzen“ `input.forward` bis zum erneuten Drücken `false` bleibt und `v` dabei sinkt. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-26 – Browser und Mindestauflösung

| Information | Angabe |
|---|---|
| QA-ID | QA-26 |
| Zugehörige Anforderung | P1-014, P1-015, P1-020; ui 4.3, 4.4 |
| Testziel | Alles ist bei 1280 × 720 in drei Browsern verfügbar. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. Aktuelle stabile Version von Chrome, Firefox und Edge am Prüftag öffnen; Versionen und Betriebssystem im Prüfbericht notieren. 2. Je Browser bei 100 % Zoom mit einer Fensterfläche von 1280 × 720 CSS-Pixeln öffnen. 3. Je Browser „Start“, W, „Pause“, „Fortsetzen“, „Neustart“ bedienen. |
| Erwartetes Ergebnis | Fahransicht, vier Schaltflächen, Tastenbelegung, Zustand, Tempo und Richtung sind vollständig sichtbar und bedienbar. |
| Bestehenskriterium | Bestanden, wenn in allen drei Browsern kein Element abgeschnitten oder nur durch Scrollen erreichbar ist und alle Bedienschritte wirken. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-27 – Fenstergröße während der Fahrt

| Information | Angabe |
|---|---|
| QA-ID | QA-27 |
| Zugehörige Anforderung | P1-014, P1-026; ui 4.3, 4.8 |
| Testziel | Größenänderung passt nur die Darstellung an. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | W wird ab Beginn bis Prüfende gehalten |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. Mit einer Fensterfläche von 1280 × 720 CSS-Pixeln beginnen, W halten, „Start“ klicken. 2. Nach mindestens 4 s das Fenster nacheinander auf Fensterflächen von 1600 × 900, 1440 × 720 und 1280 × 720 CSS-Pixel bringen und jeweils den Zustand lesen. 3. Löst die Änderung einen Fokusverlust aus, gilt QA-25; der Durchlauf wird wiederholt. |
| Erwartetes Ergebnis | Maßstab und Fahransicht passen sich an. Die Fahrt läuft ohne Sprung weiter, im Stand `v = 20`, `y = 0`. |
| Bestehenskriterium | Bestanden, wenn für jede Ablesung mit `stepCount = n ≥ 240` gilt: `x = 40 + (n − 240) / 3`, `y = 0`, `v = 20` innerhalb der Toleranzen aus 6.7, und die Ansicht in jeder Größe vollständig ist. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-28 – Sprache und Maus

| Information | Angabe |
|---|---|
| QA-ID | QA-28 |
| Zugehörige Anforderung | P1-015; ui 4.4 |
| Testziel | Deutsche Oberfläche, Schaltflächen per Maus. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. Alle sichtbaren Texte lesen. 2. Nur mit der Maus: „Start“, „Pause“, „Fortsetzen“, „Neustart“, „Start“. 3. Direkt nach dem letzten „Start“ die Leertaste drücken. |
| Erwartetes Ergebnis | Alle Texte sind deutsch. Zustände: „Läuft“, „Pausiert“, „Läuft“, „Bereit“, „Läuft“. Die Leertaste löst keine Schaltfläche aus. |
| Bestehenskriterium | Bestanden, wenn kein fremdsprachiger Text erscheint, die Zustandsfolge genau stimmt und der Zustand nach der Leertaste `running` bleibt. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-29 – Geschwindigkeitsanzeige

| Information | Angabe |
|---|---|
| QA-ID | QA-29 |
| Zugehörige Anforderung | P1-016; ui 4.6 |
| Testziel | Vorzeichen, Hinterlegung und Erhalt des Werts stimmen. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. a) Stillstand in „Bereit“ ablesen. 2. b) W halten, „Start“, nach mindestens 4 s ablesen, dann „Pause“, 5 s warten, ablesen. 3. c) „Neustart“, W loslassen, S halten, „Start“, nach mindestens 1 s ablesen, dann „Pause“, 5 s warten, ablesen. 4. d) „Neustart“, Abbruchfahrt links (9.1), 5 s warten, ablesen. 5. e) „Neustart“, ablesen. 6. f) „Neustart“, W halten, „Start“, nach etwa 1 s W loslassen und bis zum Stillstand ausrollen lassen. Dabei für jedes gezeichnete Bild Anzeige, Hinterlegung und `drivesim.getState()` aufzeichnen, mit einem nur lesenden Skript in der Entwicklerkonsole. 7. g) „Neustart“, f) mit S wiederholen. |
| Erwartetes Ergebnis | a) „0 km/h“. b) „+72 km/h“ gelb hinterlegt, in der Pause unverändert. c) „−18 km/h“ blau hinterlegt, in der Pause unverändert. d) „+34 km/h“ gelb hinterlegt (9,468004 m/s). e) „0 km/h“. Beim Beschleunigen läuft die Zahl fortlaufend mit. f) Unter 0,5 km/h steht „0 km/h“, gelb hinterlegt, solange `car.speed > 0` ist; erst bei genau 0 darf die Farbe entfallen. g) ebenso, blau hinterlegt, solange `car.speed < 0` ist. |
| Bestehenskriterium | Bestanden, wenn Text und Hinterlegung in allen Fällen stimmen, Gelb nie bei negativer und Blau nie bei positiver Geschwindigkeit erscheint und der Wert in Pause und Abbruch nicht von selbst auf 0 wechselt. In f) und g) muss mindestens ein aufgezeichnetes Bild „0 km/h“ bei `car.speed` ungleich 0 zeigen, und jedes dieser Bilder muss die passende Farbe haben. Im Stillstand ist eine fehlende Hinterlegung kein Fehler. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-30 – Richtungsanzeige

| Information | Angabe |
|---|---|
| QA-ID | QA-30 |
| Zugehörige Anforderung | P1-017; ui 4.7 |
| Testziel | Ausrichtung und Fahrtrichtung sind erkennbar. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. W und A halten, „Start“, nach etwa 1 s „Pause“, Anzeige und Zustand lesen. 2. „Neustart“, mit S und A wiederholen. 3. „Neustart“, ohne Eingabe ablesen. |
| Erwartetes Ergebnis | Vorwärts: „Vorwärts“ und Winkel „… links“. Rückwärts: „Rückwärts“ und Winkel „… rechts“. Ausgangszustand: „Stillstand“ und „0°“. |
| Bestehenskriterium | Bestanden, wenn der angezeigte Winkel der auf ganze Grad gerundete Betrag von `car.heading · 180/π` ist, die Seite zum Vorzeichen passt, der Pfeil zur Front zeigt und die Fahrtrichtung `car.travelDirection` entspricht. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-31 – Rote Markierung beim Verlassen und Zurückkehren

| Information | Angabe |
|---|---|
| QA-ID | QA-31 |
| Zugehörige Anforderung | P1-008, P1-011; road 4.3, ui 4.5 |
| Testziel | Markierung und Meldung folgen `offRoad` bei teilweisem und vollständigem Verlassen. |
| Ausgangsposition | S: a) `y = 4,5`; b) `y = 6,25`; c) wie QA-18; jeweils `x = 0`. B: A0 |
| Ausrichtung | S: a) und b) `θ = 0`; c) wie QA-18. B: `θ = 0` |
| Geschwindigkeit | S: a) und b) 0; c) wie QA-18. B: 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. S a) und b): je ein Schritt ohne Eingabe. S c): Ablauf von QA-18. 2. B: „Start“, W etwa 1 s halten und loslassen, A antippen, bis der angezeigte Winkel 5° bis 10° links beträgt. Ausrollen, bis das Fahrzeug rot wird, Leertaste bis zum Stillstand, „Pause“, ablesen. 3. B: „Fortsetzen“, mit S rückwärts ganz auf die Fahrbahn zurückfahren, ablesen. Danach „Neustart“ und rechts spiegelbildlich. |
| Erwartetes Ergebnis | S: a) `offRoad = true`, `dMax = 0,125`. b) vollständig außerhalb: `offRoad = true`, `dMax = 1,875`, kein Abbruch. c) wie QA-18. B: rot und „Außerhalb der Fahrbahn“, solange ein Teil hinausragt; danach normal und ohne Meldung. |
| Bestehenskriterium | Bestanden, wenn die S-Werte innerhalb der Prüftoleranzen aus 6.7 stimmen und Farbe und Meldung in B bei jeder Ablesung genau `car.offRoad` entsprechen. Das vollständige Verlassen wird nur in S geprüft **[E: TF-14]**. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

#### QA-32 – Ausgeschlossene Funktionen

| Information | Angabe |
|---|---|
| QA-ID | QA-32 |
| Zugehörige Anforderung | Produktspezifikation 3.2 |
| Testziel | Keine Funktion späterer Stufen ist enthalten. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | Oberfläche in allen vier Zuständen ansehen und jede Zeile der Liste in Produktspezifikation 3.2 abhaken. |
| Erwartetes Ergebnis | Kein weiteres Fahrzeug, keine Sensorstrahlen, kein neuronales Netz oder Training, keine Generationen, Fitness oder Lernkurven, kein Speichern oder Laden von Netzen, keine Kurven, keine weiteren Grenztypen, kein Motormodell, keine Pflicht zur Touchbedienung. |
| Bestehenskriterium | Bestanden, wenn keine Zeile der Liste in der Oberfläche vorkommt. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-33 – Richtungswechsel

| Information | Angabe |
|---|---|
| QA-ID | QA-33 |
| Zugehörige Anforderung | P1-022; car 4.3, 4.4 |
| Testziel | 9 m/s² bis zum Stillstand, dann 5 m/s² in die neue Richtung. |
| Ausgangsposition | `x = 0`, `y = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | a) +20 m/s; b) −5 m/s |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. a) 194 Schritte `backward`. 2. b) 274 Schritte `forward`. |
| Erwartetes Ergebnis | a) nach 120 Schritten `v = 2`, `x = 22`; nach 134 `v = −0,055556`, `x = 22,221914`; nach 194 `v = −5`, `x = 19,666667`. b) nach 30 Schritten `v = −0,5`, `x = −1,375`; nach 34 `v = 0,055556`, `x = −1,388580`; nach 274 `v = 20`, `x = 38,833333`. |
| Bestehenskriterium | Bestanden, wenn alle Werte innerhalb der Prüftoleranzen aus 6.7 stimmen. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-34 – Zweite Fahrtaste hinzunehmen

| Information | Angabe |
|---|---|
| QA-ID | QA-34 |
| Zugehörige Anforderung | P1-022, P1-023; car 4.3 |
| Testziel | Erst Ausrollen, nach Loslassen von W Richtungswechsel. |
| Ausgangsposition | `x = 0`, `y = 0` |
| Ausrichtung | `θ = 0` |
| Geschwindigkeit | +20 m/s |
| Tastenstatus | `forward` aktiv, `backward` kommt mit dem ersten Schritt hinzu |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 60 Schritte `forward`+`backward`, dann 187 Schritte nur `backward`. |
| Erwartetes Ergebnis | Nach 60 Schritten `v = 19`, `x = 19,5`; nach 120 `v = 10`, `x = 34`; nach 187 `v = −0,027778`, `x = 39,555478`; nach 247 `v = −5`, `x = 37,027778`. |
| Bestehenskriterium | Bestanden, wenn alle Werte innerhalb der Prüftoleranzen aus 6.7 stimmen. |
| Prüfebene und Stand | S; vollständig spezifiziert |

#### QA-35 – Tastenbelegung ist vollständig sichtbar

| Information | Angabe |
|---|---|
| QA-ID | QA-35 |
| Zugehörige Anforderung | P1-024; ui 4.1 |
| Testziel | Der festgelegte Text zur Tastenbelegung ist vollständig sichtbar. **[E: TF-15]** |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. Anwendung bei 100 % Zoom mit einer Fensterfläche von 1280 × 720 CSS-Pixeln öffnen. 2. Den angezeigten Text Zeichen für Zeichen mit ui 4.1 vergleichen und die Sichtbarkeit prüfen. 3. Sichtbarkeit in „Läuft“, „Pausiert“ und nach einer Abbruchfahrt links (9.1) in „Abgebrochen“ erneut prüfen. |
| Erwartetes Ergebnis | Alle fünf Belegungen sind ohne Scrollen oder Aufklappen sichtbar: W/↑ Vorwärts, S/↓ Rückwärts, A/← Links, D/→ Rechts, Leertaste Bremsen. |
| Bestehenskriterium | Bestanden, wenn der Text in allen vier Zuständen vollständig ist und kein Teil abgeschnitten oder verdeckt ist. Die Verständlichkeit wird nicht subjektiv bewertet. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-36 – Fokusverlust in den übrigen Zuständen

| Information | Angabe |
|---|---|
| QA-ID | QA-36 |
| Zugehörige Anforderung | P1-018; simulation 4.7 |
| Testziel | Bereit, Pausiert und Abgebrochen bleiben erhalten. |
| Ausgangsposition | a) und b) A0; c) Endlage der Abbruchfahrt links (9.1) |
| Ausrichtung | a) und b) `θ = 0`; c) `θ ≈ 1,066084` |
| Geschwindigkeit | a) und b) 0; c) ≈ +9,468004 m/s (eingefroren) |
| Tastenstatus | W wird beim Auslösen gehalten |
| Simulationszeit | a) `t = 0`; b) beliebig, abgelesener Wert; c) `t ≈ 1,893601 s` |
| Simulationszustand | a) `ready`; b) `paused`, hergestellt mit „Start“ und „Pause“ ohne Eingabe; c) `aborted` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. Je Zustand W drücken und halten, Fenster wechseln, 2 s warten, zurückkehren, Zustand lesen, W loslassen. 2. Je Zustand mit Tabwechsel und Minimieren wiederholen. 3. In c) danach „Fortsetzen“ anklicken. |
| Erwartetes Ergebnis | Der Zustand bleibt jeweils gleich, alle Eingaben sind zurückgesetzt. In c) ist Fortsetzen nicht möglich. |
| Bestehenskriterium | Bestanden, wenn `status`, `stepCount` und alle Fahrzeugwerte in allen neun Fällen unverändert sind, alle `input`-Felder `false` sind und c) `aborted` bleibt. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-37 – Anzeige stimmt mit der Simulation überein

| Information | Angabe |
|---|---|
| QA-ID | QA-37 |
| Zugehörige Anforderung | P1-025; ui 3, 4.9; simulation 5 |
| Testziel | Die Oberfläche zeigt gelieferte Werte und berechnet sie nicht selbst. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. Ablesen von Anzeige und `drivesim.getState()` in: a) Bereit; b) Pause nach W+A, etwa 1 s; c) Pause nach S+D, etwa 1 s; d) Pause nach teilweisem Verlassen wie in QA-31; e) Abbruchfahrt links (9.1). Zwischen den Fällen „Neustart“. 2. Quelltext der Oberfläche durchsehen. |
| Erwartetes Ergebnis | Tempo, Richtung, rote Markierung, Meldungen und Zustand passen in jedem Fall zu den Feldern. |
| Bestehenskriterium | Bestanden, wenn in allen fünf Fällen gilt: angezeigtes Tempo = `car.speed · 3,6`, gerundet nach ui 4.6; Richtung = `car.travelDirection`; rot genau bei `car.offRoad = true`; Abbruchmeldung genau bei `aborted`; und wenn der Quelltext nur `app/simulation/index.mjs` einbindet und weder Bewegung noch `offRoad`, `d_max` oder Abbruch berechnet. |
| Prüfebene und Stand | B; vollständig spezifiziert |

#### QA-38 – Unabhängig von der Bildrate

| Information | Angabe |
|---|---|
| QA-ID | QA-38 |
| Zugehörige Anforderung | P1-026; 6.3, 6.4, ui 4.8 |
| Testziel | Dieselbe Eingabefolge ergibt bei jeder Bildrate dasselbe Ergebnis. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | S: keine. B: W wird ab Beginn bis Prüfende gehalten |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | In allen Läufen gleich: 0 |
| Testdurchführung | 1. S: Folge aus 200 Schritten `forward`, 40 `forward`+`left`, 40 `forward`+`right`, 60 `brake`, 60 ohne Eingabe. Viermal ausführen und die Aufrufe von `step` zu 1, 2, 7 und 15 je gedachtem Bild bündeln, nach jedem Bild `getState` lesen. 2. B: W halten, „Start“, mindestens 5 s fahren. Zweimal mit messbar verschiedenen Bildraten, zum Beispiel an 60 Hz und 144 Hz oder mit Drosselung in den Entwicklerwerkzeugen; gemessene Bildraten notieren. |
| Erwartetes Ergebnis | S: Endzustand in allen Läufen gleich: `stepCount = 400`, `x = 79,165009`, `y = 3,211620`, `θ = 0,024353`, `v = 10`. B: bei beiden Bildraten `x = 40 + (n − 240) / 3` für `stepCount = n ≥ 240`. |
| Bestehenskriterium | Bestanden, wenn in S alle Felder der vier Endzustände genau gleich sind und die Sollwerte innerhalb der Toleranzen aus 6.7 stimmen und in B die Formel bei beiden Bildraten stimmt. Wechselnde Eingaben werden nur in S geprüft **[E: TF-14]**. |
| Prüfebene und Stand | S und B; vollständig spezifiziert |

#### QA-39 – Abbruch innerhalb eines Schritts

| Information | Angabe |
|---|---|
| QA-ID | QA-39 |
| Zugehörige Anforderung | P1-010; simulation 4.5 |
| Testziel | Der Abbruch erfolgt am ersten Zeitpunkt, auch bei kurzem Übertritt, und nicht früher als die hergeleitete Fehlergrenze erlaubt. |
| Ausgangsposition | `x = 0`; a) `y = 5,35`; b) `y = 5,93525`; c) `y = 5,9351`; d) bis f) siehe Tabelle unter diesem Fall; g) und h) siehe Durchführung |
| Ausrichtung | a) +0,5; b) +0,205; c) bis f) +0,205 rad; g) siehe Durchführung |
| Geschwindigkeit | a) +10 m/s; b) bis f) +8 m/s; g) siehe Durchführung |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Für die Simulation nicht relevant; 0 verwenden. Für die Zufallsschritte in g) Startwert 1 des Testgenerators, im Prüfbericht notieren |
| Testdurchführung | 1. a) ein Schritt `forward`+`left` (Prüffall F1). 2. b) ein Schritt `forward`+`right` (F5: am Schrittende läge `d_max` bei 1,999762). 3. c) Gegenprobe, ein Schritt `forward`+`right` (F9: höchster Wert 1,999927). 4. Ergänzend alle weiteren Prüffälle F1 bis F10 aus `simulation-entwurf-4.md`, 7 ausführen. 5. d) bis f) je ein Schritt `forward`+`right`. 6. g) Genauigkeitsprüfung nach 9.1 für alle Abbrüche aus a), b), e), F1 bis F6 und für mindestens 1.000 zufällig erzeugte Schritte nahe der Grenze. 7. h) In jeder unterstützten Umgebung `Math.sin` und `Math.cos` an mindestens 10.000 Winkeln zwischen −π und π mit Werten auf mindestens 30 Dezimalstellen vergleichen. |
| Erwartetes Ergebnis | a) Abbruch bei `τ* = 8,921750 ms`, `x = 0,078327`, `y = 5,393129`, `θ = 0,506636`. b) Abbruch bei `τ* = 1,325515 ms`, `x = 0,010388`, `y = 5,937404`, `θ = 0,203959`. c) kein Abbruch, `stepCount = 1`. d) kein Abbruch. e) Abbruch. f) beides zulässig. g) Der exakte Wert von `d_max` bei `τ*` liegt höchstens `5 · 10⁻¹³ m` unter und höchstens `10⁻¹² m` über 2,00 m. h) Abweichung höchstens `10⁻¹⁵`. |
| Bestehenskriterium | Bestanden, wenn a) und b) `aborted` mit `stepCount = 0` ergeben, das nachgerechnete `d_max` bei 2,00 m ± 10⁻⁶ m liegt, Lage und Zeitpunkt innerhalb der Toleranzen aus 6.7 stimmen, c) `running` bleibt, F1 bis F10 ihre Sollwerte liefern, d) `running` bleibt, e) `aborted` ergibt und g) und h) ohne Ausnahme eingehalten sind. f) wird nur festgehalten, weil der exakte Grenzkontakt Forschungsfrage FM-1 ist (D40). |
| Prüfebene und Stand | S; vollständig spezifiziert |

Grenzlagen für d) bis f), jeweils `x = 0`. Das Fahrzeug nähert sich der Grenze und kehrt nach rund 6,418 ms um. Die exakte Grenzlage ist `y = 5,935172507374188926…`, berechnet mit 34 Dezimalstellen.

| Variante | `y` zu Beginn, genau so eingeben | exakter höchster Wert gegenüber 2,00 m | Erwartung |
|---|---:|---:|---|
| d) unter der erlaubten Abweichung | 5,9351725073731885 | −1,0 · 10⁻¹² m | kein Abbruch |
| e) über der Erkennungsschwelle | 5,935172507377189 | +3,0 · 10⁻¹² m | Abbruch |
| f) Grenzkontakt im Rahmen der Zahlendarstellung | 5,9351725073741886 | −4 · 10⁻¹⁶ m | Abbruch oder kein Abbruch |

Zufällige Schritte in g): `θ` gleichverteilt von −π bis π, `v` von −5 bis +20, alle Kombinationen der fünf Eingaben. `y` wird so gewählt, dass die äußerste Ecke zu einem zufälligen Zeitpunkt im Schritt 2,00 m erreicht. Gewertet werden nur Schritte mit `τ* > 0`, weil ein Start jenseits der Grenze ausgenommen ist.

#### QA-40 – Drehung um den Mittelpunkt

| Information | Angabe |
|---|---|
| QA-ID | QA-40 |
| Zugehörige Anforderung | P1-007, P1-010; car 4.2, 4.6 |
| Testziel | Position und Drehung beziehen sich auf den geometrischen Mittelpunkt. |
| Ausgangsposition | `x = 0`, `y = 0` (A0) |
| Ausrichtung | `θ = 0`, parallel, Front vorwärts |
| Geschwindigkeit | 0 |
| Tastenstatus | Keine Eingabe aktiv |
| Simulationszeit | `t = 0`, `stepCount = 0` |
| Simulationszustand | `ready` |
| Zufalls-Seed | Nicht relevant, weil Stufe 1 keinen Zufall enthält; 0 verwenden |
| Testdurchführung | 1. `start`, 60 Schritte `forward`+`left`. 2. Nach jedem Schritt die vier Ecken nach car 4.2 aus `x`, `y`, `θ` berechnen. |
| Erwartetes Ergebnis | Nach 60 Schritten `x = 2,432712`, `y = 0,504683`, `θ = 0,388608`, `v = 5`. Ecken dann (x; y): vorne links 4,183408; 2,166967. Vorne rechts 4,846484; 0,547452. Hinten links 0,018940; 0,461914. Hinten rechts 0,682016; −1,157601. |
| Bestehenskriterium | Bestanden, wenn Lage und Ecken innerhalb der Prüftoleranzen aus 6.7 stimmen. Bei einem anderen Drehpunkt, zum Beispiel der Hinterachse, ergäbe dieselbe Eingabe eine andere Bahn des Mittelpunkts. |
| Prüfebene und Stand | S; vollständig spezifiziert |

### 9.3 Abgleich mit Produktanforderungen und technischen Regeln

Jede Anforderung ist mindestens einem QA-Fall zugeordnet, jeder QA-Fall mindestens einer Anforderung oder Regel. Die Zuordnung entspricht der Produktspezifikation, 8.2. QA-32 prüft die Nicht-Ziele in 3.2.

| Anforderung | QA-Fälle | Technische Regel |
|---|---|---|
| P1-001 | QA-01 | road 4.1 |
| P1-002 | QA-01, QA-15, QA-16 | road 4.1, 4.2; ui 4.3 |
| P1-003 | QA-01 | car 4.1; simulation 5.2 |
| P1-004 | QA-02, QA-03, QA-04, QA-07 | car 4.3; simulation 5.1; ui 4.1 |
| P1-005 | QA-09, QA-10 | car 4.3, 4.4 |
| P1-006 | QA-05, QA-08, QA-11 | car 4.3, 4.4 |
| P1-007 | QA-04, QA-07, QA-12, QA-13, QA-14, QA-40 | car 4.5 |
| P1-008 | QA-17, QA-18, QA-31 | road 4.3 |
| P1-009 | QA-19 | simulation 4.3 |
| P1-010 | QA-20, QA-21, QA-39, QA-40 | road 4.4; car 4.6; simulation 4.4, 4.5 |
| P1-011 | QA-20, QA-31 | ui 4.5 |
| P1-012 | QA-21, QA-22, QA-23 | simulation 4.1, 4.2; ui 4.4 |
| P1-013 | QA-21, QA-24 | simulation 4.6 |
| P1-014 | QA-26, QA-27 | ui 4.3 |
| P1-015 | QA-26, QA-28 | ui 4.4 |
| P1-016 | QA-29 | ui 4.6 |
| P1-017 | QA-30 | simulation 5.2; ui 4.7 |
| P1-018 | QA-25, QA-36 | simulation 4.7; ui 4.2 |
| P1-019 | QA-15, QA-16 | road 4.2; ui 4.3 |
| P1-020 | QA-26 | ui 4.3, 4.4, 4.8 |
| P1-021 | QA-02, QA-03, QA-11 | car 4.3, 4.4 |
| P1-022 | QA-33, QA-34 | car 4.3, 4.4 |
| P1-023 | QA-06, QA-34 | car 4.3 |
| P1-024 | QA-35 | ui 4.1 |
| P1-025 | QA-37 | simulation 5; ui 3 |
| P1-026 | QA-27, QA-38 | product 6.3; ui 4.8 |

Diese technischen Regeln haben in der Produktspezifikation keinen eigenen Prüfschritt. Sie werden mit den Akzeptanzkriterien der jeweiligen Datei geprüft:

| Regel | Prüfung |
|---|---|
| `offRoad` bei exakter Berührung (TV-11) | `road-entwurf-2.md`, 7, Nr. 7 |
| ungültige Befehle (TV-16) | `simulation-entwurf-4.md`, 7, Nr. 6 |
| unterschiedliche Seeds (TV-06) | Abschnitt 7, Nr. 3 |

Für die Widerspruchsfreiheit gilt: Gleiche Ausgangslage und gleiche Eingabe haben in allen Fällen denselben Sollwert. Das betrifft zum Beispiel QA-05 und QA-08, QA-09 und QA-02, QA-24 und QA-40 sowie QA-18 und QA-31.

### 9.4 Stand der 40 Fälle

| Einstufung | Anzahl |
|---|---:|
| vollständig spezifiziert | 40 |
| teilweise spezifiziert | 0 |
| offen | 0 |

| QA-ID | Titel | Ebene | Stand | Grund der Lücke |
|---|---|---|---|---|
| QA-01 | Straße und Fahrzeug | B | vollständig | – |
| QA-02 | Vorwärtsfahrt mit W und ↑ | S und B | vollständig | – |
| QA-03 | Rückwärtsfahrt mit S und ↓ | S und B | vollständig | – |
| QA-04 | Lenktasten sind gleichwertig | B | vollständig | – |
| QA-05 | Bremsen mit der Leertaste | S und B | vollständig | – |
| QA-06 | Gegensätzliche Eingaben | S | vollständig | – |
| QA-07 | Fahren und Lenken zugleich | S und B | vollständig | – |
| QA-08 | Bremse hat Vorrang | S | vollständig | – |
| QA-09 | Beschleunigen vorwärts | S | vollständig | – |
| QA-10 | Beschleunigen rückwärts | S | vollständig | – |
| QA-11 | Ausrollen und Bremsen im Vergleich | S | vollständig | – |
| QA-12 | Lenken im Stillstand und vorwärts | S | vollständig | – |
| QA-13 | Lenken rückwärts | S | vollständig | – |
| QA-14 | Drehrate nach Tempo | S | vollständig | – |
| QA-15 | Fünf Minuten vorwärts | S und B | vollständig | – |
| QA-16 | Fünf Minuten rückwärts | S und B | vollständig | – |
| QA-17 | `offRoad` an Außengrenze und Markierung | S | vollständig | – |
| QA-18 | Rückkehr auf die Fahrbahn | S | vollständig | – |
| QA-19 | Steuerbar neben der Fahrbahn | S | vollständig | – |
| QA-20 | Abbruchgrenze bei 0°, 30°, 45° und 90° | S und B | vollständig | – |
| QA-21 | Nach dem Abbruch | B | vollständig | – |
| QA-22 | Kein Start durch Tasten | B | vollständig | – |
| QA-23 | Pause und Fortsetzen | S und B | vollständig | – |
| QA-24 | Neustart stellt den Ausgangszustand her | S und B | vollständig | – |
| QA-25 | Fokusverlust während der Fahrt | B | vollständig | – |
| QA-26 | Browser und Mindestauflösung | B | vollständig | – |
| QA-27 | Fenstergröße während der Fahrt | B | vollständig | – |
| QA-28 | Sprache und Maus | B | vollständig | – |
| QA-29 | Geschwindigkeitsanzeige | B | vollständig | – |
| QA-30 | Richtungsanzeige | B | vollständig | – |
| QA-31 | Rote Markierung beim Verlassen und Zurückkehren | S und B | vollständig | – |
| QA-32 | Ausgeschlossene Funktionen | B | vollständig | – |
| QA-33 | Richtungswechsel | S | vollständig | – |
| QA-34 | Zweite Fahrtaste hinzunehmen | S | vollständig | – |
| QA-35 | Tastenbelegung ist vollständig sichtbar | B | vollständig | – |
| QA-36 | Fokusverlust in den übrigen Zuständen | B | vollständig | – |
| QA-37 | Anzeige stimmt mit der Simulation überein | B | vollständig | – |
| QA-38 | Unabhängig von der Bildrate | S und B | vollständig | – |
| QA-39 | Abbruch innerhalb eines Schritts | S | vollständig | – |
| QA-40 | Drehung um den Mittelpunkt | S | vollständig | – |
