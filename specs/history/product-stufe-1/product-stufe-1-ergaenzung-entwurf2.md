# Produktspezifikation – Ausbaustufe 1: Fahren – Konsolidierte Ergänzung D15 bis D26

**Status: ENTWURF – NICHT FREIGEGEBEN**

**Dokument:** `specs/product-stufe-1-ergaenzung-entwurf2.md`  
**Ergänzt:** `specs/product-stufe-1-entwurf2.md` (Entwurf, Stand Commit `f485c49`, unverändert), im Folgenden „Ausgangsspezifikation“  
**Vorgängerfassung:** `specs/product-stufe-1-ergaenzung-entwurf.md` (Entwurf, Stand Commit `4a6c45f`, unverändert). Ihre Vorschläge und offenen Fragen O1-002 bis O1-008 sind durch die hier dokumentierten Entscheidungen überholt.  
**Geltungsbereich:** DriveSim, Ausbaustufe 1 „Fahren“  
**Verbindlichkeit:** Die Entscheidungen D15 bis D26 sind vom Projektinhaber bestätigt. Das Dokument selbst ist nicht freigegeben und bis zur ausdrücklichen Freigabe keine Implementierungsgrundlage.

## 1. Zweck und Leseschlüssel

Diese Datei fasst D15 bis D26 thematisch zusammen und gleicht sie mit den Anforderungen, Prüfschritten und Konflikten der Ausgangsspezifikation ab. Beide Dokumente sind zusammen zu lesen. Wo der ältere Text einer der Entscheidungen D15 bis D26 widerspricht, nennt Abschnitt 4 die abgeglichene Fassung.

| Kennzeichnung | Bedeutung |
|---|---|
| **[ENTSCHEIDUNG PROJEKTINHABER]** | Bestätigte Produktentscheidung. |
| **[FOLGERUNG]** | Ergibt sich aus dem Zusammenwirken bestätigter Entscheidungen; keine neue Regel. |
| **[TECHNISCHE KONKRETISIERUNG OFFEN]** | Nicht durch eine Entscheidung festgelegt. Gehört in die technischen Spezifikationen und ist keine Produktentscheidung. |
| **[OFFEN – PROJEKTINHABER]** | Fachliche Entscheidung fehlt. |

## 2. Übersicht

| Thema | Entscheidungen | Abschnitt | Bezug zur Ausgangsspezifikation |
|---|---|---|---|
| Ausrollen ohne Gas | D15, D24 | 3.1 | 5.3 (D3) |
| Richtungswechsel und gleichzeitige Eingaben | D16, D21 | 3.2 | 4.2 (D2), 5.3 (D3) |
| Neustart und Ausgangszustand | D17, D23 | 3.3 | 4.3 (D8) |
| Rote Markierung und Straßenbegrenzungen | D18, D22 | 3.4 | 5.1 (D4, D9), 5.5 (D5), 5.7 (D6) |
| Verlust des Fensterfokus | D19 | 3.5 | 4.3 (D8), 4.4 (D14) |
| Geschwindigkeitsabhängige Lenkung | D20, D25, D26 | 3.6 | 5.4 (D13) |

## 3. Entscheidungen

### 3.1 Ausrollen ohne Gas (D15, D24)

**[ENTSCHEIDUNG PROJEKTINHABER – D15, D24]**

- Werden weder Gas noch Bremse betätigt, verliert das Fahrzeug kontinuierlich Geschwindigkeit.
- Die Verzögerung ist konstant und beträgt verbindlich **1 m/s²**.
- Sie ist unabhängig vom Antriebssystem.
- Das Fahrzeug kommt dadurch auch ohne Bremse vollständig zum Stillstand.
- Bei aktiver Gas- oder Bremseingabe gelten die dafür definierten Regeln.

**[FOLGERUNG]** Der Fahrwiderstand verändert die Werte 5 m/s² (Beschleunigung) und 9 m/s² (Bremsung) nicht, weil er nur ohne Gas- und Bremseingabe gilt. Rechnerisch ergibt sich:

| Ausgangstempo | Zeit bis zum Stillstand | Rollstrecke |
|---|---:|---:|
| 72 km/h vorwärts (20 m/s) | 20 s | 200 m |
| 18 km/h rückwärts (5 m/s) | 5 s | 12,5 m |

### 3.2 Richtungswechsel und gleichzeitige Eingaben (D16, D21)

**[ENTSCHEIDUNG PROJEKTINHABER – D16]** Wird während der Vorwärtsfahrt die Rückwärtsrichtung oder während der Rückwärtsfahrt die Vorwärtsrichtung betätigt:

1. Das Fahrzeug wird zunächst mit 9 m/s² bis zum Stillstand abgebremst.
2. Erst nach Erreichen des Stillstands beginnt die Beschleunigung in die gewünschte Richtung.
3. Die Beschleunigung beträgt 5 m/s².

**[ENTSCHEIDUNG PROJEKTINHABER – D21]**

- Gleichzeitig betätigte Vorwärts- und Rückwärtseingaben heben sich auf.
- Es erfolgt weder eine Beschleunigung noch eine durch D16 ausgelöste Bremsung.
- Das Fahrzeug rollt gegebenenfalls aufgrund seiner Bewegung und des Fahrwiderstands aus.
- D16 greift erst, wenn ausschließlich die Gegenrichtung zur aktuellen Bewegung betätigt wird.

**[FOLGERUNG]** Zusammen mit D2 und D15 ergibt sich vollständig:

| Leertaste | Vorwärts/Rückwärts | Verhalten |
|---|---|---|
| gedrückt | beliebig | Bremsung mit 9 m/s² bis zum Stillstand, kein Antrieb |
| nicht gedrückt | keine Taste | Ausrollen mit 1 m/s² |
| nicht gedrückt | beide | Ausrollen mit 1 m/s² |
| nicht gedrückt | nur Bewegungsrichtung, oder eine Richtung aus dem Stillstand | Beschleunigung mit 5 m/s² bis zum jeweiligen Höchsttempo |
| nicht gedrückt | nur Gegenrichtung | Bremsung mit 9 m/s² bis zum Stillstand, danach Beschleunigung mit 5 m/s² |

- „Bewegungsrichtung“ ist die tatsächliche Bewegung, nicht die gedrückte Taste. Bis zum Stillstand bleiben Vorzeichen der Geschwindigkeitsanzeige (D12), Wirkrichtung der Lenkung (D13) und maßgebliches Höchsttempo (D20) unverändert.
- Bleibt die Gegenrichtung gedrückt, folgt die Beschleunigung ohne erneuten Tastendruck. Wird sie vorher losgelassen, rollt das Fahrzeug aus (D2, D15).

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Wie der Stillstand im Zeitschritt erreicht wird, ohne übersprungen zu werden.

### 3.3 Neustart und Ausgangszustand (D17, D23)

**[ENTSCHEIDUNG PROJEKTINHABER – D17, D23]** Ein Neustart setzt das Fahrzeug vollständig in seinen ursprünglichen Ausgangszustand zurück:

| Eigenschaft | Festlegung |
|---|---|
| Fahrspur | Mittlere der drei Fahrspuren, Fahrzeug vollständig innerhalb der Spur |
| Längsposition | Festgelegte Startposition |
| Seitliche Position | Mittig auf der Fahrspur |
| Ausrichtung | Parallel zur Straße, vorwärts |
| Geschwindigkeit | 0 km/h |
| Simulationszustand | Bereit |

Ein Neustart startet die Simulation nicht automatisch. Der Benutzer muss erneut „Start“ drücken.

**[FOLGERUNG]**

- Als „ursprünglicher Ausgangszustand“ gilt diese Startlage auch beim ersten Öffnen der Anwendung.
- Das Fahrzeug steht nach dem Neustart vollständig auf der Fahrbahn. `offRoad`, rote Markierung und Abbruchmeldung sind damit zurückgesetzt.
- Die Fahrzeugbreite muss in eine Fahrspur passen.
- Die Grenzen des Neustarts aus D8 gelten weiter: Einstellungen, gespeicherte Daten und Projektdateien bleiben unberührt.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Der Koordinatenwert der festgelegten Startposition in Längsrichtung.

### 3.4 Rote Markierung und Straßenbegrenzungen (D18, D22)

**[ENTSCHEIDUNG PROJEKTINHABER – D18]**

- Die rote Markierung erscheint, sobald das Fahrzeug die Fahrbahn teilweise verlässt.
- Sie bleibt bestehen, solange sich irgendein Teil des Fahrzeugs außerhalb der Fahrbahn befindet, also auch bei vollständigem Verlassen.
- Sie verschwindet erst, wenn das Fahrzeug wieder vollständig auf der Fahrbahn ist.

**[ENTSCHEIDUNG PROJEKTINHABER – D22]**

- In Ausbaustufe 1 existieren ausschließlich zwei seitliche Außengrenzen der Straße. D18 gilt für beide.
- Es gibt keine zusätzliche Begrenzung am Anfang oder Ende der Straße.
- Weitere Begrenzungen können in späteren Ausbaustufen ergänzt werden.

**[FOLGERUNG]**

- Die rote Markierung ist genau dann sichtbar, wenn `offRoad = true` gilt (D5). Die Statusanzeige „Außerhalb der Fahrbahn“ erscheint im selben Zeitraum (D6).
- Nach dem Abbruch an der 2-Meter-Grenze bleibt das Fahrzeug bis zum Neustart rot; zusätzlich erscheint die Abbruchmeldung (D6).
- Die Oberfläche stellt den gelieferten Zustand dar und berechnet ihn nicht selbst (D6).

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Fahrzeugmaße und die Behandlung der exakten Berührung einer Grenze.

### 3.5 Verlust des Fensterfokus (D19)

**[ENTSCHEIDUNG PROJEKTINHABER – D19]**

| Zustand beim Fokusverlust | Verhalten |
|---|---|
| Bereit | Der Zustand bleibt unverändert. |
| Läuft | Die Simulation wird automatisch pausiert und die aktive Eingabe wird zurückgesetzt. |
| Abgebrochen/Beendet | Der Zustand bleibt erhalten. Keine Umwandlung in eine normale Pause. |

**[FOLGERUNG]**

- „Abgebrochen/Beendet“ bezeichnet den nicht fortsetzbaren Halt nach Erreichen der 2-Meter-Grenze (4.3, D7).
- Den Zustand „regulär pausiert“ nennt D19 nicht. Nach D14 bleibt er pausiert, bis der Benutzer bewusst fortsetzt.
- Das Zurücksetzen aktiver Eingaben gilt nach D14 bei jedem Fokusverlust. D19 schränkt es nicht ein.
- Nach der Rückkehr führt aus „Bereit“ nur „Start“ weiter, aus der Pause „Fortsetzen“ und nach einem Abbruch nur „Neustart“.

**[TECHNISCHE KONKRETISIERUNG OFFEN]** Interne Zustandsnamen und die Verarbeitungsreihenfolge, wenn Fokusverlust und Abbruch zusammentreffen. Das Ergebnis darf keine fortsetzbare Pause sein.

### 3.6 Geschwindigkeitsabhängige Lenkung (D20, D25, D26)

**[ENTSCHEIDUNG PROJEKTINHABER – D20, D25, D26]**

- Die Lenkstärke hängt von der relativen Geschwindigkeit ab. Messgröße ist die **Drehgeschwindigkeit der Fahrzeugausrichtung (Yaw-Rate)**, nicht die Kurvenkrümmung.
- Bei sehr niedriger Geschwindigkeit ist die Lenkung schwach. Sie nimmt bis zum Maximum bei **40 %** des jeweiligen Höchsttempos zu und danach wieder ab.
- Bei Höchstgeschwindigkeit beträgt der Lenkfaktor **30 %**.
- Die maximale Drehrate beträgt **45°/s**, bei Höchstgeschwindigkeit sind es somit 13,5°/s.
- Das Verhalten gilt vorwärts und rückwärts, jeweils relativ zum entsprechenden Höchsttempo.
- Die Lenkwirkung beim Rückwärtsfahren bleibt entgegengesetzt zur Vorwärtsfahrt.
- Die Straße bleibt in Ausbaustufe 1 gerade.

Verbindliche Lenkfunktion:

```text
r = |v| / v_max        (v_max = Höchsttempo der jeweiligen Fahrtrichtung)

für 0 ≤ r ≤ 0,4:       x = r / 0,4
                       f(r) = x · (2 − x)

für 0,4 < r ≤ 1:       y = (r − 0,4) / 0,6
                       f(r) = 1 − 0,7 · y² · (3 − 2y)

Drehrate:              ω(v) = 45°/s · f(r)
```

Die Funktion hat einen stetigen Übergang ohne Sprünge oder Knicke.

**[FOLGERUNG]** Aus der Funktion berechnete Werte (gerundet):

| Anteil am Höchsttempo | Vorwärts | Rückwärts | Lenkfaktor | Drehrate |
|---:|---:|---:|---:|---:|
| 0 % | 0 km/h | 0 km/h | 0,00 | 0°/s |
| 5 % | 3,6 km/h | 0,9 km/h | 0,23 | 10,5°/s |
| 20 % | 14,4 km/h | 3,6 km/h | 0,75 | 33,8°/s |
| 40 % | 28,8 km/h | 7,2 km/h | 1,00 | 45°/s |
| 60 % | 43,2 km/h | 10,8 km/h | 0,82 | 36,8°/s |
| 80 % | 57,6 km/h | 14,4 km/h | 0,48 | 21,7°/s |
| 100 % | 72 km/h | 18 km/h | 0,30 | 13,5°/s |

- Im Stillstand ist die Drehrate null; das entspricht D13, Punkt 1.
- `ω(v)` ist der Betrag der Drehrate bei genau einer aktiven Lenkrichtung. Ohne Lenkeingabe oder bei gleichzeitigem Links und Rechts (D2) ist die Drehrate null.
- Eine Linkseingabe dreht das Fahrzeug bei Vorwärtsfahrt nach links und bei Rückwärtsfahrt nach rechts; für eine Rechtseingabe gilt das Umgekehrte (D13, Punkte 2 und 3).
- Maßgeblich ist das tatsächliche Tempo, auch beim Ausrollen und Bremsen.

**Hinweis auf eine Auswirkung:** Weil die 45°/s für beide Richtungen gelten, sind Kurven rückwärts deutlich enger. Beim Lenkmaximum beträgt der rechnerische Kurvenradius vorwärts rund 10,2 m und rückwärts rund 2,5 m. Das ist mit den Entscheidungen vereinbar und sollte bei der Browser-Vorführung bewusst beurteilt werden.

## 4. Abgleich mit der Ausgangsspezifikation

### 4.1 Entscheidungskonflikte und frühere Fragen

| Nr. | Inhalt | Geklärt durch | Ergebnis |
|---|---|---|---|
| K1, O1-002 | D13, Punkt 5, und QA-14: Lenkempfindlichkeit sinkt mit steigendem Tempo | D20, D26 | Geklärt. Bis 40 % steigt die Lenkstärke, erst danach sinkt sie. Messgröße ist die Drehrate. |
| K2, O1-003 | Vorwärts und Rückwärts gleichzeitig | D21 | Geklärt. Die Eingaben heben sich auf; D16 greift nur bei ausschließlicher Gegenrichtung. |
| K3, O1-004 | D14 pausiert ohne Einschränkung auf einen Zustand | D19 | Geklärt. Automatisch pausiert wird nur die laufende Simulation. |
| K4, O1-005 | „Andere Begrenzung“ in der früheren Fassung von D18 | D22 | Geklärt. Es gibt nur zwei seitliche Außengrenzen. |
| K5 | P1-010: „Fortsetzen ist erst nach einem Neustart möglich“ | D17 | Geklärt. Nach dem Neustart ist „Start“ erforderlich, nicht „Fortsetzen“. |
| O1-006 | Startlage | D17, D23 | Geklärt. Offen ist nur der technische Koordinatenwert in Längsrichtung. |
| O1-007 | Fahrwiderstand | D15, D24 | Geklärt: 1 m/s². |
| O1-008 | Lenkfunktion und Endwert | D25, D26 | Geklärt: Funktion übernommen, Endwert 30 %. |
| **O1-001** | **Messregel der 2-Meter-Grenze bei gedrehtem Fahrzeug** | – | **Ausdrücklich offen, siehe Abschnitt 6.** |

D15 bis D26 widersprechen sich untereinander nicht. D23 bestätigt D17, D24 bestätigt D15, und D25 sowie D26 bestätigen D20.

### 4.2 Betroffene Anforderungen

Nicht genannte Anforderungen bleiben unverändert. Die Ausgangsspezifikation selbst wird durch diese Tabelle nicht geändert.

| Stelle | Abgeglichene Fassung |
|---|---|
| 4.2 (D2), P1-004 | Gegenläufige Fahreingaben heben sich auf; das Fahrzeug rollt dabei aus (D21, D15). Ausschließliche Gegenrichtung löst den Richtungswechsel nach D16 aus. |
| 4.3 (D8), P1-012, P1-013 | „Definierter Anfangszustand“ ist die Startlage aus Abschnitt 3.3. Nach dem Neustart ist die Simulation bereit und beginnt erst mit „Start“. |
| 4.3, 4.4 (D14), P1-018 | Automatisches Pausieren gilt nur für die laufende Simulation. „Bereit“ und „Abgebrochen/Beendet“ bleiben erhalten. |
| 5.1 (D4, D9), P1-002, P1-008 | Bestätigt: ausschließlich zwei seitliche Außengrenzen, keine Begrenzung in Längsrichtung. |
| 5.3 (D3), P1-005, P1-006 | Nach dem Loslassen des Antriebs bleibt die Bewegung zunächst bestehen und nimmt mit 1 m/s² ab. |
| 5.4 (D13), Punkt 5, P1-007 | Die Lenkempfindlichkeit sinkt erst oberhalb von 40 % des jeweiligen Höchsttempos. Darunter steigt sie. |
| 5.4, technische Konkretisierung; 11.2, Lenkfunktion | Durch D26 festgelegt, nicht mehr offen. |
| 5.7 (D6), P1-011 | Rot bei teilweisem und vollständigem Verlassen. |
| P1-010 | Nach dem Abbruch ist ein Neustart und danach ein erneuter „Start“ erforderlich. |
| Abschnitt 12, Kurzinhalt zu D13 | „Lenkempfindlichkeit sinkt“ ist im Sinne von D20 zu lesen. |

### 4.3 Betroffene Prüfschritte

Dies sind abgeleitete Prüfvorschläge, keine Testergebnisse. Nicht genannte Prüfschritte bleiben unverändert. Numerische Toleranzen fehlen weiterhin (Abschnitt 9.3 der Ausgangsspezifikation); ohne sie sind die Zahlenwerte Sollwerte ohne festgelegte zulässige Abweichung.

| QA-ID | Abgeglichenes erwartetes Ergebnis |
|---|---|
| QA-02, QA-03 | Nach dem Loslassen endet der Fahrbefehl; das Fahrzeug rollt aus. |
| QA-06 | Während der Fahrt W und S zugleich: keine Beschleunigung, keine Bremsung mit 9 m/s², Ausrollen mit 1 m/s². Wird danach nur die Gegenrichtung gehalten, folgt D16. |
| QA-11 | Nach dem Loslassen nimmt das Tempo mit 1 m/s² bis zum Stillstand ab; bei Betätigung der Bremse mit 9 m/s². |
| QA-12 | Unverändert; die Drehrate im Stillstand beträgt 0°/s. |
| QA-13 | Rückwärts gelten entgegengesetzte Drehrichtung und dieselbe Lenkfunktion, bezogen auf 18 km/h. |
| QA-14 | Die Drehrate steigt bis 40 % des jeweiligen Höchsttempos auf 45°/s und sinkt danach bis 13,5°/s. Sollwerte: Tabelle in 3.6. Vorwärts und rückwärts prüfen. |
| QA-18, QA-31 | Rot ab teilweisem Verlassen, durchgehend bis zur vollständigen Rückkehr, an beiden Außengrenzen. |
| QA-21, QA-24 | Nach dem Neustart liegt der Ausgangszustand aus 3.3 vor. Die Simulation läuft erst nach „Start“. |
| QA-25 | Zusätzlich in „Bereit“, „pausiert“ und „Abgebrochen/Beendet“ prüfen: Der Zustand bleibt jeweils erhalten. |

Neue Prüfvorschläge:

| Prüf-ID | Bezug | Prüfschritt | Erwartetes Ergebnis |
|---|---|---|---|
| E-01 | D16 | Bei Vorwärtsfahrt ausschließlich Rückwärts halten; umgekehrt wiederholen. | Verzögerung 9 m/s² bis zum Stillstand, danach Beschleunigung 5 m/s² in die neue Richtung. |
| E-02 | D17, D23 | Anwendung öffnen, Ausgangszustand festhalten, fahren und lenken, dann neu starten. | Die Ausgangszustände stimmen überein und entsprechen 3.3. |
| E-03 | D18 | Fahrzeug vollständig neben die Fahrbahn bewegen, ohne die 2-Meter-Grenze zu erreichen. | Fahrzeug bleibt rot. Die Ausführbarkeit hängt von Fahrzeugbreite und O1-001 ab. |

## 5. Offene technische Umsetzungsdetails

Diese Punkte sind durch D15 bis D26 nicht festgelegt. Sie sind keine Produktentscheidungen. Würde ihre Festlegung das beobachtbare Verhalten ändern, ist der Projektinhaber zu fragen.

- Berechnung im festen Zeitschritt einschließlich Erreichen des exakten Stillstands und Begrenzung auf das Höchsttempo (`specs/car.md`, `specs/simulation.md`);
- Koordinatenwert der Startposition in Längsrichtung (`specs/road.md`, `specs/simulation.md`);
- Fahrzeugmaße, Fahrbahn- und Spurbreite, exakte Berührung einer Grenze (`specs/car.md`, `specs/road.md`);
- Lage des Drehpunkts im Fahrzeug, um den sich die Ausrichtung ändert (`specs/car.md`);
- Zustandsnamen, Übergänge und Verarbeitungsreihenfolge (`specs/simulation.md`, `specs/ui.md`);
- interne Winkeleinheit und Schnittstellenfelder (`specs/simulation.md`);
- numerische Toleranzen und Messverfahren.

## 6. Offene Produktentscheidung

**[OFFEN – PROJEKTINHABER] O1-001 – Blockierend – `specs/road.md`, `specs/car.md`, `specs/simulation.md`:** Wie wird die größte Entfernung zwischen äußerer Fahrbahngrenze und äußerstem Punkt des Fahrzeugrechtecks bei gedrehtem Fahrzeug gemessen? Der vollständige Wortlaut steht in Abschnitt 11.1 der Ausgangsspezifikation.

D15 bis D26 beantworten diese Frage nicht. D22 legt nur fest, welche Grenzen es gibt, nicht wie der Abstand gemessen wird. QA-20 bleibt bis zur Klärung nicht vollständig ausführbar.

## 7. Status und Freigaberegel

Diese Datei bleibt **Entwurf – nicht freigegeben**. Sie ändert weder die Ausgangsspezifikation noch die Vorgängerfassung. Ein Pull Request und seine Zusammenführung sind keine Freigabe. Über O1-001, die Übernahme in die Ausgangsspezifikation und die Freigabe entscheidet ausschließlich der Projektinhaber; maßgeblich ist die Freigabetabelle der README.
