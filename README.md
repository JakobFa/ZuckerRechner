# ZuckerRechner

Getränke- und Fueling-Rechner für Ultra-Distanzen, gebaut auf Basis der eigenen
RAG-Strategie (Race Across Germany, ~1.100 km Solo).

**Live:** https://jakobfa.github.io/ZuckerRechner/

## Was er rechnet

- **Mischung** — Malto- und Fructose-Menge, Salz und Konzentration aus Dauer, KH-Rate,
  Wassermenge und Natrium-Ziel. Das Malto:Fructose-Verhältnis wird automatisch nach
  der KH-Rate vorgeschlagen (3:1 bei ≤60 g/h bis 1:1 ab 110 g/h), lässt sich aber
  manuell überschreiben.
- **Konzentrat & Rucksack** — Flaschen dick angesetzt, Rucksack nur Wasser: wie viel
  Pulver in die Flasche, welche Flaschen-Konzentration daraus wird und wie viel
  Wasser zum Verdünnen auf 6–8 % im Magen nachgetrunken werden muss.
- **Trinkplan** — stundenweiser Plan über die gesamte Distanz. Schätzt die Schweißrate
  aus Temperaturverlauf (Tag/Nacht-Kurve), Intensität und Körpergewicht — oder nimmt
  eine selbst gemessene Rate. Rechnet daraus Trinkmenge, Aufteilung Drink/Wasser, die
  Konzentration die im Magen entsteht, Flüssigkeits- und Natriumbilanz sowie die
  Nachfüllstopps für Flaschen und Rucksack. Warnt, wenn das Defizit 2 % Körpergewicht
  übersteigt, wenn die Magenentleerungsgrenze greift oder wenn die KH-Rate mehr
  Trinkvolumen erzwingt als der Schweißverlust hergibt.
- **Referenz** — Zielwerte, Konzentrations-Bewertung, Verhältnis-Tabelle und die
  zugrundeliegenden Formeln.

## Modellannahmen im Trinkplan

- Temperaturverlauf: Sinuskurve mit Minimum um 4 Uhr und Maximum um 16 Uhr.
- Schweißrate ≈ (0,35 L/h + 45 ml/h je °C über 10 °C) × Intensitätsfaktor × kg/80.
  Grobe Faustformel — eine eigene Messung (Wiegen vor/nach einer Testfahrt, im
  Rechner eingebaut) ist deutlich genauer.
- Aufnahme ist auf die eingestellte Magenentleerungsgrenze gedeckelt (Default 1 L/h);
  was darüber hinaus verloren geht, läuft als Defizit auf.
- Schwelle für die Defizit-Warnung: 2 % Körpergewicht.

## Formeln

```
Gesamt-KH (g)     = Rate (g/h) × Dauer (h)
Malto (g)         = Gesamt-KH × Malto-Anteil
Fructose (g)      = Gesamt-KH × (1 − Malto-Anteil)
Konzentration (%) = Gesamt-KH (g) / Wasser (ml) × 100
Salz NaCl (g)     = Natrium-Ziel (mg/L) × Wasser (L) × 2,54 / 1000
Energie (kcal)    = KH (g) × 4
```

Faktor 2,54: Umrechnung Natrium → Kochsalz (NaCl ist zu ~39,3 % Natrium).

## Technik

Eine einzige `index.html` — kein Build, keine Abhängigkeiten. Lokal einfach die
Datei im Browser öffnen.

Keine medizinische Beratung.
