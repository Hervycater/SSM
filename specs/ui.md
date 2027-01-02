# Technische Spezifikation – Oberfläche

**Status: ENTWURF – Version 0.1 – NICHT FREIGEGEBEN**

**Dokument:** `specs/ui.md`  
**Geltungsbereich:** DriveSim, Ausbaustufe 1  
**Grundlage:** `specs/product-stufe-1.1.md` (Version 1.1), 4.1, 5.8, 5.9, 6, 7; Schnittstelle in `specs/simulation.md`, Abschnitt 5; Querschnittsregeln in `specs/product.md`, Abschnitt 6. Kennzeichnungen siehe `specs/product.md`, Abschnitt 2.

## 1. Zweck

Festlegung, wie die Oberfläche Eingaben erfasst, die Simulation anzeigt und bedienbar macht.

## 2. Eingaben

- Tastatur, Maus, Fokus und Größe des Browserfensters
- Zustand der Simulation nach `simulation.md`, 5.2

## 3. Ausgaben und Grenze zur Simulation

- Befehle nach `simulation.md`, 5.1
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

Die Tastenbelegung ist dauerhaft sichtbar **[P: 4.1, D1]**, als Text:

```text
W / ↑  Vorwärts     S / ↓  Rückwärts
A / ←  Links        D / →  Rechts
Leertaste  Bremsen
```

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
- Die Mindestauflösung ist 1280 × 720 Pixel. **[P: 7.1]** **[E: TF-12]** Auf einem Bildschirm dieser Größe belegen Browser und Betriebssystem einen Teil der Höhe. Damit die Zusage in jedem Fall hält, muss die Oberfläche schon ab einer nutzbaren Fensterfläche von 1280 × 560 CSS-Pixeln vollständig sichtbar und bedienbar sein.
- Die Fahransicht ist so breit wie das Fenster; 120 px der Höhe gehören Anzeigen und Schaltflächen.
- Maßstab in Pixel je Meter: `min(Breite / 32, Höhe / 40)` der Fahransicht. Bei einer Fensterfläche von 1280 × 720 sind das 15 px/m, das Fahrzeug ist dann 68 × 26 px groß. Bei 1280 × 560 sind es 11 px/m und 50 × 19 px. Sichtbar sind immer 40 m Straße in der Länge. Damit ist seitlich immer mehr als der Bereich bis zur Abbruchgrenze (±7,25 m) sichtbar.
- Außengrenzen: durchgezogene Linien. Innere Markierungen: gestrichelt, 4 m Strich und 8 m Lücke, fest an `x` gebunden, damit die Bewegung erkennbar ist. Gezeichnet wird nur der sichtbare Bereich; ein Ende der Straße gibt es dabei nicht.
- Die Abbruchgrenze wird nicht eingezeichnet, weil die Produktspezifikation das nicht verlangt.
- Die Zeichenfläche berücksichtigt `devicePixelRatio`. Eine Größenänderung ändert nur Maßstab und Zeichenfläche und sendet keinen Befehl. **[P: 7.1]**
- Unterhalb einer Fensterfläche von 1280 × 560 gibt es keine Zusage.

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

**[TV-27]** Die Geschwindigkeit wird mit sichtbarem Vorzeichen angezeigt; negative Werte sind blau, positive gelb. **[E: TF-09]** Die Farben gelten für die Zahl in der Anzeige, nicht für das Fahrzeug. Als Vorschlag kommen hinzu: Rundung von `car.speed · 3,6` auf ganze km/h, bei genau ,5 vom Nullpunkt weg, und Weiß für die 0.

| `car.speed` | Anzeige | Farbe |
|---:|---|---|
| 20 m/s | `+72 km/h` | Gelb (`#FFD60A`) |
| 0 | `0 km/h` | Weiß (`#F2F2F2`) |
| −5 m/s | `−18 km/h` | Blau (`#5AA9FF`) |
| 0,1 m/s | `0 km/h` | Weiß |

Der Hintergrund der Anzeige ist dunkel (`#1B1F24`), damit alle drei Farben gut lesbar sind.

Ein gerundeter Wert von 0 erscheint immer ohne Vorzeichen. Bei sehr langsamer Fahrt unter 0,5 km/h steht deshalb „0 km/h“, obwohl das Fahrzeug noch rollt; die Richtungsanzeige zeigt dann weiter „Vorwärts“ oder „Rückwärts“. In `paused` und `aborted` bleibt das Tempo beim Anhalten stehen. **[E: TF-06]**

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

**[TV-30]** **[E: TF-11]** QA-Agenten erhalten nur lesenden Zugriff. Die Oberfläche stellt in der Entwicklerkonsole `drivesim.getState()` bereit. Es liefert dieselbe schreibgeschützte Momentaufnahme, die zuletzt gezeichnet wurde. Befehle sind darüber nicht möglich. Der Zugriff gibt QA keine Entscheidungsbefugnis: QA meldet Befunde, der Projektinhaber entscheidet.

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
8. Anzeigen nach 4.6 und 4.7. (QA-29, QA-30)
9. Vollständig sichtbar und bedienbar auf einem Bildschirm mit 1280 × 720 und ab einer Fensterfläche von 1280 × 560 in Chrome, Firefox und Edge; Größenänderung während der Fahrt ohne Einfluss auf die Simulation. (QA-26, QA-27)
10. Angezeigte Werte stimmen nach Umrechnung und Rundung mit `drivesim.getState()` überein. (QA-37)

## 8. Offene Punkte

Keine. Beantwortet sind:

- **[TF-09]:** vorzeichenbehaftete Geschwindigkeit, Blau für negative und Gelb für positive Werte.
- **[TF-10]:** fester Zeitschritt von 1/60 s. Das Verhalten auf zu langsamen Rechnern bleibt ein Vorschlag innerhalb von TV-29.
- **[TF-11]:** lesender Zugriff für QA-Agenten, keine Entscheidungsbefugnis.
- **[TF-12]:** Mindestauflösung 1280 × 720 Pixel.
