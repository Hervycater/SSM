# Technische Spezifikation – Simulation

**Status: ENTWURF – Version 0.4.2 – NICHT FREIGEGEBEN**

**Dokument:** `specs/simulation-entwurf-4.md`  
**Vorgänger:** `specs/simulation-entwurf-3.md` (Version 0.3), unverändert erhalten  
**Geltungsbereich:** DriveSim, Ausbaustufe 1  
**Grundlage:** `specs/product-stufe-1.1.md` (Version 1.1), 5.6, 5.7, 6, 7.2; `docs/decisions.md`, D27 bis D30, D34 bis D36, D40, D41 und D45; Querschnittsregeln in `specs/product-entwurf-4.md`, Abschnitt 6; Geometrie in `specs/road-entwurf-2.md`; Bewegung in `specs/car-entwurf-2.md`. Kennzeichnungen siehe `specs/product-entwurf-4.md`, Abschnitt 2.

## Korrekturen in Version 0.4.2

Grundlage: D45 und Arbeitsauftrag des Projektinhabers vom 02.01.2027, „2-Meter-Abbruchverfahren für Ausbaustufe 1 abschließen“. Suchverfahren, Toleranzen, Prüffälle und Sollwerte sind unverändert.

| Stelle | Korrektur |
|---|---|
| 4.4, Schritt 3 | verweist auf das Verfahren und seine Grenzen |
| 4.5, Einordnung | Produktregel und technische Garantie getrennt; Zeile zu zeitlichen Aussagen |
| 4.5, Punkt 2 | keine Monotonie vorausgesetzt; Bedeutung von „gilt als frei“; Satz zur räumlichen Schranke |
| 4.5, Punkte 5 und 7 | zwei Fälle übersehener Übertritte mit räumlicher und zeitlicher Aussage |
| 4.5, Punkte 8 und 9 | G4, FM-1a und FM-1b, akzeptierte Einschränkung nach D45 |
| 7 | Aussagekraft von QA-39 erläutert |
| 8 | FM-1 und D45 eingetragen |

## Korrekturen in Version 0.4.1

Grundlage: Arbeitsauftrag des Projektinhabers vom 02.01.2027, „Letzte Korrekturen“.

| Stelle | Korrektur |
|---|---|
| 4.5, Einordnung und Punkt 7 | vorzeitige Auslösung vom exakten Grenzkontakt getrennt |
| 4.5, Punkt 9 | neu: Entscheidung, Herleitung, Voraussetzungen, Prüfung und Abgrenzung der vorzeitigen Auslösung |
| 7, 8 | Verweise ergänzt |

## Änderungen von Version 0.3 zu 0.4

Nur die Nummern der Fragen (TF) und die Verweise wurden angepasst. Regeln, Vorschläge, Werte und QA-Fälle sind inhaltlich unverändert. Die inhaltlichen Änderungen von Version 0.2 zu 0.3 stehen in der Vorgängerdatei.

| Stelle | Änderung |
|---|---|
| 4.3 | TV-17: TF-13 statt TF-05 |
| 4.8 | TF-14 statt TF-13 |
| 8 | TF-05 in TF-05 und TF-13 getrennt; Prüfstart: TF-14 statt TF-13 |
| Verweise | auf die aktuellen Fassungen umgestellt |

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

Halten, Loslassen, Zusammenführen und Vorrang: **[P: 4.2]**, Umsetzung in `car-entwurf-2.md`, 4.3 und 4.5. Außerhalb der Fahrbahn gelten bis zum Abbruch dieselben Regeln. **[P: 5.7, D7]**

**[TV-16]** Die Oberfläche meldet mit `setInput` immer alle fünf Eingaben zusammen. Die Meldung ersetzt die vorige vollständig und gilt ab dem nächsten Schritt. Eingaben werden in jedem Zustand angenommen; eine Wirkung haben sie nur in `running`.

**[TV-17]** **[E: TF-13]** Gehaltene Tasten bleiben aktiv, solange sie gedrückt sind, auch über Start, Pause, Fortsetzen und Neustart hinweg. Wer W hält und „Start“ drückt, fährt sofort los. Einzige Ausnahme ist der Fokusverlust: Er setzt alle Eingaben zurück. **[P: 6.4]**

### 4.4 Ablauf eines Zeitschritts

**[TV-18]** `step()` in `running` arbeitet in dieser Reihenfolge:

1. Zuletzt gemeldete Eingabe für den ganzen Schritt übernehmen.
2. Bewegungsbahn nach `car-entwurf-2.md`, 4.4 bis 4.6 bestimmen.
3. Abbruchzeitpunkt `τ*` mit dem Verfahren in 4.5 suchen. Ziel ist der erste Zeitpunkt mit `d_max ≥ 2,00 m`; was das Verfahren davon garantiert, steht in 4.5, Punkte 5, 7 und 8.
4. Ohne Abbruch: Lage und Geschwindigkeit für `τ = Δt` übernehmen, Schrittzahl um 1 erhöhen.
5. Mit Abbruch: Lage und Geschwindigkeit für `τ*` übernehmen, Zeit auf `n · Δt + τ*` setzen, Zustand `aborted`. Der Rest des Schritts wird nicht ausgeführt.
6. `θ` normieren, `offRoad`, `dMax`, Drehrate und Bewegungsrichtung aus der übernommenen Lage bestimmen.

Befehle werden nacheinander und nie während eines Schritts verarbeitet.

### 4.5 Erkennen des Abbruchs im Zeitschritt

#### Verbindliche Vorgaben

- Abbruch am ersten Zeitpunkt mit `d_max(t) ≥ 2,00 m`, auch innerhalb eines Schritts. **[P: 5.7, D28, D30]**
- Das Fahrzeug ist ein Rechteck. Sein geometrischer Mittelpunkt ist der Bezugspunkt für Bewegung und Drehung. **[P: 5.5, D29]**
- Gemessen wird an allen vier Ecken, senkrecht zur jeweiligen äußeren Fahrbahngrenze. **[P: 5.7, D27]**
- Das Fahrzeug bleibt in der Lage, die es zum ermittelten Zeitpunkt auf der berechneten Bahn hat. Keine nachträgliche Korrektur. **[P: 5.7, D28]**

#### Einordnung vorweg

**Produktregel und technische Garantie** sind zu unterscheiden:

| | Inhalt | Grundlage |
|---|---|---|
| **Produktregel** | Abbruch am ersten Zeitpunkt mit `d_max(t) ≥ 2,00 m` | D28, D30, unverändert |
| **Technische Garantie** | Räumliche Fehlergrenzen dieses Abschnitts. Eine allgemeine zeitliche Grenze gegenüber dem ersten exakten Erreichen von 2,00 m gibt es nicht | Nachweis in diesem Abschnitt, D40 |
| **Akzeptierte Einschränkung** | Die Lücke zwischen beiden ist für Ausbaustufe 1 als technische Einschränkung akzeptiert und hält die Umsetzung nicht auf | D45, im Folgenden **[E: D45]** |

Die Einschränkung ändert weder die Produktregel noch die Abbruchschwelle.

Der Nachweis in diesem Abschnitt ist ein **numerischer Nachweis mit hergeleiteter Fehlergrenze**. Er ist kein mathematisch exakter Nachweis für jede denkbare Bewegung. Drei Arten von Aussagen werden unterschieden:

| Art | Was sie hier umfasst | Gültigkeit |
|---|---|---|
| **A – mathematisch exakt bewiesen** | Hilfssatz über den Bereich zwischen zwei Zeitpunkten; Schranke `M`; Satz, dass das Verfahren den ersten Rasterpunkt mit berechnetem `U ≥ G` findet, sofern die Fehlerschranke gilt | unter den genannten Voraussetzungen ohne Ausnahme |
| **B – numerisch mit hergeleiteter Fehlergrenze** | Jeder Übertritt von mehr als `2 · 10⁻¹² m` wird erkannt; die Halteposition liegt höchstens `10⁻¹² m` über der Grenze; ein vorzeitiger Abbruch liegt höchstens `5 · 10⁻¹³ m` darunter (Punkt 9) | je Zeitschritt, unter den Annahmen A1 bis A4 |
| **C – nicht vollständig abgesichert** | Bahnen, deren höchster Wert 2,00 m genau erreicht oder um höchstens `2 · 10⁻¹² m` übersteigt, darunter der exakte Grenzkontakt zwischen zwei Prüfzeitpunkten | keine Garantie, siehe Punkte 7 und 8 |
| **zeitliche Aussagen** | Die Grenzen unter B sind räumlich. Eine Verzögerung kleiner als `δ` ist nur bei mehreren Übertritten im selben kleinsten Bereich bewiesen | sonst keine allgemeine Schranke, siehe Punkt 5 |

Eine universelle Garantie „jeder Kontakt mit exakt 2,00 m wird erkannt“ wird **nicht** gegeben, weil sie nicht nachgewiesen ist.

#### 1. Mathematischer Ansatz

Warum einfache Verfahren nicht genügen:

- Eine Prüfung nur am Schrittende hält bis zu rund 0,34 m zu spät an und übersieht kurze Übertritte. Dieselbe Größenordnung nennt die Analyse zu O1-001.
- Auch zusätzliche feste Messpunkte im Schritt lassen Lücken. Zwischen zwei Punkten kann `d_max` kurz 2,00 m erreichen und wieder sinken, zum Beispiel beim Gegenlenken nahe der Grenze.

Nötig ist deshalb eine Aussage über den gesamten Bereich zwischen zwei Messpunkten.

Für jede der vier Ecken und beide Seiten wird `u(τ) = y_i(τ)` beziehungsweise `u(τ) = −y_i(τ)` betrachtet. Das sind acht Funktionen. Der Abbruch ist erreicht, sobald eine davon `G = W/2 + 2,00 m = 7,25 m` erreicht (`road-entwurf-2.md`, 4.4).

**Hilfssatz (Art A).** Ist `u'` auf `[a, b]` stetig und außer an endlich vielen Stellen `|u''| ≤ M`, dann gilt für jedes `τ` in `[a, b]`:

```text
u(τ) ≤ max(u(a), u(b)) + M · (b − a)² / 8
```

*Beweis.* Sei `g(τ)` die Gerade durch `(a, u(a))` und `(b, u(b))` und `q(τ) = M/2 · (τ − a) · (b − τ)`. Dann ist `h = u − g − q` an beiden Rändern null und hat eine stetige erste Ableitung. Wegen `h'' = u'' + M ≥ 0` nimmt `h'` nicht ab, `h` ist also konvex und damit auf `[a, b]` höchstens null. Folglich ist `u ≤ g + q`. `g` ist höchstens der größere Randwert, `q` höchstens `M · (b − a)² / 8`. ∎

Die Voraussetzungen sind mit E1 und E2 aus `car-entwurf-2.md`, 4.7 für den ganzen Schritt erfüllt, mit `M = 32 m/s²`.

#### 2. Such- und Prüfstrategie

**[TV-19]** `U(τ)` ist der größte der acht Werte bei `τ`, berechnet mit der Bahn aus `car-entwurf-2.md`, 4.6. `ρ = 10⁻¹² m` ist eine Reserve für Rechenfehler. Der Schritt ist in `2²⁰` gleiche kleinste Bereiche der Länge `δ = Δt / 2²⁰` geteilt; ihre Randpunkte `τ_j = j · δ` heißen Rasterpunkte.

1. Ist `U(0) ≥ G`, ist `τ* = 0`. Steht das Fahrzeug während des ganzen Schritts, endet die Prüfung hier, weil sich die Lage nicht ändert.
2. Sonst wird der Bereich `[0, Δt]` untersucht:
   - **Frei:** Ist `max(U(a), U(b)) + M · (b − a)²/8 + ρ < G`, gibt es in `[a, b]` keinen Übertritt.
   - **Teilen:** Sonst wird der Bereich halbiert. Zuerst wird die linke Hälfte vollständig untersucht, die rechte nur, wenn links kein Übertritt gefunden wurde.
   - **Kleinster Bereich:** Nach 20 Halbierungen wird nicht weiter unterteilt. Ist `U(b) ≥ G`, wird der Abbruch in diesem Bereich eingegrenzt. Sonst gilt er als frei. Anders als bei der Prüfung „Frei“ ist damit nicht bewiesen, dass er keinen Übertritt enthält. Ein Übertritt bis zur Höhe aus dem Satz zur räumlichen Schranke ist möglich.
3. Im gefundenen kleinsten Bereich wird mit 24 weiteren Halbierungen zwischen einem Punkt mit `U < G` und einem Punkt mit `U ≥ G` eingegrenzt. `τ*` ist der zuletzt gefundene Punkt mit `U ≥ G`. Die Halbierungen setzen nur `U < G` am Anfang und `U ≥ G` am Ende voraus. Sie setzen keine Monotonie voraus. Sie finden nicht zwingend den ersten kontinuierlichen Grenzübertritt.

Die Halteposition ist die Bahn bei `τ*`. Sie wird nicht verschoben und nicht auf 2,00 m gerundet. Ein Abbruch erfolgt nie, solange der berechnete Wert unter `G` liegt.

**Satz (Art A, sofern die Fehlerschranke aus Punkt 6 gilt).** Das Verfahren findet den ersten Rasterpunkt `τ_j` mit `U(τ_j) ≥ G`, oder es stellt richtig fest, dass es in diesem Schritt keinen gibt.

*Beweis.* Sei `[a, b]` als „frei“ eingestuft. Der exakte Wert überschreitet an den Rändern die berechneten Werte höchstens um `ρ/2`. Nach dem Hilfssatz liegt er im ganzen Bereich höchstens bei `max(U(a), U(b)) + ρ/2 + M · (b − a)²/8`. Der berechnete Wert an jedem Rasterpunkt darin liegt höchstens noch einmal `ρ/2` darüber, also unter `G`. Freie Bereiche enthalten damit keinen gesuchten Rasterpunkt. In kleinsten Bereichen wird der rechte Randpunkt direkt geprüft, der linke gehört zum Bereich davor oder ist `τ = 0`. Weil die linke Hälfte immer vollständig vor der rechten untersucht wird, ist der erste gefundene Punkt der erste überhaupt. Die Zahl der Bereiche ist endlich, das Verfahren endet also immer. ∎

**Satz zur räumlichen Schranke (Art B, ohne Monotonie).** Unter A1 bis A4 und mit der Fehlerschranke aus Punkt 6 liegt der exakte Wert vor dem letzten Punkt der Halbierungen mit `U < G` weniger als rund `5,01 · 10⁻¹³ m` über 2,00 m. Ohne Abbruch gilt das für den ganzen Schritt. Bei `τ*` liegt er höchstens `5 · 10⁻¹³ m` unter 2,00 m. Ausgenommen ist ein Start jenseits der Grenze.

*Beweis.* In Bereichen, die durch „Frei“ ausgeschlossen sind, bleibt jeder exakte Wert unter `G`. In jedem anderen übergangenen kleinsten Bereich und vor dem letzten Punkt mit `U < G` im gefundenen Bereich ist `U` an beiden Rändern kleiner als `G`, der exakte Wert dort also kleiner als `G + ρ/2`. Nach dem Hilfssatz kommt dazwischen höchstens `M · δ²/8` hinzu. Der untere Wert folgt aus `U(τ*) ≥ G` und Punkt 6. ∎

Die Zeile „Frei“ darf mit `U` gerechnet werden: Jede Einzelfunktion ist an den Rändern höchstens `U(a)` beziehungsweise `U(b)`. Der Hilfssatz wird nie auf das Maximum selbst angewendet.

| Fall | Warum abgedeckt |
|---|---|
| Beschleunigen mit Lenken | `M` enthält veränderliche Geschwindigkeit und Drehrate |
| Bremsen bis zum Stillstand mit Lenken | E1 und E2 gelten über die Abschnittsgrenze beim Stillstand hinweg |
| Rückwärtsfahrt mit Lenken | eigene Schranke in E2, kleiner als `M` |
| Richtungswechsel und 40-%-Punkt im Schritt | wie beim Stillstand, E1 und E2 |
| kurzes Überschreiten und Zurückkehren um mehr als `2 · 10⁻¹² m` | Hilfssatz gilt für den ganzen Bereich, nicht nur für Messpunkte |
| Wechsel der maßgeblichen Ecke | alle acht Funktionen werden einzeln abgeschätzt |
| beide Außengrenzen | beide Vorzeichen sind in den acht Funktionen enthalten |
| exakter Grenzkontakt | nur mit Einschränkung, siehe Punkt 7 |

#### 3. Zeitliche Auflösung

| Größe | Wert | Bedeutung |
|---|---:|---|
| Zeitschritt `Δt` | 1/60 s ≈ 1,67 · 10⁻² s | Takt der Simulation (TV-04) |
| kleinster Suchbereich `δ = Δt / 2²⁰` | ≈ 1,6 · 10⁻⁸ s | Abstand der Rasterpunkte; so fein wird nach Übertritten gesucht |
| Eingrenzung `δ / 2²⁴` | ≈ 9,5 · 10⁻¹⁶ s | Genauigkeit, mit der ein gefundener Durchgang festgelegt wird |

Die `1,6 · 10⁻⁸ s` sind also eine **Suchauflösung**. Sie sind weder der Zeitfehler des Abbruchs noch eine Fehlergrenze in Metern.

#### 4. Herleitung der Genauigkeitsgrenze

Die `2 · 10⁻¹² m` sind die Höhe, ab der ein Übertritt des exakten Werts über 2,00 m sicher erkannt wird. Sie ergeben sich so:

1. Das Verfahren meldet für einen Schritt keinen Abbruch. Dann ist nach dem Satz an jedem Rasterpunkt der berechnete Wert unter `G`.
2. Der exakte Wert liegt dort höchstens `ρ/2 = 5 · 10⁻¹³ m` höher (Punkt 6).
3. Zwischen zwei Rasterpunkten kann der exakte Wert nach dem Hilfssatz höchstens um `M · δ²/8 = 32 · (1,6 · 10⁻⁸)²/8 ≈ 10⁻¹⁵ m` höher liegen.
4. Zusammen sind das höchstens rund `5,01 · 10⁻¹³ m` über 2,00 m.

Zugesichert wird der gerundete, rund vierfach größere Wert `2 · 10⁻¹² m`. Daraus folgt (Art B):

- **N1.** Liegt der exakte `d_max` irgendwo im Schritt um mehr als `2 · 10⁻¹² m` über 2,00 m, wird abgebrochen.
- **N2.** `τ*` liegt an einem Punkt mit berechnetem `d_max ≥ 2,00 m`, und zwar höchstens `10⁻¹² m` darüber. Ausgenommen ist ein Start jenseits der Grenze.
- **N3.** Ein Übertritt, bei dem beide Schrittenden unter 2,00 m liegen, ist höchstens `M · Δt²/8 ≈ 1,11 mm` hoch. Das ist die Größe der Fälle, die eine Prüfung nur am Schrittende verpassen würde.

`5,01 · 10⁻¹³ m` ist also die hergeleitete größte Höhe eines übersehenen Übertritts. `2 · 10⁻¹² m` ist die zugesicherte, gröbere Erkennungsgrenze. Beide sind räumlich.

Technische Einordnung: `2 · 10⁻¹² m` ist weniger als der Durchmesser eines Atoms und 500-mal kleiner als die zugesicherte Rechentoleranz `ε_sim = 10⁻⁹ m` (`product-entwurf-4.md`, 6.7). Die Toleranz ändert die Abbruchbedingung `d_max ≥ 2,00 m` nicht.

#### 5. Zusammenhang zwischen zeitlicher Auflösung und räumlichem Fehler

Die beiden Größen hängen auf zwei verschiedene Arten zusammen:

| Frage | Zusammenhang | Ergebnis |
|---|---|---:|
| Wie hoch kann ein Übertritt **zwischen** zwei Rasterpunkten sein, wenn beide darunter liegen? | quadratisch: `M · δ²/8` | ≈ 10⁻¹⁵ m |
| Wie weit kann sich eine Ecke in `δ` bewegen? | linear: höchstens `21,9 m/s · δ` | ≈ 3,5 · 10⁻⁷ m |

Ohne die Eingrenzung in Schritt 3 läge die Halteposition also bis zu `3,5 · 10⁻⁷ m` über der Grenze. Mit den 24 weiteren Halbierungen sind es rechnerisch `21,9 · 9,5 · 10⁻¹⁶ ≈ 2 · 10⁻¹⁴ m` zuzüglich Rechenfehler.

Eine feinere Suche verkleinert nur den ersten Wert. Er ist schon rund 500-mal kleiner als der Anteil der Rechenfehler. Eine feinere zeitliche Auflösung allein verbessert die Genauigkeitsgrenze deshalb praktisch nicht.

**Zeitpunkt.** Für den Zeitpunkt gibt es keine einheitliche Schranke. Nähert sich die Ecke der Grenze mit der seitlichen Geschwindigkeit `w`, entspricht ein räumlicher Fehler von `10⁻¹² m` einem Zeitfehler von rund `10⁻¹² m / w`. Bei fast paralleler Annäherung geht `w` gegen null, und der Zeitfehler kann größer als `δ` oder sogar als ein Schritt werden. Die räumliche Aussage N1 bleibt davon unberührt.

**Verzögerung gegenüber dem ersten Übertritt.** Zwei Fälle sind zu trennen:

| Fall | Räumliche Höhe des übersehenen Übertritts | Zeitliche Verzögerung |
|---|---|---|
| 1: mehrere Übertritte im selben kleinsten Bereich | unter rund `5,01 · 10⁻¹³ m` | kleiner als `δ`, bewiesen |
| 2: früherer Übertritt in einem nur als frei geltenden kleinsten Bereich | unter rund `5,01 · 10⁻¹³ m` | **keine allgemeine Schranke**; der Abbruch kann in einem späteren Schritt erfolgen oder ausbleiben |

Aus der kleinen räumlichen Höhe folgt keine kurze Verzögerung. Die Einschränkung in Fall 2 ist für Ausbaustufe 1 akzeptiert und kein Hindernis für die Umsetzung. **[E: D45]** Beispiele und Herleitung stehen im Prüfbericht „die letzten 24 Halbierungen“, Fassung 2, in `reports/product-manager-berichte.md`, Eintrag `2027-01-02_14-21_product-manager_pruefbericht-abbruch-praezisieren`.

#### 6. Rundungsfehler

Der berechnete Wert `U` weicht vom mathematisch exakten Wert der Bahn dieses Schritts höchstens um `ρ/2 = 5 · 10⁻¹³ m` ab:

| Quelle | Schranke |
|---|---:|
| Gauß-Formel, hergeleitet in `car-entwurf-2.md`, 4.6 | 10⁻¹³ m |
| Rundung der Position: Zuwachs je Schritt höchstens 0,34 m, rund 30 Rechenschritte mit relativem Fehler 1,2 · 10⁻¹⁶ | 2 · 10⁻¹⁵ m |
| Fehler des Winkels bis 5 · 10⁻¹⁵ rad und von Sinus und Kosinus bis 10⁻¹⁵, Hebelarm höchstens 2,42 m zuzüglich 0,34 m | 2 · 10⁻¹⁴ m |
| Addition der Ecken bei Werten unter 16 m | 10⁻¹⁴ m |
| Summe | unter 1,4 · 10⁻¹³ m |

Die Reserve `ρ` wird beim Ausschließen eines Bereichs aufgeschlagen. Rundungsfehler können deshalb nicht dazu führen, dass ein Rasterpunkt mit berechnetem `U ≥ G` übergangen wird. Die Anfangslage eines Schritts ist der gespeicherte Zustand und gilt als exakt; was das für ganze Fahrten heißt, steht in Punkt 8.

#### 7. Exakter Grenzkontakt

**Liegt der Kontakt auf einem Rasterpunkt** und wird dort `U = G` berechnet, wird abgebrochen, weil 2,00 m genügt (D30). Das gilt insbesondere am Anfang eines Schritts und für ein stehendes Fahrzeug. Die Prüffälle F7 und F10 prüfen das mit Lagen, die ohne Rundungsfehler darstellbar sind.

**Liegt der Kontakt zwischen zwei Rasterpunkten**, kommt es darauf an, was danach geschieht:

| Verlauf des exakten Werts | Erkannt? |
|---|---|
| steigt nach dem Kontakt um mehr als `2 · 10⁻¹² m` über 2,00 m | **ja**, nach N1 |
| berührt genau 2,00 m und sinkt sofort wieder | **nicht zuverlässig.** Beide benachbarten Rasterpunkte können rechnerisch unter 2,00 m liegen; dann läuft die Simulation weiter |
| übersteigt 2,00 m um höchstens `2 · 10⁻¹² m` und sinkt wieder | **nicht zuverlässig**, aus demselben Grund |
| übersteigt 2,00 m um höchstens `2 · 10⁻¹² m`, sinkt wieder und steigt später erneut darüber | Der erste Übertritt wird **nicht zuverlässig** erkannt. Der spätere wird sicher erkannt, wenn er um mehr als `2 · 10⁻¹² m` steigt. Zur Verzögerung siehe Punkt 5 |
| bleibt um weniger als `5 · 10⁻¹³ m` unter 2,00 m | Ein Abbruch ist durch Rundung möglich, obwohl der exakte Wert die Grenze nicht erreicht. Das ist die akzeptierte vorzeitige Auslösung, siehe Punkt 9 |

Die Antwort auf die Frage, ob ein exakter Grenzkontakt zwischen zwei Prüfzeitpunkten zuverlässig erkannt wird, lautet also: **nein**. Zuverlässig erkannt wird er nur, wenn `d_max` danach um mehr als `2 · 10⁻¹² m` weiter steigt.

#### 8. Einschränkungen und Grenzfälle

Annahmen des Verfahrens:

- A1: Die Eingabe ist im Schritt gleichbleibend (TV-13).
- A2: Die Straße ist gerade (D9). Für Kurven gilt weder die Messung noch der Nachweis.
- A3: `M` passt zu Maßen und Fahrwerten. Bei Änderungen ist `M` neu zu berechnen.
- A4: Sinus und Kosinus der Laufzeitumgebung sind auf `10⁻¹⁵` genau. Der JavaScript-Standard schreibt keine Genauigkeit vor. Die Annahme ist deshalb für jede unterstützte Umgebung durch Vergleich mit genauen Werten zu prüfen; sie lässt sich nicht allgemein beweisen. Selbst bei zehnfach größerem Fehler bliebe die Summe unter `ρ/2`.

Nicht abgesichert sind:

- **G1 – Kontakt im Band um 2,00 m**, siehe Punkt 7.
- **G2 – Ganze Fahrten gegenüber der gedachten exakten Fahrt.** Der Nachweis gilt je Schritt ab dem gespeicherten Zustand. Über viele Schritte sammeln sich kleinste Abweichungen an; dafür ist hier keine Schranke hergeleitet. Die berechnete Fahrt ist die maßgebliche, denn D28 spricht von der „berechneten Bewegungstrajektorie“.
- **G3 – Umsetzung im Programm.** Nachgewiesen ist das Verfahren, nicht ein Programm. Ob die spätere Umsetzung ihm entspricht, müssen Tests zeigen.
- **G4 – Erster kontinuierlicher Übertritt.** Es ist nicht garantiert, dass `τ*` der erste exakte Übertritt ist (Punkt 5). Das ist eine Grenze des Nachweises und keine Änderung der Produktregeln: D28 verlangt weiterhin den ersten Zeitpunkt, D30 weiterhin den Abbruch bei `d_max(t) ≥ 2,00 m`. Für Ausbaustufe 1 ist sie akzeptiert. **[E: D45]**

**Warum eine vollständige Garantie mit diesem Verfahren nicht möglich ist:** Berechnet wird mit Zahlen endlicher Genauigkeit. Liegt der exakte höchste Wert näher an 2,00 m als der Rechenfehler, unterscheidet die Rechnung „genau erreicht“ nicht von „knapp verfehlt“. Mehr Halbierungen oder mehr Nachkommastellen verkleinern dieses Band, beseitigen es aber nicht.

**Forschungsfrage FM-1 (offen, nicht Teil der Umsetzung von Stufe 1):**

- **FM-1a – Ob:** Lässt sich für alle Bahnen, auch bei exakter Berührung, entscheiden, ob 2,00 m erreicht wird?
- **FM-1b – Wann:** Lässt sich für alle Bahnen der erste Zeitpunkt bestimmen, zu dem 2,00 m erreicht wird, oder die Verzögerung des Abbruchs ihm gegenüber begrenzen? Für das beschriebene Verfahren ist die Antwort nein. Offen ist, ob ein anderes Verfahren das leisten kann.

FM-1 ist für spätere Ausbaustufen oder projektübergreifende Forschung festgehalten. Weitere Untersuchungen oder andere Suchverfahren sind keine Voraussetzung für die Fertigstellung von Ausbaustufe 1. **[E: D45]**

#### 9. Akzeptierte vorzeitige Auslösung

**Entscheidung** **[E: Toleranz]**: Der Projektinhaber akzeptiert eine vorzeitige Abbruchauslösung innerhalb der hergeleiteten Fehlergrenze. Das ist eine technische Einschränkung der Umsetzung. Die Produktregel D30 bleibt unverändert: Abbruch bei `d_max(t) ≥ 2,00 m`. Andere oder größere Abweichungen sind damit nicht erlaubt.

**Aussage.** Meldet die Simulation bei `τ*` einen Abbruch, liegt der exakte Wert dort höchstens `5 · 10⁻¹³ m` unter 2,00 m.

**Herleitung.** Ein Abbruch setzt voraus, dass der berechnete Wert `U(τ*) ≥ G` ist (Punkt 2). Nach Punkt 6 weicht `U` vom exakten Wert höchstens um `E` ab. Der exakte Wert ist deshalb mindestens `G − E`. Die Suchauflösung `δ` spielt dabei keine Rolle, weil nur der Wert an diesem einen Punkt zählt.

| Größe | Wert | Art |
|---|---:|---|
| hergeleitete Schranke für `E`, Summe aus Punkt 6 | 1,4 · 10⁻¹³ m | numerisch hergeleitet, unter den Voraussetzungen unten |
| zugelassene Grenze `ρ/2` | 5 · 10⁻¹³ m | gerundet nach oben, rund 3,5-facher Abstand zur hergeleiteten Schranke |
| größte beobachtete vorzeitige Abweichung | 1,3 · 10⁻¹⁵ m | Messwert aus einer Stichprobe, kein Beweis |

**Prüfung der Angabe `5 · 10⁻¹³ m`.** Die Angabe stammt aus diesem Entwurf, nicht aus dem Bericht des Simulations-Agenten zu O1-001. Sie wurde nicht ungeprüft übernommen: Die Summe in Punkt 6 wurde nachgerechnet, und das Verfahren wurde mit einer zweiten Rechnung auf 34 Dezimalstellen verglichen.

| Vergleichsrechnung | Ergebnis |
|---|---|
| 4.000 zufällige Schritte nahe der Grenze, 3.967 Abbrüche einschließlich Starts jenseits der Grenze | größte Abweichung von `U` 1,6 · 10⁻¹⁵ m; frühester Abbruch 1,3 · 10⁻¹⁵ m unter 2,00 m |
| 1.800 Läufe um 150 Umkehrpunkte nahe 2,00 m | 98 vorzeitige Abbrüche, höchstens 1,0 · 10⁻¹⁵ m darunter; kein Abbruch bei höchsten Werten um `5 · 10⁻¹³ m` oder mehr unter 2,00 m |
| Sinus und Kosinus an 20.000 Winkeln, Node.js 22 | größter Fehler 9 · 10⁻¹⁷ |

Die Grenze ist damit als obere Schranke bestätigt, soweit die Voraussetzungen gelten. Die tatsächlichen Abweichungen sind viel kleiner.

**Voraussetzungen und Grenzen:**

- Es gelten A1 bis A4. Besonders A4 ist je Umgebung zu prüfen.
- Gerechnet wird mit Zahlen doppelter Genauigkeit und mit den Formeln aus `car-entwurf-2.md`, 4.6. Eine andere Umsetzung braucht eine eigene Herleitung.
- Verglichen wird mit der exakten Bahn desselben Schritts ab dem gespeicherten Zustand. Für die über eine ganze Fahrt angesammelte Abweichung gilt die Grenze nicht (G2).
- Die Grenze ist räumlich. Wie viel früher der Abbruch **zeitlich** liegt, ist nicht einheitlich begrenzt (Punkt 5). Kehrt das Fahrzeug knapp unter 2,00 m um, hätte es die Grenze ohne Abbruch gar nicht erreicht.

**Prüfung durch QA:** QA-39, Teile d) bis h), in `product-entwurf-4.md`, 9.2. Eine Überschreitung von `5 · 10⁻¹³ m` ist ein Befund.

**Abgrenzung zur Forschungsfrage FM-1:**

| | Vorzeitige Auslösung | Exakter Grenzkontakt (FM-1) |
|---|---|---|
| Was geschieht | Abbruch, obwohl der exakte Wert knapp unter 2,00 m liegt | möglicherweise kein Abbruch oder ein Abbruch erst bei einem späteren Übertritt, obwohl der exakte Wert 2,00 m schon erreicht hat; die Verzögerung ist nicht allgemein begrenzt |
| Größe | höchstens `5 · 10⁻¹³ m` darunter | Übertritt von höchstens `2 · 10⁻¹² m` |
| Stand | hergeleitet begrenzt und akzeptiert **[E: Toleranz]** | Forschungsfrage offen (D40); Einschränkung für Stufe 1 akzeptiert **[E: D45]** |
| Prüfbar | ja, mit klarem Ergebnis | nur festzuhalten, kein Sollwert |

Die Akzeptanz der vorzeitigen Auslösung löst die Forschungsfrage nicht.

#### Rechnerischer Beleg zusätzlich zum Nachweis

Eine Vergleichsrechnung des Product Managers mit 40.000 zufälligen Schritten nahe der Grenze fand jeden der Übertritte, die eine Abtastung mit 401 Punkten zeigte. Darunter waren 150 Fälle, in denen `d_max` am Schrittende wieder unter 2,00 m lag. Die Halteposition lag höchstens 2 · 10⁻¹⁴ m über 2,00 m. Nötig waren höchstens rund 1.000 Lageberechnungen in einem Schritt, in den allermeisten Schritten genügen zwei. Eine solche Stichprobe stützt den Nachweis, ersetzt ihn aber nicht.

Ein anderes Verfahren ist zulässig, wenn es dieselben Zusicherungen aus `product-entwurf-4.md`, 6.7 erfüllt und für den Bereich zwischen Messpunkten einen gleichwertigen Nachweis führt.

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
- Er ist die technische Test-Schnittstelle für Ausgangslagen und wird nur beim direkten Aufruf der Simulation verwendet. Die Oberfläche bietet ihn nicht an. **[E: TF-14]**
- Jeder zahlenmäßige Prüfschritt beginnt entweder im Ausgangszustand nach 4.6 oder in einem Prüfstart, der in Abschnitt 7 oder in `product-entwurf-4.md`, 9.2 genannt ist.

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
| `car.offRoad` | `road-entwurf-2.md`, 4.3 | `true`, `false` |
| `car.dMax` | `road-entwurf-2.md`, 4.4 | m |
| `abort` | `null` oder `{ time, side }` | s; `left`, `right`, `both` |

Für `aborted` nennt `stepCount` die Zahl der vollständigen Schritte, `time` den Abbruchzeitpunkt.

### 5.3 Trennung von Simulation und Oberfläche

Die Simulation allein berechnet Bewegung, Tempo, Bewegungsrichtung, `offRoad` und Abbruch. **[P: 7.2]** Sie weiß nichts von Tasten, Schaltflächen, Farben oder Bildrate. Wann wie viele Schritte aufgerufen werden, bestimmt die Oberfläche nach `ui-entwurf-4.md`, 4.8; das Ergebnis eines Schritts hängt davon nicht ab.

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
7. Die folgenden Prüffälle liefern die Sollwerte innerhalb der Prüftoleranzen aus `product-entwurf-4.md`, 6.7. (QA-20, QA-39, QA-40)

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

### Ausgangsbedingungen für QA-Fälle

Ausgangslagen, Abläufe und Sollwerte aller 40 QA-Fälle stehen in `product-entwurf-4.md`, 9.2. Die Prüffälle F1 bis F10 gehören zu QA-39. Dort steht auch die Prüfung der Fehlergrenze aus 4.5, Punkt 9.

**Aussagekraft von QA-39.** Prüffälle, Ausgangsbedingungen und Sollwerte sind unverändert. Diese Erläuterung enthält keine neue Anforderung.

- Das Testziel „am ersten Zeitpunkt“ bezieht sich auf die konkreten Prüffälle. Bei F1 bis F6 überquert die Ecke die Grenze deutlich (rechnerisch mit mindestens 0,03 m/s). Deshalb sind dort Lage und Zeitpunkt mit Sollwerten prüfbar.
- Teil f) hält nur fest, was bei exakter Berührung geschieht. Teil g) prüft nur räumlich.
- Ein bestandener Test belegt nicht, dass das Verfahren für jede Bahn den ersten kontinuierlichen Übertritt findet. Diese Grenze ist nach D45 akzeptiert und für sich allein kein Befund.

## 8. Offene Punkte

- **Forschungsfrage FM-1 (exakter Grenzkontakt und erster Zeitpunkt):** offen für spätere Ausbaustufen oder projektübergreifende Forschung, siehe 4.5, Punkte 5 und 7 bis 9. Sie hält die Umsetzung der Stufe 1 nicht auf (D40, D45).

Beantwortet sind:

- **[TF-05], beantwortet:** Der gehaltene Richtungswechsel wirkt nach vollständigem Abbremsen (`car-entwurf-2.md`, 4.3).
- **[TF-06], beantwortet:** Das Tempo bleibt bei Pause und Abbruch erhalten.
- **[TF-07], beantwortet:** Der numerische Nachweis mit hergeleiteter Fehlergrenze für die berechnete Bewegungsbahn genügt für Ausbaustufe 1. Die Frage zum exakten Grenzkontakt ist Forschungsmeilenstein FM-1 und ein projektübergreifendes Learning (D40, überarbeitete Fassung vom 02.01.2027).
- **Zeitliche Einschränkung des Abbruchverfahrens, entschieden:** Die räumliche Genauigkeit genügt für Ausbaustufe 1. Dass es im Fall 2 aus 4.5, Punkt 5 keine allgemeine zeitliche Grenze gibt, ist akzeptiert (D45).
- **[TF-08], beantwortet:** QA erhält eindeutige Ausgangsbedingungen über den Prüfstart und die QA-Matrix.
- **[TF-13], beantwortet:** Eine beim Klick auf „Start“ schon gehaltene Taste wirkt sofort (TV-17).
- **[TF-14], beantwortet:** Prüfstart nur an der Simulation, nicht im Browser.
