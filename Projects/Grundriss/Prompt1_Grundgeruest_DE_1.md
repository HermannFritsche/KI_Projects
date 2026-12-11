# GrundrissStudio – Prompt 1: Grundgerüst

> In [lovable.dev](https://lovable.dev) als **ersten Prompt** in einem neuen Projekt eingeben.

---

```
Erstelle eine professionelle Grundriss-Editor-Web-App namens „GrundrissStudio"
nach der Zeichennorm DIN 1356.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TECHNOLOGIE-STACK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- React + TypeScript
- 2D-Canvas: Konva.js / react-konva
- 3D-Ansicht: React Three Fiber + Three.js (@react-three/fiber, @react-three/drei)
- Zustandsverwaltung: Zustand
- UI-Komponenten: shadcn/ui + Tailwind CSS
- Icons: Lucide React
- Export: jsPDF (PDF), canvg (SVG), eigener DXF-Writer

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GRUNDKONZEPT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Start als Einzelraum-Editor, erweiterbar zu einem vollständigen Grundriss
mit mehreren Räumen. Jeder Raum wird durch seine Wände definiert.
Alle Maße tragen symbolische Namen (z. B. L1, B1, H1), die sowohl in der
Zeichnung als auch in der Maßtabelle verwendet werden.
Zeichennorm: DIN 1356.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
MAßTABELLE (editierbare Seitenleiste)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Schwebendes Panel, immer sichtbar. Spalten: Symbol | Bezeichnung | Wert | Einheit.

Vorbefüllte Zeilen:
  L1   Raumlänge            5,00  m
  B1   Raumbreite           4,00  m
  H1   Raumhöhe             2,50  m
  WA1  Außenwandstärke      0,27  m
  WI1  Innenwandstärke      0,19  m

- Einheit umschaltbar pro Zeile: mm / cm / m (globaler Toggle + Zeilenoverride)
- Live-Konvertierung: Einheitenwechsel rechnet den angezeigten Wert sofort um
- Wertänderung aktualisiert die Zeichnung reaktiv (Two-Way-Binding)
- Symbolische Namen erscheinen als Bemaßungslabels in der 2D-Zeichnung
- Zeilen hinzufügen / löschen / umbenennen direkt im Panel

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2D-GRUNDRISS – BASIS-CANVAS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Maßstab: Automatisch – Zeichnung füllt den Canvas;
         aktueller Maßstab (z. B. „1:50") in der Statusleiste anzeigen.

RASTER & SNAP:
- Einstellbare Rasterweite (Eingabefeld, Standard 12,5 cm)
- Snap on/off (Tastaturkürzel: G)
- Fang an Wandendpunkten und Mittelpunkten
- Rasterlinien als hellgraue gepunktete Linien

WÄNDE (DIN 1356):
- Darstellung als Doppellinien-Polygon (Außen- + Innenfläche)
- Wandstärke frei konfigurierbar pro Wand,
  referenziert über symbolischen Namen aus der Maßtabelle
- Darstellung: schwarze Füllung zwischen den Wandlinien
- Bemaßungspfeile entlang der Wände (symbolischer Name + Wert)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
UI-LAYOUT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
+-----------------------------------------------------+
|  Werkzeugleiste (oben): Zeichnen | Auswahl | Ansicht | Export |
+----------+----------------------------+-----------+
|  Layer-  |                            | Maß-      |
|  Panel   |   CANVAS (2D / 3D)         | tabelle   |
|  (links) |                            | (rechts)  |
+----------+----------------------------+-----------+
|  Statusleiste: Maßstab | Cursor XY | Snap EIN/AUS |
+-----------------------------------------------------+

- Farbschema: Hell / Dunkel umschaltbar
- Sprache: Deutsch (alle Beschriftungen und Meldungen)
- Panel-Breiten per Drag anpassbar

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TASTATURKÜRZEL (Basis)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
W  Wand zeichnen     G  Raster ein/aus
Esc  Abbrechen       Strg+Z  Rückgängig
Strg+Y  Wiederholen  Leertaste  2D/3D umschalten

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ANFANGSZUSTAND (App-Start)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Ein leerer Raum mit 4 Wänden
- Maßtabelle vorbefüllt: L1=5,00m, B1=4,00m, H1=2,50m, WA1=0,27m, WI1=0,19m
- Raster EIN, Snap EIN, Rasterweite 12,5 cm
- 2D-Draufsicht, Zeichnung zentriert, Maßstab automatisch (~80 % des Canvas)
```
