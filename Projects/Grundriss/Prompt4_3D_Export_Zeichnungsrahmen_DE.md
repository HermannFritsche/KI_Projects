# GrundrissStudio – Prompt 4: 3D-Ansicht, Export & Zeichnungsrahmen

> In Lovable als **Folge-Prompt** im selben Projekt eingeben, nachdem Prompt 3 umgesetzt ist.

---

```
Füge eine 3D-Ansicht, Exportfunktionen und einen normgerechten
Zeichnungsrahmen mit Schriftfeld hinzu.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3D-ANSICHT (React Three Fiber)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Umschalten: Schaltfläche 2D / 3D in der Werkzeugleiste (oder Split-Screen-Modus).

Die 3D-Szene wird aus den 2D-Daten aufgebaut:
- Wände werden auf H1 (Raumhöhe aus Maßtabelle) extrudiert
- Wandtextur: Putz / Beton (subtiles Grau)
- Bodentextur: helles Holz oder Fliesen
- Decke: flaches Weiß
- Türen: Wandausschnitte + Türblatt-Geometrie
- Fenster: Wandausschnitte + Glas (transparentes Blau)
- Heizkörper / Armaturen als einfache 3D-Objekte

PERSPEKTIVSTEUERUNG:
  Dropdown: Perspektive | Isometrisch | Draufsicht | Vorderansicht | Seitenansicht
  Maus:     Orbit (Links-Ziehen), Zoom (Scroll), Schwenken (Rechts-Ziehen)
  Touch:    Pinch-Zoom, Zwei-Finger-Schwenken
  Tastatur: 1=Oben, 2=Vorne, 3=Seite, 4=ISO, 5=Perspektive
  Ansicht-Reset-Schaltfläche

Installationssymbole werden in der 3D-Ansicht nicht dargestellt
(optionaler Toggle: Wandmarkierungen ein/aus).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ZEICHNUNGSRAHMEN – DIN 824
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Wird beim Druck- und Export-Modus automatisch erzeugt.
Format im Export-Dialog wählbar.

Rahmenabmessungen:
  Format  Links (Heftrand)  Rechts  Oben   Unten
  A4      20 mm             10 mm   10 mm  10 mm
  A3      25 mm             10 mm   10 mm  10 mm
  A2      25 mm             10 mm   10 mm  10 mm
  A1      25 mm             10 mm   10 mm  10 mm

- Außenrahmen: Linienstärke 0,35 mm
- Innenrahmen / Zeichnungsfeld: Linienstärke 0,70 mm
- Mittelmarkierungen an allen 4 Seiten (Länge 10 mm, 0,35 mm)
- Zuschnittmarken an den Ecken

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SCHRIFTFELD – DIN ISO 7200
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Position: unten rechts im Zeichnungsfeld.
Breite: 180 mm. Zeilenhöhe: 7 mm (Pflichtfelder), 5 mm (ergänzende Felder).
Schriftart: DIN 1451 Engschrift oder Fallback Arial Narrow, 3,5 mm Schrifthöhe.
Darstellung als SVG-Overlay beim Export.

Pflichtfelder (DIN ISO 7200 Abschnitt 4):
  1   Rechtsinhaber       Firmenname (editierbar)
  2   Zeichnungsnummer    Automatisch oder manuell (z. B. GRS-001)
  3   Revisionsnummer     Rev. A / B / C … (editierbar)
  4   Blattnummer         Blatt X von Y (automatisch)
  5   Zeichnungstitel 1   Projektname (editierbar)
  6   Zeichnungstitel 2   Raumbezeichnung (editierbar)
  7   Maßstab             Automatisch aus Zeichnung (z. B. 1:50)
  8   Projektionsmethode  Symbol 1. oder 3. Winkelprojektion
  9   Maßeinheit          mm / cm / m (aus globaler Einstellung)
  10  Erstellungsdatum    Automatisch (TT.MM.JJJJ)
  11  Erstellt von        Editierbar

Ergänzende Felder (empfohlen):
  12  Geprüft von + Datum
  13  Freigegeben von + Datum
  14  Normbezug (DIN 1356, DIN ISO 7200)
  15  Änderungsprotokoll (Index, Datum, Beschreibung, Kürzel)

Implementierung:
- Alle Felder im Druck-Vorschau-Dialog inline editierbar (Klick auf Feld)
- Werte werden im Projektzustand gespeichert (localStorage)
- Logo-Upload möglich: PNG/SVG, max. 50 × 20 mm, oben links im Schriftfeld
- Änderungsprotokoll rechts neben dem Schriftfeld oder eigener Rahmen oben links

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EXPORT-DIALOG
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Format:    [ PNG ] [ PDF ] [ SVG ] [ DXF ]
Papier:    [ A4 hoch ] [ A4 quer ] [ A3 quer ] [ A2 quer ] [ A1 quer ]
Inhalt:    [ Aktuelle Ansicht ] [ Alle Layer ] [ Layer auswählen … ]
Maßstab:   [ Automatisch ] [ 1:25 ] [ 1:50 ] [ 1:100 ] [ 1:200 ]
Einschließen:
  ☑ Bemaßungslabels   ☑ Layer-Legende
  ☑ Zeichnungsrahmen (DIN 824)   ☑ Schriftfeld (DIN ISO 7200)

DXF-Export: Wände als LINE/POLYLINE-Entities, Symbole als BLOCK-Referenzen,
            Layer bleiben erhalten.
SVG-Export: Vektorgetreue Ausgabe, vollständig skalierbar,
            alle sichtbaren Layer enthalten.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
VOLLSTÄNDIGE TASTATURKÜRZEL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
W  Wand            D  Tür               F  Fenster
E  Elektro         H  Heizung           S  Sanitär
G  Raster          Esc  Abbrechen       Entf  Löschen
Strg+Z  Rückgängig Strg+Y  Wiederholen  Strg+E  Export
Leertaste  2D/3D umschalten
1  Draufsicht   2  Vorderansicht   3  Seitenansicht
4  Isometrisch  5  Perspektive
```

---

*Normbasis: DIN 1356 · DIN 824 · DIN ISO 7200 · DIN VDE · DVGW*
