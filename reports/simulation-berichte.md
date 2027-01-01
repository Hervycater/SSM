# Berichte: Simulations-Agent

## 2027-01-01_21-26_simulation_arbeitsaufnahme

**Status:** abgebrochen
**Arbeitsauftrag (Wortlaut) und Bezug:** „Du bist Simulations-Agent in meinem Projekt SSM. Ich teile mit dir, den Link zu meinem Remote-Ordner: https://github.com/Hervycater/SSM.git. Ich möchte das du zuerst die README ließt, welche die Grundlage unserer Zusammenarbeit ist. In diesem Projekt ist neben der README deine eigene Rollenanweisung, als absolut zu nehmen. Melde dich bei mir zurück, nachdem du die README gelesen hast und alles Aufgaben erledigt hast, die du nach dem Lesen erledigen sollst.“ Bezug: README.md auf main; eigene Rollenanweisung Agents/Simulations-Agent/Simulations-Agent Rollenanweisung.md auf main; Branch agent/simulation.
**Abbruchgrund und nächster Schritt:** Kein hinreichend bestimmter Implementierungs- oder Analyseauftrag mit betroffenen Dateien, erwartetem Ergebnis und Definition of Session Done liegt vor. Gemäß README und Rollenanweisung wird deshalb keine fachliche Arbeit begonnen. Nächster Schritt: Projektinhaber erteilt einen konkreten Arbeitsauftrag.

### Erledigt
README.md auf main vollständig gelesen; die für die Rolle maßgeblichen Regeln zu Zuständigkeit, Arbeitsaufträgen, Spezifikationsfreigabe, Branches und Berichtswesen geprüft.
Eigene Rollenanweisung auf main gelesen.
Repository-Metadaten und Branches geprüft: agent/simulation existiert und steht auf demselben Commit wie main (bcec6cac16a5a016cb6df6dcc9937ddf8d9b07b6); daher ist kein Merge erforderlich.
Eigene Berichtsdatei reports/simulation-berichte.md auf main geprüft; sie war leer.
Für die Stufe-1-Umsetzung relevante Ausgangslage geprüft: specs/product-stufe-1.md ist als Version 1 freigegeben; specs/simulation.md, specs/road.md und specs/car.md sind auf main leer. docs/decisions.md ist ebenfalls leer.

### Besprochen und entschieden
Keine.

### Annahmen und Vorschläge
Keine.

### Offene Punkte
Ein konkreter Arbeitsauftrag des Projektinhabers fehlt. Eine Implementierung ist damit nicht autorisiert.
Die für eine Stufe-1-Implementierung benötigten technischen Schnittstellenspezifikationen simulation.md, road.md und car.md enthalten auf main noch keinen Inhalt. Die Produktspezifikation verweist für die technische Konkretisierung ausdrücklich auf diese Dateien.

### Rückfragen und Folgeentscheidungen
1. **blockierend** – Arbeitsauftrag: Welche konkrete Aufgabe soll der Simulations-Agent als Nächstes bearbeiten, welche Dateien sind betroffen, welches Ergebnis wird erwartet und wie lautet die Definition of Session Done?
2. **zu klären** – Spezifikationsgrundlage: Soll vor einer Implementierung zunächst auf die Freigabe der technischen Spezifikationen simulation.md, road.md und car.md gewartet werden? Der Agent wird diese fehlenden Inhalte nicht selbst ergänzen.

### Änderungsbedarf an bestehenden Dateien
Keine.

### Testergebnisse
Keine Tests ausgeführt, da kein Implementierungsauftrag vorliegt und die erforderlichen technischen Schnittstellenspezifikationen leer sind.

### Selbstprüfung
README und eigene Rollenanweisung gelesen; Schreibbereich auf reports/simulation-berichte.md beschränkt; kein anderer Branch und keine verbindliche Datei verändert; keine nicht freigegebene Spezifikation umgesetzt; keine Produkt- oder technische Entscheidung getroffen; Branch agent/simulation ist mit main synchron; fehlender Arbeitsauftrag und blockierende Grundlagen sind dokumentiert. Implementierungs- und Seed-Prüfungen sind nicht betroffen, da keine Implementierung erfolgte.


## 2027-01-01_22-xx_simulation_o1-001_messregel

**Status:** Analyse abgeschlossen; Produktentscheidung offen.
**Arbeitsauftrag (Wortlaut):** „Arbeitsauftrag: Messregel der 2-Meter-Abbruchgrenze analysieren“ einschließlich der Abschnitte 1 bis 7 und Definition of Session Done aus der Nachricht des Projektinhabers vom 01.01.2027.
**Verbindliche Grundlage:** README.md, eigene Rollenanweisung Agents/Simulations-Agent/Simulations-Agent Rollenanweisung.md und specs/product-stufe-1.md (Version 1, freigegeben), ausschließlich von main.
**Verwendeter main-Commit:** bcec6cac16a5a016cb6df6dcc9937ddf8d9b07b6.
**Branch:** agent/simulation. Die Sitzung verändert ausschließlich reports/simulation-berichte.md.

### Erledigt
- README, eigene Rollenanweisung und die im Auftrag genannten Abschnitte der freigegebenen Produktspezifikation geprüft.
- O1-001 als einzigen hier zu klärenden Produktpunkt behandelt; D1 bis D26 nicht neu bewertet.
- Messvarianten parametrisch verglichen, Gleichwertigkeit der zulässigen geraden Grenzlinienmessungen bewiesen und die Eckpunktprüfung hergeleitet.
- Beide Außengrenzen, Beispielrechnungen, Zeitschrittbewegung, Prüfarten und D18 untersucht.
- Eine Messregel und davon getrennt eine Prüfart als Vorschlag formuliert. Keine Produktentscheidung getroffen.

### Annahmen und Vorschläge

#### 4.1 Messvarianten und mathematische Gleichwertigkeit

**Koordinaten und Parameter.** Die Straße liege in Längsrichtung auf der x-Achse. Ihre beiden unendlich langen Außengrenzen seien die parallelen Geraden y = +W/2 und y = -W/2, wobei W die Fahrbahnbreite ist. Das Fahrzeugrechteck habe Länge L und Breite B. Sein Mittelpunkt sei (x_c,y_c), seine Ausrichtung gegenüber der Straßenlängsachse sei θ. Ein Punkt des Rechtecks wird durch lokale Koordinaten u ∈ [-L/2,L/2] und v ∈ [-B/2,B/2] beschrieben. Seine seitliche Weltkoordinate ist

y(u,v) = y_c + u sin(θ) + v cos(θ).

Die größte seitliche Ausdehnung des Rechtecks vom Mittelpunkt ist damit

h(θ) = (L |sin(θ)| + B |cos(θ)|) / 2.

Die maximale Überschreitung an der rechten bzw. linken Außengrenze lautet

d_R = max(0, y_c + h(θ) - W/2)
d_L = max(0, -y_c + h(θ) - W/2).

Die größte Überschreitung an einer der beiden Außengrenzen ist

**d = max(d_R,d_L) = max(0, |y_c| + h(θ) - W/2).**

Diese Formel ist die parametrische Messregel für die vorliegende gerade Straße. x_c geht nicht ein, weil die Straße in Längsrichtung unendlich ist.

**Variante A – senkrechter Abstand zur Grenzlinie.** Für jeden außerhalb liegenden Punkt wird der kürzeste euklidische Abstand zur betreffenden unendlich fortgesetzten Außengrenze gemessen. Bei einer Geraden ist dieser Abstand der Betrag der Differenz der seitlichen Koordinaten. Das Maximum über alle außerhalb liegenden Punkte des Rechtecks ist d aus obiger Formel.

**Variante B – seitliche Projektion des Rechtecks.** Das Rechteck wird auf die Straßenquerachse projiziert. Seine seitlichen Extremwerte sind y_c-h(θ) und y_c+h(θ). Die außerhalb der jeweiligen Außengrenze liegende Projektion wird gemessen; das Maximum beider Seiten ist ebenfalls d.

**Mathematischer Nachweis der Gleichwertigkeit A und B.** Der senkrechte Abstand eines Punktes (x,y) zur Geraden y=c ist |y-c|. Er hängt ausschließlich von der seitlichen Koordinate y ab. Die Extremwerte der seitlichen Koordinate über dem Rechteck sind genau y_c±h(θ). Die maximale senkrechte Entfernung außerhalb einer Grenze ist daher gleich der maximalen Überschreitung ihrer seitlichen Projektion. A und B sind nicht zwei unterschiedliche Messregeln, sondern zwei Berechnungswege derselben Messregel. Das gilt für jede Ausrichtung und jedes L und B, solange die Grenzlinie gerade und unendlich ist.

**Nicht gleichwertige Vergleichslesart C – nur Fahrzeugbreite berücksichtigen.** Eine denkbare, aber nicht mit dem Auftrag vereinbare Näherung wäre, nur die halbe Fahrzeugbreite B/2 quer zur Straße zu berücksichtigen und die Projektion der Fahrzeuglänge zu ignorieren:

d_C = max(0, |y_c| + B/2 - W/2).

Diese Lesart ist keine zulässige Auslegung der Vorgabe „äußerster Punkt des Rechtecks“, weil sie bei gedrehtem Fahrzeug äußere Eckpunkte unterschlägt. Sie wird ausschließlich als Gegenbeispiel berechnet und ausdrücklich nicht empfohlen.

#### 4.2 Beweis: Genügen die vier Eckpunkte?

Für eine feste Außengrenze ist die vorzeichenbehaftete seitliche Koordinate y(u,v) eine affine Funktion der lokalen Rechteckkoordinaten u und v. Das Rechteck ist die konvexe Hülle seiner vier Eckpunkte. Eine affine Funktion nimmt ihr Maximum und Minimum über einem kompakten Rechteck an mindestens einem Eckpunkt an. Folglich liegen der äußerste Punkt in Richtung der rechten Grenze und der äußerste Punkt in Richtung der linken Grenze jeweils an mindestens einem der vier Eckpunkte.

Damit genügt es, die vier Eckpunkte zu prüfen, um d_R, d_L und deren Maximum sicher zu bestimmen. Der Beweis gilt für Variante A (senkrechter Abstand zu einer geraden, unendlich fortgesetzten Grenzlinie) und Variante B (seitliche Projektion), weil beide dieselbe affine seitliche Koordinate maximieren. Er gilt ebenso für die nicht vereinbare Variante C, soweit deren vereinfachte Formel überhaupt ausgewertet wird; C ignoriert aber bewusst die tatsächlichen Eckpunkte und erfüllt daher nicht die Produktvorgabe.

**Parallel liegende Rechteckkante.** Ist eine Rechteckkante parallel zur Außengrenze, haben alle Punkte dieser Kante dieselbe seitliche Koordinate und damit denselben Abstand zur Grenzlinie. Die beiden Endpunkte dieser Kante sind zwei der vier Eckpunkte. Beide liefern denselben Höchstwert. Die Eckpunktprüfung verliert den Maximalwert also auch bei dieser Gleichstandssituation nicht. Ein eindeutiger einzelner „äußerster Punkt“ ist nicht nötig; es genügt, den Höchstwert zu bestimmen.

#### 4.3 Punkte außerhalb beider Außengrenzen

Beide Außengrenzen sind gleichzeitig überschritten, wenn d_R > 0 und d_L > 0. Das ist genau dann der Fall, wenn

h(θ) > W/2 + |y_c|,

also wenn die seitliche Projektion des Fahrzeugrechtecks breiter ist als W + 2|y_c|. Bei mittiger Fahrzeuglage y_c=0 genügt 2h(θ)>W. Da 2h(θ)=L|sin(θ)|+B|cos(θ)|, hängt die Möglichkeit von L, B, θ und W ab. Über alle Drehungen kann 2h höchstens √(L²+B²) erreichen; wenn √(L²+B²) ≤ W, können bei mittiger Lage nicht gleichzeitig Punkte außerhalb beider Grenzen liegen. Ist die Diagonale größer als W, sind entsprechende Drehungen möglich.

Wenn Punkte auf beiden Seiten außerhalb liegen, werden die beiden Überschreitungen getrennt zur jeweils zugehörigen Außengrenze berechnet. Maßgeblich bleibt das größere der beiden Ergebnisse d=max(d_L,d_R). Es werden weder die beiden Abstände addiert noch gegeneinander aufgerechnet. So bleibt die Regel symmetrisch und der äußerste Punkt auf beiden Seiten wird berücksichtigt.

#### 4.4 Rechenbeispiele

**Nur Beispielwerte, keine Produktvorschläge:** L=4 m, B=2 m und W=10 m. Die Fahrzeugmitte liegt jeweils oberhalb der rechten Außengrenze. Für jede Drehung wird y_c so gewählt, dass die vereinbare Messregel A/B nacheinander 1,99 m, 2,00 m und 2,01 m ergibt. Somit ist y_c=W/2+t-h(θ), wobei t der jeweilige Zielabstand ist. Die Beispielwerte dienen nur dazu, beide Rechenwege am selben Fahrzeugzustand zu vergleichen.

| Drehung θ | h(θ) | y_c bei t=1,99 m | y_c bei t=2,00 m | y_c bei t=2,01 m |
|---:|---:|---:|---:|---:|
| 0° | 1,000 m | 5,990 m | 6,000 m | 6,010 m |
| 30° | 1,866 m | 5,124 m | 5,134 m | 5,144 m |
| 45° | 2,121 m | 4,869 m | 4,879 m | 4,889 m |
| 90° | 2,000 m | 4,990 m | 5,000 m | 5,010 m |

Für Variante A und B sind die Ergebnisse identisch:

| Drehung | knapp unter 2 m | genau 2 m | knapp über 2 m |
|---:|---:|---:|---:|
| 0° | 1,99 m | 2,00 m | 2,01 m |
| 30° | 1,99 m | 2,00 m | 2,01 m |
| 45° | 1,99 m | 2,00 m | 2,01 m |
| 90° | 1,99 m | 2,00 m | 2,01 m |

Variante C (nur B/2) ergibt in denselben Fahrzeuglagen d_C=t+B/2-h(θ). Mit B/2=1 m:

| Drehung | knapp unter (t=1,99 m) | genau (t=2,00 m) | knapp über (t=2,01 m) |
|---:|---:|---:|---:|
| 0° | 1,990 m | 2,000 m | 2,010 m |
| 30° | 1,124 m | 1,134 m | 1,144 m |
| 45° | 0,869 m | 0,879 m | 0,889 m |
| 90° | 0,990 m | 1,000 m | 1,010 m |

C würde bei 30°, 45° und 90° deutlich später abbrechen oder die tatsächliche 2-Meter-Grenze in diesen Beispielzuständen noch nicht erkennen. Bei 0° ist C zufällig gleichwertig, weil die Fahrzeugbreite dann vollständig quer zur Straße liegt und die Fahrzeuglänge parallel zur Straße verläuft. Dieser Sonderfall begründet keine allgemeine Gleichwertigkeit.

#### 4.5 Bewegung innerhalb eines festen Zeitschritts von 1/60 s

**Kinematisches Modell und Drehpunktparameter.** Es sei Δt=1/60 s. Der Drehpunkt bzw. der als translatorische Referenz verwendete Punkt P liege im Fahrzeugkoordinatensystem bei p=(p_x,p_y). Ein betrachteter Rechteckpunkt habe lokale Koordinaten q=(q_x,q_y), wobei für die äußersten Punkte die vier Eckpunkte q=(±L/2,±B/2) genügen. Der Referenzpunkt P bewege sich mit vorzeichenbehafteter Geschwindigkeit σs entlang der momentanen Fahrzeuglängsachse; σ=+1 für Vorwärts- und σ=-1 für Rückwärtsfahrt. Die Drehrate sei ω(s), mit Vorzeichen für die Drehrichtung.

Die momentane Geschwindigkeit des betrachteten Punkts ist

v_q = σs e_x(θ) + ω J R(θ)(q-p),

wobei R(θ) die Rotationsmatrix und J die 90°-Drehmatrix ist. Der seitliche Anteil ist die y-Komponente. Bei einem festen Anfangswinkel θ kann sich Translation und Rotation je nach Eckpunkt und Lenkrichtung addieren oder teilweise aufheben. Für eine konservative maximale seitliche Bewegung über alle möglichen Anfangswinkel ist die Norm des in Fahrzeugkoordinaten ausgedrückten Verschiebungsvektors maßgeblich.

Bei innerhalb des Schritts konstantem s und ω und δ=ωΔt ergibt die Integration:

Δr_q = (σs/ω) (sin δ, 1-cos δ) + (R(δ)-I)(q-p).

Für ω=0 gilt der stetige Grenzfall Δr_q=(σsΔt,0). Die maximale seitliche Punktverschiebung bei frei möglichem Anfangswinkel ist

**m(s,p)=max über die vier Eckpunkte q von ||Δr_q||.**

Diese Formel berücksichtigt Translation und Rotation gemeinsam; sie addiert nicht pauschal das Höchsttempo und die maximale Drehrate. Die maximale seitliche Änderung des Abstands zur geraden Grenzlinie ist höchstens m(s,p). Daher ist m zugleich eine obere Schranke für den Überschwinger eines Endzeitschritt-Tests, sofern das angenommene Bewegungsmodell gilt.

Die Drehrate wird aus Abschnitt 5.5 übernommen. Mit r=s/V (V ist das jeweilige Höchsttempo) gilt ω(s)=45°/s·f(r), wobei f(r) die dort festgelegte stückweise Funktion ist. Insbesondere gilt ω=45°/s bei s=0,4V und ω=13,5°/s bei s=V. Die Maxima von s und ω liegen also nicht bei derselben Geschwindigkeit.

**Beispielannahmen für die numerische Auswertung:** L=4 m, B=2 m wie in 4.4; Drehpunkt P im Fahrzeugmittelpunkt, also p=(0,0). Die Fahrzeuggeschwindigkeit wird während des einzelnen Schritts als konstant angenommen. Die Lenkrichtung und der Anfangswinkel werden für die größte seitliche Punktbewegung ungünstig gewählt. Die Werte sind keine Produktwerte. Für einen anderen Drehpunkt muss die Formel mit dem tatsächlichen p neu ausgewertet werden.

| Fahrt | s=0,4V (ω=45°/s) | s=V (ω=13,5°/s) | numerisch größtes m(s,p) | Tempo am Maximum |
|---|---:|---:|---:|---:|
| Vorwärts, V=20 m/s | ca. 0,1487 m | ca. 0,33735 m | ca. 0,33735 m | 20 m/s |
| Rückwärts, V=5 m/s | ca. 0,0533 m | ca. 0,08761 m | ca. 0,08761 m | 5 m/s |

Die eindimensionale Maximierung über 0≤s≤V ergibt in beiden Beispielrechnungen das jeweilige Höchsttempo als Maximum. Der reine translatorische Weg bei diesen Höchsttempi ist 20/60≈0,3333 m vorwärts und 5/60≈0,0833 m rückwärts. Die Rotation erhöht die hier berechnete maximale Punktverschiebung geringfügig auf ca. 0,33735 m bzw. 0,08761 m. Die maximale Drehrate 45°/s darf nicht zusätzlich zum Höchsttempo addiert werden; sie tritt bei 40 % des jeweiligen Höchsttempos auf und ist in der obigen Optimierung mit der tatsächlichen tempoabhängigen Funktion berücksichtigt.

**Abhängigkeit vom Drehpunkt.** Für p≠(0,0) ändert sich q-p und damit der Rotationsanteil. Ohne festgelegte Lage des Drehpunkts lässt sich kein einzelner allgemeingültiger numerischer Überschwinger angeben. Der Projektinhaber muss den Drehpunkt nicht für die geometrische Messregel festlegen, wohl aber für eine verbindliche Bewegungsrechnung, falls die Simulation die Rotation um einen nicht mittigen Punkt modelliert. Die Beispielwerte sind deshalb nur eine nachvollziehbare Referenz für den angenommenen Mittelpunkt-Drehpunkt.

**Prüfart 1 – nur Lage am Ende des Zeitschritts prüfen.** Nach jedem vollständigen Zeitschritt wird d aus der Endpose berechnet. Ist d≥2 m, wird abgebrochen. Das Fahrzeug bleibt in der tatsächlich berechneten Endpose dieses Schritts stehen; es wird keine Position zurückgesetzt. Gemeldet werden der aus der Endpose berechnete Abstand, der daher größer als 2 m sein kann. Der mögliche Überschwinger beträgt unter den obigen Beispielannahmen höchstens ca. 0,33735 m vorwärts bzw. ca. 0,08761 m rückwärts pro Schritt. Außerdem kann ein Grenzübertritt innerhalb eines Schritts unentdeckt bleiben, wenn die Bahnkurve zwischenzeitlich d≥2 m erreicht, am Schrittende aber wieder d<2 m ist.

Vorteile: sehr geringer Rechen- und Implementierungsaufwand; klare Reproduzierbarkeit bei festem Zeitschritt und deterministischer Simulationsrechnung; keine Zwischenzustandsberechnung. Nachteile: verzögerte Erkennung, überschießende Endpose und mögliche Übersehung eines nur kurzzeitigen Grenzübertritts.

**Prüfart 2 – Grenzübertritt innerhalb des Zeitschritts erkennen.** Die kontinuierliche Bewegung innerhalb des Schritts wird auf den ersten Zeitpunkt untersucht, zu dem d(t)=2 m gilt. Der Schritt wird an diesem Zeitpunkt beendet; die Fahrzeugpose wird aus derselben Bewegungsbahn für diesen Teilzeitschritt berechnet. Das Fahrzeug bleibt an der ersten Grenzpose stehen und die gemeldete Entfernung beträgt 2 m (bis auf die festzulegende numerische Toleranz). Es wird keine Position zur Fahrbahn zurückverschoben. Das ist eine Ereignisbehandlung innerhalb des Zeitschritts, keine automatische Rückführung.

Vorteile: kein geometrischer Überschwinger der Abbruchgrenze im idealen kontinuierlichen Modell; der erste Grenzübertritt wird auch dann erkannt, wenn die Endpose wieder innerhalb der Grenze läge; die Meldung entspricht unmittelbar dem 2-Meter-Kriterium. Nachteile: höherer Implementierungsaufwand; es braucht eine reproduzierbare Interpolation bzw. Ereignissuche innerhalb des Schritts und eine definierte numerische Toleranz. Bei deterministischer Integrations- und Suchmethode bleibt das Ergebnis reproduzierbar; unterschiedliche Suchverfahren oder Toleranzen könnten sonst geringfügige Abweichungen erzeugen.

**Bezug zu Abschnitt 5.7.** Die Endpose-Prüfung verändert keine Position. Die innerhalb des Schritts erkannte Prüfung ist ebenfalls mit dem Verbot automatischer Positionskorrektur vereinbar, sofern die Simulation die Bewegung bis zum ersten Ereigniszeitpunkt tatsächlich berechnet und dort anhält. Ein nachträgliches „Zurücksetzen“ oder Verschieben der Endpose auf eine künstlich konstruierte Grenzposition wäre dagegen eine Positionskorrektur und nicht vereinbar. Es ist zu klären, ob der Projektinhaber die Ereignisinterpolation als normales Anhalten auf der berechneten Bewegungsbahn versteht. Diese Rückfrage steht unten.

#### 4.6 Vollständiges Verlassen der Fahrbahn (D18)

Für ein parallel zur Straße stehendes Fahrzeug (θ=0°) ist h=B/2. Bei Bewegung über eine Seite ist die äußere Rechteckkante um d außerhalb der Fahrbahngrenze; die innere Rechteckkante liegt um B-d innerhalb bzw. außerhalb. Das gesamte Rechteck ist außerhalb, sobald d≥B, wobei die exakte Gleichheit von der noch offenen Behandlung der Berührung abhängt.

Vergleich mit der Abbruchschwelle d=2 m:

- **B<2 m:** Bei d=B ist das Rechteck vollständig außerhalb (bei inklusiver Grenzberührung entsprechend am Kontaktzeitpunkt bzw. unmittelbar danach). Da B<2 m, liegt dieser Zustand vor Erreichen der Abbruchschwelle. Das Fahrzeug kann somit vollständig außerhalb stehen, bevor die Simulation abbricht.
- **B=2 m:** Vollständiges Verlassen und Erreichen der Abbruchschwelle fallen geometrisch bei d=2 m zusammen. Genau dann berührt die innere Fahrzeugkante die Außengrenze. Ob das Fahrzeug an diesem exakten Zeitpunkt bereits als vollständig außerhalb gilt, hängt von der noch offenen Berührungsregel ab. Unmittelbar jenseits davon ist das Rechteck vollständig außerhalb, aber die Simulation muss bei Erreichen von 2 m bereits abbrechen.
- **B>2 m:** Bei d=2 m liegt die innere Kante noch innerhalb der Fahrbahn, weil B-d>0. Der Abbruch erfolgt daher, bevor das Rechteck vollständig außerhalb steht.

Die Ableitung gilt für die senkrechte Abstandsmessung und die seitliche Projektion gleichermaßen, da sie nach 4.1 mathematisch identisch sind. Auch für die beiden Außengrenzen gilt sie symmetrisch. Die Erwartung des Projektinhabers ist damit geometrisch bestätigt. Die exakte Klassifikation des Berührungszeitpunkts bei B=2 m bleibt technisch offen und darf nicht stillschweigend festgelegt werden.

#### 4.7 Vergleich

| Kriterium | A: senkrechter Abstand zur geraden Grenzlinie | B: seitliche Projektion | C: nur halbe Fahrzeugbreite |
|---|---|---|---|
| Eindeutigkeit | Eindeutig; direkt als Punkt-Gerade-Abstand definiert | Eindeutig; gleiche Mathematik wie A | Eindeutig berechenbar, aber nicht die verlangte Rechteckmessung |
| Verständlichkeit für Nutzer | Anschaulich: kürzester Abstand nach außen | Anschaulich als seitlicher Überstand | Einfach, aber bei Drehung irreführend |
| QA-Prüfbarkeit | Sehr gut; Eckpunkte und senkrechte Abstände sind leicht nachzurechnen | Sehr gut; Projektion und Eckpunkte sind leicht nachzurechnen | Einfach zu testen, aber falsches fachliches Ergebnis |
| Rechenaufwand | Vier Punkt-Gerade-Abstände bzw. äquivalente Projektion | Vier Eckpunkte projizieren; gleiche Größenordnung wie A | Geringer, ignoriert aber relevante Geometrie |
| Eignung für spätere Kurven | Benötigt eine neue Definition der Distanz zur Kurve; nächster Punkt kann wechseln | Eine einfache globale seitliche Projektion ist für gekrümmte Grenzen nicht mehr gleichwertig | Ungeeignet, da die Fahrzeuglänge und Kurvenlage ignoriert werden |

Bei einer späteren gekrümmten Straße wäre die senkrechte bzw. kürzeste Distanz zu einer Kurve eine mögliche Erweiterung, aber nicht automatisch dieselbe Regel wie die Projektion auf eine feste Querachse. Der Eckpunktbeweis aus 4.2 beruht auf der affinen Distanz zur geraden Linie und darf nicht ungeprüft auf gekrümmte Grenzen übertragen werden. Für die hier verbindlich gerade Straße ist das kein Hindernis.

#### 4.8 Empfehlung (Vorschlag, keine Produktentscheidung)

**Empfohlene Messregel: senkrechter Abstand zur jeweils überschrittenen, unendlich fortgesetzten Außengrenze; anschließend Maximum über alle vier Eckpunkte und beide Außengrenzen.** Das ist eindeutig, entspricht unmittelbar der Vorgabe „größte Entfernung“ und ist für QA leicht mit Eckpunktkoordinaten nachprüfbar. Die seitliche Projektion ist als Implementierungsweg mathematisch gleichwertig und keine alternative Produktentscheidung.

**Textvorschlag für die Spezifikation:**

> Für jeden Eckpunkt des Fahrzeugrechtecks wird bei Überschreitung einer Außengrenze der kürzeste senkrechte Abstand zur zugehörigen, in Längsrichtung unendlich fortgesetzten Außengrenze bestimmt. Die Abbruchentfernung ist der größte dieser Abstände über alle vier Eckpunkte und beide Außengrenzen. Die Simulation bricht ab, sobald dieser Wert 2 Meter erreicht. Bei einer geraden Straße ist diese Messung gleichbedeutend mit der größten seitlichen Projektion des Fahrzeugrechtecks über eine der beiden Außengrenzen. Die vier Eckpunkte genügen zur Bestimmung des Maximums.

**Getrennte Empfehlung zur Prüfart: Grenzübertritt innerhalb des Zeitschritts erkennen.** Sie verhindert, dass ein kurzer Grenzübertritt übersehen wird, und lässt das Fahrzeug an der ersten tatsächlich erreichten Grenzpose stehen. Voraussetzung ist eine deterministische Ereignissuche entlang der berechneten Bewegung und keine künstliche Positionskorrektur. Die Meldung sollte den Abstand an der Ereignispose ausweisen (2 m, mit festgelegter numerischer Toleranz). Die Endpose-Prüfung ist einfacher, hat aber den beschriebenen Überschwinger und kann ein zwischenzeitliches Überschreiten übersehen.

**Ändert sich die Empfehlung bei anderen plausiblen Fahrzeug- oder Fahrbahnmaßen?** Nein, nicht für die gerade, unendlich lange Straße und die verbindliche Vorgabe, den äußersten Punkt des Rechtecks zu messen. L, B und W verändern h(θ), die konkrete Fahrzeuglage beim Erreichen der Schwelle und die Möglichkeit, beide Außengrenzen gleichzeitig zu überschreiten; sie ändern aber nicht die Gleichwertigkeit von senkrechtem Abstand und seitlicher Projektion. Die Empfehlung für die Prüfart bleibt ebenfalls grundsätzlich bestehen. Die numerischen Überschwingerwerte aus 4.5 ändern sich jedoch mit L, B und Drehpunktlage; sie sind keine allgemeinen Konstanten.

### Besprochen und entschieden
Keine Produktentscheidung getroffen. O1-001 bleibt dem Projektinhaber vorbehalten.

### Rückfragen und Folgeentscheidungen
1. **O1-001 – Produktentscheidung:** Soll die oben vorgeschlagene Messregel (maximaler senkrechter Abstand der vier Eckpunkte zu den jeweils überschrittenen, unendlich fortgesetzten Außengrenzen) verbindlich festgelegt werden?
2. **Prüfart – gesonderte Entscheidung:** Soll der Grenzübertritt innerhalb des Zeitschritts erkannt werden, indem die Simulation entlang der berechneten Bahn am ersten Zeitpunkt d(t)=2 m anhält?
3. **Abschnitt 5.7 – Auslegung:** Ist das Anhalten auf der interpolierten ersten Grenzpose ausdrücklich als normale Fortschreibung der berechneten Bewegung und nicht als verbotene automatische Positionskorrektur zu verstehen? Ein Zurücksetzen oder Verschieben der Pose auf die Grenzlinie würde ich nicht vornehmen.
4. **Drehpunkt – technische Konkretisierung:** Welcher Punkt des Fahrzeugs ist der translatorische Referenz-/Drehpunkt? Die Beispielwerte in 4.5 nehmen den Fahrzeugmittelpunkt an. Ohne diese Festlegung bleibt der numerische Überschwinger parameterabhängig.
5. **Berührung – technische Konkretisierung:** Gilt ein Fahrzeugpunkt, der eine Außengrenze exakt berührt, bereits als außerhalb? Diese Frage beeinflusst insbesondere D18 bei B=2 m und ist in Abschnitt 5.6 als technisch offen benannt.

### Änderungsbedarf an bestehenden Dateien
Keiner. Es wird ausschließlich diese Berichtsdatei fortgeschrieben. Keine Änderung an app/, Spezifikationen, README, Rollenanweisungen oder docs/.

### Testergebnisse
Keine Softwaretests erforderlich und keine ausgeführt. Die Formeln und Beispielwerte wurden rechnerisch geprüft. Für die Mittelpunkt-Drehpunkt-Annahme ergeben sich bei 1/60 s als größte seitliche Punktverschiebung ca. 0,33735 m vorwärts und ca. 0,08761 m rückwärts. Die gleichwertigen Varianten A und B liefern in allen vier Beispielwinkeln exakt dieselben Werte. Variante C ist als nicht vereinbar gekennzeichnet.

### Selbstprüfung
- [x] Ausschließlich die in Abschnitt 2 genannten verbindlichen Dateien von main verwendet.
- [x] Verwendeter main-Commit dokumentiert.
- [x] Punkte 4.1 bis 4.8 behandelt.
- [x] Mindestens zwei Varianten/Berechnungswege verglichen; A und B als gleichwertig bewiesen.
- [x] Eckpunktbeweis einschließlich paralleler Kante geführt.
- [x] Beide Außengrenzen, Beispielmaße und parametrische Formeln behandelt.
- [x] Translation und Rotation im Zeitschritt gemeinsam hergeleitet; tempoabhängige Drehrate berücksichtigt.
- [x] Vorwärts- und Rückwärtsfahrt getrennt numerisch ausgewertet; Drehpunkt als Parameter benannt.
- [x] Genau eine Messregel und eine Prüfart empfohlen, beide ausdrücklich als Vorschlag.
- [x] D18 für B<2 m, B=2 m und B>2 m hergeleitet.
- [x] Keine Produktentscheidung und keine Implementierung.
- [x] Nur reports/simulation-berichte.md geändert.
- [ ] Pull Request eröffnet: nach dem Bericht-Commit auszuführen.
