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
- **Referenz** — Zielwerte, Konzentrations-Bewertung, Verhältnis-Tabelle und die
  zugrundeliegenden Formeln.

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
