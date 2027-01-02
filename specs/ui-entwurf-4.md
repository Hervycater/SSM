# Technische Spezifikation – Oberfläche

**Status: ENTWURF – Version 0.4.1 – NICHT FREIGEGEBEN**

**Dokument:** `specs/ui-entwurf-4.md`  
**Vorgänger:** `specs/ui-entwurf-3.md` (Version 0.3), unverändert erhalten  
**Geltungsbereich:** DriveSim, Ausbaustufe 1  
**Grundlage:** `specs/product-stufe-1.1.md` (Version 1.1), 4.1, 5.8, 5.9, 6, 7; `docs/decisions.md`, D37 bis D39; Schnittstelle in `specs/simulation-entwurf-4.md`, Abschnitt 5; Querschnittsregeln in `specs/product-entwurf-4.md`, Abschnitt 6. Kennzeichnungen siehe `specs/product-entwurf-4.md`, Abschnitt 2.

## Korrekturen in Version 0.4.1

Grundlage: Arbeitsauftrag des Projektinhabers vom 02.01.2027, „Letzte Korrekturen“.

| Stelle | Korrektur |
|---|---|
| 4.3 | zusätzliche Anforderung unterhalb von 1280 × 720 entfernt; Messweise der Fensterfläche benannt |
| 7, Nr. 9 | Kriterium auf 1280 × 720 umgestellt |

## Änderungen von Version 0.3 zu 0.4

Nur die Nummern der Fragen (TF) und die Verweise wurden angepasst. Regeln, Vorschläge, Werte und QA-Fälle sind inhaltlich unverändert. Die inhaltlichen Änderungen von Version 0.2 zu 0.3 stehen in der Vorgängerdatei.

| Stelle | Änderung |
|---|---|
| 4.1 | TF-15 statt TF-14 |
| 4.6 | TF-16 statt TF-15 |
| 4.9 | TF-14 statt TF-13 |
| 8 | TF-14 bis TF-16 statt TF-13 bis TF-15 |
| Verweise | auf die aktuellen Fassungen umgestellt |

## 1. Zweck

Festlegung, wie die Oberfläche Eingaben erfasst, die Simulation anzeigt und bedienbar macht.

## 2. Eingaben

- Tastatur, Maus, Fokus und Größe des Browserfensters
- Zustand der Simulation nach `simulation-entwurf-4.md`, 5.2

## 3. Ausgaben und Grenze zur Simulation

- Befehle nach `simulation-entwurf-4.md`, 5.1
- Fahransicht, Schaltflächen, Meldungen, Anzeigen

Die Oberfläche berechnet weder Fahrphysik noch `offRoad`, `d_max` oder Abbruch, auch nicht aus der gezeichneten Darstellung. **[P: 7.2, D6, D12]** Erlaubt sind nur: Umrechnen von Einheiten, Runden für die Anzeige, Zeichnen der gelieferten Lage und das Zählen fälliger Zeitschritte.

## 4. Regeln

### 4.1 Tasten

Belegung verbindlich nach **[P: 4.1, D1]**.

**[TV-23]**

| Eingabe | `KeyboardEvent.code` |
|---|---|
| `forward` | `KeyW`, `ArrowUp` |
| `backward` | `KeyS`, `ArrowDown` |
| `left` | `KeyA`, `ArrowLeft` |
| `right` | `KeyD`, `ArrowRight` |
| `brake` | `Space` |

- Maßgeblich ist die Lage der Taste, nicht das Zeichen. Auf deutschen Tastaturen ist das gleichbedeutend, und die Umschalttaste stört nicht.
- Die Oberfläche merkt sich jede gedrückte Taste einzeln. Eine Eingabe ist aktiv, solange mindestens eine ihrer Tasten gedrückt ist. Wer W und ↑ hält und W loslässt, fährt weiter. **[P: 4.2, D2]**
- Bei jeder Änderung wird `setInput` mit allen fünf Werten gesendet. Ob sich Eingaben aufheben, entscheidet die Simulation.
- Automatische Wiederholungen (`repeat`) werden ignoriert. Mit Strg, Alt oder Meta gedrückte Tasten werden nicht als Fahreingabe gewertet; das Loslassen einer Taste wird immer verarbeitet.
- Für die Pfeiltasten und die Leertaste wird das Scrollen der Seite verhindert.

Die Tastenbelegung ist dauerhaft sichtbar **[P: 4.1, D1]**, als festgelegter Text:

```text
W / ↑  Vorwärts     S / ↓  Rückwärts
A / ←  Links        D / →  Rechts
Leertaste  Bremsen
```

Der vollständige Text muss bei der Mindestauflösung von 1280 × 720 Pixeln sichtbar sein und darf weder abgeschnitten noch verdeckt werden, auch nicht durch Meldungen. Das ist das Kriterium für QA-35; die Verständlichkeit wird nicht subjektiv bewertet. **[E: TF-15]**

### 4.2 Fokusverlust

Auslöser sind der Verlust des Fensterfokus, Tabwechsel und Minimieren. **[P: 6.4]** Technisch (Teil von TV-23):

- `blur` des Fensters und der Wechsel zu `document.visibilityState = hidden` lösen jeweils `focusLost` aus. Treten beide auf, ist das unschädlich.
- Die Oberfläche löscht dabei ihre Liste gedrückter Tasten. Eine weiter gehaltene Taste wirkt erst nach erneutem Drücken.
- Die Rückkehr löst keinen Befehl aus.
- Der Fokuswechsel zwischen Elementen innerhalb der Seite ist kein Fokusverlust.

### 4.3 Fahransicht

Mindestgröße 1280 × 720, Anpassung an die Fenstergröße. **[P: 7.1, D11]**

**[TV-25]** Canvas 2D, Ansicht von oben (technischer Rahmen der README, **[E: TF-01]**).

- `+x` zeigt nach oben, `+y` nach links. Die Front zeigt im Ausgangszustand nach oben, ein Lenken nach links bewegt sie nach links.
- In Längsrichtung bleibt das Fahrzeug in der Bildmitte; die Straße läuft durch. Seitlich bleibt die Fahrbahnmitte in der Bildmitte; das Fahrzeug bewegt sich sichtbar über die Spuren und darüber hinaus.
- Die Mindestauflösung ist 1280 × 720 Pixel. **[P: 7.1]** **[E: TF-12]** Ab dieser Größe muss die Oberfläche vollständig sichtbar und bedienbar sein. Kleinere Fenstergrößen müssen nicht unterstützt werden.
- Gemessen wird die Fensterfläche, also der Bereich im Browser, in dem die Seite erscheint, in CSS-Pixeln bei 100 % Zoom. Diese Messweise ist Teil des Vorschlags TV-25.
- Die Fahransicht ist so breit wie das Fenster; 120 px der Höhe gehören Anzeigen und Schaltflächen.
- Maßstab in Pixel je Meter: `min(Breite / 32, Höhe / 40)` der Fahransicht. Bei einer Fensterfläche von 1280 × 720 sind das 15 px/m, das Fahrzeug ist dann 68 × 26 px groß. Sichtbar sind immer 40 m Straße in der Länge. Damit ist seitlich immer mehr als der Bereich bis zur Abbruchgrenze (±7,25 m) sichtbar.
- Außengrenzen: durchgezogene Linien. Innere Markierungen: gestrichelt, 4 m Strich und 8 m Lücke, fest an `x` gebunden, damit die Bewegung erkennbar ist. Gezeichnet wird nur der sichtbare Bereich; ein Ende der Straße gibt es dabei nicht.
- Die Abbruchgrenze wird nicht eingezeichnet, weil die Produktspezifikation das nicht verlangt.
- Die Zeichenfläche berücksichtigt `devicePixelRatio`. Eine Größenänderung ändert nur Maßstab und Zeichenfläche und sendet keinen Befehl. **[P: 7.1]**

### 4.4 Schaltflächen

Vier Schaltflächen mit den Texten „Start“, „Pause“, „Fortsetzen“ und „Neustart“, alle mit der Maus bedienbar, Oberfläche deutsch. **[P: 6, 7.1, D8, D11]**

**[TV-24]** Alle vier sind immer sichtbar. Nicht mögliche sind deaktiviert und als solche erkennbar:

| Zustand | Start | Pause | Fortsetzen | Neustart | Angezeigter Zustand |
|---|---|---|---|---|---|
| `ready` | aktiv | – | – | aktiv | „Bereit“ |
| `running` | – | aktiv | – | aktiv | „Läuft“ |
| `paused` | – | – | aktiv | aktiv | „Pausiert“ |
| `aborted` | – | – | – | aktiv | „Abgebrochen“ |

Nach einem Klick gibt die Schaltfläche den Fokus an die Fahransicht ab, und die Leertaste löst nie eine Schaltfläche aus. Sonst würde die Leertaste nach einem Klick auf „Start“ nicht nur bremsen, sondern die Schaltfläche erneut betätigen. Mit Tab und Eingabetaste bleiben die Schaltflächen per Tastatur erreichbar.

### 4.5 Rote Markierung und Meldungen

Wortlaut und Bedeutung sind verbindlich: **[P: 5.8, D6, D18]**

| Zustand der Simulation | Fahrzeug | Meldungen |
|---|---|---|
| `offRoad = false` | normal | keine |
| `offRoad = true`, nicht `aborted` | deutlich rot | „Außerhalb der Fahrbahn“ |
| `aborted` | deutlich rot | „Außerhalb der Fahrbahn“ und „Simulation beendet – Fahrbahnbegrenzung überschritten“ |

**[TV-26]** Gestaltung: Das Fahrzeug ist normal weiß (`#F2F2F2`) und bei `offRoad` vollständig rot (`#D62828`), auf grauer Fahrbahn und grünem Umfeld. Eine dunkle Markierung zeigt die Front. Blau und Gelb werden beim Fahrzeug nicht verwendet, weil sie in der Geschwindigkeitsanzeige eine Bedeutung haben. Die Meldungen stehen über der Fahransicht und verdecken das Fahrzeug nicht. Weil zusätzlich Text erscheint, hängt die Aussage nicht allein an der Farbe.

Markierung und Meldung wechseln im selben gezeichneten Bild wie `offRoad`. Nach Neustart sind beide weg, weil `offRoad` dann `false` ist.

### 4.6 Geschwindigkeitsanzeige

km/h, vorwärts mit positivem und rückwärts mit negativem Vorzeichen, im Stillstand 0 km/h. **[P: 5.9, D12]**

**Entschieden** **[E: TF-09]**, klargestellt in D37: Die Anzeige wird farbig **hinterlegt**. Die Fläche hinter der Zahl trägt die Farbe, nicht die Schrift.

| Fahrzustand | `car.speed` | Hintergrund der Anzeige |
|---|---|---|
| Vorwärtsfahrt | größer als 0 | Gelb |
| Rückwärtsfahrt | kleiner als 0 | Blau |
| Stillstand | genau 0 | keine farbige Hinterlegung vorgeschrieben |

- Maßgeblich ist die tatsächliche Geschwindigkeit `car.speed`, nicht der gerundete Anzeigewert. Rollt das Fahrzeug noch, während „0 km/h“ angezeigt wird, bleibt die gelbe oder blaue Hinterlegung bestehen. **[E: TF-16]**
- Die Ziffern müssen auf beiden Hintergründen gut lesbar sein.
- In `paused` bleibt die zuletzt angezeigte Geschwindigkeit stehen, mit ihrer Hinterlegung. **[E: TF-06]**
- In `aborted` steht die Geschwindigkeit zum Abbruchzeitpunkt `τ*`, mit ihrer Hinterlegung. Die Simulation liefert sie in `car.speed` (`simulation-entwurf-4.md`, 4.4).
- Die Anzeige springt nie von selbst auf 0. Erst ein „Neustart“ des Nutzers führt in den Ausgangszustand mit Tempo 0. **[P: 6.3]**
- Die Farbe gehört zur Anzeige, nicht zum Fahrzeug.

**[TV-27]** Technische Umsetzung als Vorschlag, nicht freigegeben:

- Die Anzeige ist ein Feld mit fester Breite, damit es beim Wechsel der Zahl nicht springt. Die ganze Feldfläche wird gefärbt.
- Die Farbe wechselt im selben gezeichneten Bild wie die Zahl, ohne Übergang.
- Angezeigt wird `car.speed · 3,6`, gerundet auf ganze km/h, bei genau ,5 vom Nullpunkt weg. Positive Werte tragen `+`, negative `−`, die gerundete 0 kein Vorzeichen.

| Zustand | Hintergrund | Schrift | Kontrast |
|---|---|---|---:|
| vorwärts | Gelb `#FFD60A` | fast schwarz `#111111` | 13,4 : 1 |
| rückwärts | Blau `#1E6FD9` | weiß `#FFFFFF` | 4,8 : 1 |
| Stillstand | dunkle Leiste `#1B1F24`, keine Farbe | hell `#F2F2F2` | 14,8 : 1 |

Alle drei liegen über 4,5 : 1, dem üblichen Mindestwert für normalen Text (WCAG 2, Stufe AA). Die Ziffern sind mindestens 24 px groß und fett. Die gelbe und die blaue Fläche heben sich mit 11,7 : 1 und 3,4 : 1 von der dunklen Leiste ab. Weil Vorzeichen und Richtungstext zusätzlich erscheinen, hängt die Aussage nicht allein an der Farbe.

| `car.speed` | Zustand der Simulation | Anzeige | Hinterlegung |
|---:|---|---|---|
| 20 m/s | `running` | `+72 km/h` | Gelb |
| 20 m/s | `paused` | `+72 km/h` | Gelb |
| −5 m/s | `running` | `−18 km/h` | Blau |
| 9,468004 m/s | `aborted` | `+34 km/h` | Gelb |
| 0 | jeder | `0 km/h` | keine |
| 0,1 m/s | `running` | `0 km/h` | Gelb |
| −0,1 m/s | `running` | `0 km/h` | Blau |

### 4.7 Richtungsanzeige

Ausrichtung des Fahrzeugs und Unterscheidung von Vorwärts- und Rückwärtsfahrt. **[P: 5.9, D12]**

**[TV-28]**

- **Fahrtrichtung** aus `car.travelDirection`: „Vorwärts“, „Rückwärts“ oder „Stillstand“. Im Stillstand wird nicht die letzte Fahrtrichtung angezeigt.
- **Ausrichtung** aus `car.heading`: ein Pfeil in Richtung der Front und der Winkel zur Straße in ganzen Grad, zum Beispiel „12° links“, „0°“, „180°“. Sie ist auch im Stillstand sichtbar.

### 4.8 Zeitsteuerung und Bildaufbau

Die Ergebnisse dürfen nicht von Bildrate oder Fenstergröße abhängen. **[P: 7.2, D11]**

**[TV-29]** In `running` zählt die Oberfläche die vergangene Echtzeit und ruft je voller 1/60 s einmal `step()` auf. Danach zeichnet sie den letzten gelieferten Zustand.

- Restzeit unter 1/60 s bleibt für das nächste Bild stehen. Beim Wechsel nach `running` beginnt die Zählung bei 0.
- Höchstens 15 Schritte je Bild. Darüber hinausgehende Zeit verfällt: Auf einem zu langsamen Rechner läuft die Simulation langsamer, statt zu springen. Der Zeitschritt bleibt immer 1/60 s. **[E: TF-10]**
- Es wird nicht zwischen zwei Zuständen interpoliert, weil die Oberfläche keine eigenen Lagen berechnen darf. Bei Bildraten über 60 Hz wird ein Zustand mehrfach gezeichnet.
- Wird die Simulation `aborted`, endet der Aufruf sofort, auch wenn noch Schritte fällig wären.

**Grenze:** Gleiche Ergebnisse gelten für gleiche Eingabe **je Schritt**. Drückt ein Mensch eine Taste, hängt es vom Bildzeitpunkt ab, in welchem Schritt sie ankommt. Zwei Fahrten von Hand sind daher nie exakt gleich.

### 4.9 Prüfzugang für QA

**[TV-30]** **[E: TF-11]** QA-Agenten erhalten nur lesenden Zugriff. Die Oberfläche stellt in der Entwicklerkonsole `drivesim.getState()` bereit. Es liefert dieselbe schreibgeschützte Momentaufnahme, die zuletzt gezeichnet wurde. Befehle sind darüber nicht möglich, auch kein Prüfstart und keine schrittgenauen Eingaben. **[E: TF-14]** Der Zugriff gibt QA keine Entscheidungsbefugnis: QA meldet Befunde, der Projektinhaber entscheidet.

## 5. Fehlerfälle

- Liefert ein Befehl `ok: false`, bleibt die Anzeige beim Zustand der Simulation. Eine Meldung für den Nutzer gibt es nicht, weil nicht mögliche Schaltflächen ohnehin deaktiviert sind.
- Ohne Canvas 2D oder JavaScript-Module ist der Betrieb nicht möglich. Alle unterstützten Browser bieten beides.

## 6. Zustandsänderungen

Die Oberfläche ändert nur die Anzeige und ihre eigene Liste gedrückter Tasten. Den Simulationszustand ändert sie ausschließlich über Befehle. Sie speichert nichts dauerhaft.

## 7. Akzeptanzkriterien

1. Gerade Straße, drei Spuren, ein Fahrzeug, keine ausgeschlossene Funktion. (QA-01, QA-32)
2. Fünf Minuten in jede Richtung ohne sichtbares Straßenende; sichtbare Bewegung der Markierungen. (QA-15, QA-16)
3. Tasten nach 4.1, einzeln und zusammen. (QA-02 bis QA-08)
4. Belegung sichtbar und verständlich. (QA-35)
5. Fokusverlust nach 4.2 für Fensterwechsel, Tabwechsel und Minimieren. (QA-25, QA-36)
6. Schaltflächen nach 4.4, per Maus bedienbar; die Leertaste löst keine aus. (QA-21 bis QA-23, QA-28)
7. Markierung und Meldungen nach 4.5, an beiden Seiten, im genauen Wortlaut. (QA-20, QA-31)
8. Anzeigen nach 4.6 und 4.7, darunter gelbe Hinterlegung vorwärts, blaue rückwärts und unveränderter Wert in Pause und Abbruch. (QA-29, QA-30)
9. Vollständig sichtbar und bedienbar ab einer Fensterfläche von 1280 × 720 in Chrome, Firefox und Edge; Größenänderung während der Fahrt ohne Einfluss auf die Simulation. (QA-26, QA-27)
10. Angezeigte Werte stimmen nach Umrechnung und Rundung mit `drivesim.getState()` überein. (QA-37)

## 8. Offene Punkte

Keine offene Frage. Beantwortet sind:

- **[TF-14]:** Der Browser muss QA keine schrittgenaue Vorgabe von Startlage und Eingaben ermöglichen. Die betroffenen Teile von QA-31 und QA-38 werden direkt an der Simulation geprüft.
- **[TF-15]:** Maßgeblich für QA-35 ist die vollständige Sichtbarkeit des Textes aus 4.1 bei 1280 × 720 Pixeln.
- **[TF-16]:** Die Hinterlegung richtet sich nach der tatsächlichen Geschwindigkeit, nicht nach dem gerundeten Anzeigewert.
- **[TF-09]:** vorzeichenbehaftete Geschwindigkeit, blaue Hinterlegung für negative und gelbe für positive Werte. Die Lesart als Schriftfarbe in Version 0.1 war falsch.
- **[TF-10]:** fester Zeitschritt von 1/60 s. Das Verhalten auf zu langsamen Rechnern bleibt ein Vorschlag innerhalb von TV-29.
- **[TF-11]:** lesender Zugriff für QA-Agenten, keine Entscheidungsbefugnis.
- **[TF-12]:** Mindestauflösung 1280 × 720 Pixel.
