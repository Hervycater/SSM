# Entscheidungen zur 2-Meter-Abbruchgrenze (D27 bis D30)

Der Projektinhaber hat diese Entscheidungen getroffen. Der Product Manager hat sie nur dokumentiert; die Entscheidungstexte stammen wörtlich aus dem Arbeitsauftrag des Projektinhabers vom 01.01.2027.

## D27 – Geometrische Messregel

- **Entscheidungs-ID:** D27
- **Status:** beschlossen
- **Entscheidungsdatum:** 01.01.2027
- **Entschieden durch:** Projektinhaber
- **Analyse:** O1-001, `reports/simulation-berichte.md`
- **Produktspezifikation:** `specs/product-stufe-1.1.md`, Version 1.1, Abschnitt 5.7 (Messregel) und Abschnitt 10

**Entscheidungstext**

Die Entfernung zur Fahrbahn wird anhand der vier Fahrzeugecken gemessen.

Für jede Fahrzeugecke, die außerhalb einer der beiden äußeren Fahrbahngrenzen liegt, wird der senkrechte Abstand zur entsprechenden, geradlinig und unendlich verlängert gedachten Fahrbahngrenze bestimmt.

Maßgeblich ist der größte dieser Abstände über alle vier Fahrzeugecken und beide Fahrbahnseiten.

## D28 – Erkennung innerhalb eines Zeitschritts

- **Entscheidungs-ID:** D28
- **Status:** beschlossen
- **Entscheidungsdatum:** 01.01.2027
- **Entschieden durch:** Projektinhaber
- **Analyse:** O1-001, `reports/simulation-berichte.md`
- **Produktspezifikation:** `specs/product-stufe-1.1.md`, Version 1.1, Abschnitt 5.7 (Abbruchbedingung) und Abschnitt 10

**Entscheidungstext**

Die Simulation muss den ersten Zeitpunkt erkennen, an dem die Abbruchbedingung innerhalb eines Zeitschritts erreicht wird.

Die Simulation wird an diesem Zeitpunkt angehalten. Das Fahrzeug verbleibt an seiner tatsächlichen Position und Orientierung auf der berechneten Bewegungstrajektorie.

Eine nachträgliche Positionskorrektur ist nicht zulässig.

## D29 – Geometrischer Fahrzeugmittelpunkt

- **Entscheidungs-ID:** D29
- **Status:** beschlossen
- **Entscheidungsdatum:** 01.01.2027
- **Entschieden durch:** Projektinhaber
- **Analyse:** O1-001, `reports/simulation-berichte.md`
- **Produktspezifikation:** `specs/product-stufe-1.1.md`, Version 1.1, Abschnitt 5.5 (Referenzpunkt) und Abschnitt 10

**Entscheidungstext**

Der geometrische Mittelpunkt des Fahrzeugrechtecks ist der translatorische Referenzpunkt des Fahrzeugs.

Die Position und die Rotation des Fahrzeugs beziehen sich auf diesen Mittelpunkt.

## D30 – Abbruch bei exakt 2,00 Metern

- **Entscheidungs-ID:** D30
- **Status:** beschlossen
- **Entscheidungsdatum:** 01.01.2027
- **Entschieden durch:** Projektinhaber
- **Analyse:** O1-001, `reports/simulation-berichte.md`
- **Produktspezifikation:** `specs/product-stufe-1.1.md`, Version 1.1, Abschnitt 5.7 (Abbruchbedingung) und Abschnitt 10

**Entscheidungstext**

Die Simulation wird abgebrochen, sobald der maximale geometrische Abstand den Wert von 2,00 Metern erreicht oder überschreitet.

Die Abbruchbedingung lautet:

`d_max(t) >= 2.00 m`

Der Abbruch erfolgt somit bereits bei exakt 2,00 Metern.
