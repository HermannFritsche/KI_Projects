# CBC Laser-Drohnenabwehr – Chat-Zusammenfassung

**Datum:** 15.–16. Dezember 2026  
**Thema:** Laserphysik → Drohnenabwehrsystem (CBC-Faserlaser-Array)  
**Artefakte:** 2 PDF-Dossiers, 1 Laserphysik-Tutorial-PDF, 5 SVG-Array-Skizzen

---

## 1  Gesprächsverlauf & Prompts

### 1.1  Phase 1 – Laserphysik (Q&A)

| # | Prompt | Kernaussage der Antwort |
|---|--------|------------------------|
| 1 | *„Welcher Natur ist ein Laserstrahl? Kann ein Laserstrahl durch ein E- oder M-Feld beeinflusst werden?"* | TEM-Welle, E⊥B⊥k; Magnetfeld lenkt schwach (Faraday), E-Feld keine direkte Ablenkung |
| 2 | *„These: Welche physikalische Größe wechselwirkt mit Photonen?"* | Elektrische Ladung dominiert (Faktor 10¹¹); danach magnetisches Moment, Gravitation, QED-Photon-Photon |
| 3 | *„Tritt eine Wechselwirkung zwischen Laserstrahlen auf?"* | Im Vakuum nein (Superposition), in Materie: χ⁽²⁾, χ⁽³⁾, SHG, OPA, XPM |
| 4 | *„Zeige mir 3 Realisierungen der nichtlin. Optik"* | SHG (BBO, 2ω), OPA (ωₚ→ωₛ+ωᵢ), optische Solitonen (GVD vs. SPM) |
| 5 | *„Können mit SPM mehrere Laser komprimiert werden? Vergrößert sich die Energiedichte?"* | SPM erzeugt Chirp → Gitterkompressor → kürzerer Puls, höhere Spitzenleistung ✓ |
| 6 | *„Welchen Effekt hat SHG bei Laserkopplung?"* | Kreuzterm 2·E_A·E_B im 2ω-Signal → Phasen-Fehlersignal für CBC; N⁴-Skalierung |

### 1.2  Phase 2 – Tutorial-PDF

| # | Prompt | Ergebnis |
|---|--------|---------|
| 7 | *„[Vorlage.py] Leite Tutorial aus Chat ab mit Grafiken"* | `Laserphysik_Tutorial.pdf` (8 Kapitel, 25 Glossareinträge, 8 Matplotlib-Grafiken) |
| 8 | *„Deutsche Sprache, TOC auf Deckblatt"* | PDF neu generiert mit deutschem Text, Inhaltsverzeichnis Seite 1 |
| 9 | *„Entzerre/vergrößere Grafiken, erkläre Fachtermini"* | SPM-Plot 2×2-Layout, Glossar-Kapitel ergänzt |

### 1.3  Phase 3 – Drohnenabwehrsystem

| # | Prompt | Ergebnis |
|---|--------|---------|
| 10 | *„Zeige Kristallstruktur die mehrere Laser bündelt"* | BBO-Kristall: trigonal R3c, Ba²⁺ + B₃O₆³⁻, χ⁽²⁾≈2 pm/V |
| 11 | *„Zeige 3 Lasertypen mit höchster Energiedichte"* | Yb-Faser, Nd:YAG, CO₂ – Yb-Faser optimal für CBC |
| 12 | *„Welche Laserquelle ist geeignet?"* → Drohnenabwehr | Yb-Faserlaser (CBC), λ=1070nm, η_WP≈35%, Quantendefekt 8,8% |
| 13 | *„Wie könnte ein System aus 6 Laser aussehen?"* | Hexagon-Array, r=10cm, CBC mit SHG-Phasenregelung |
| 14 | *„Verkleinerung Fokus auf 2 cm²"* | I = P/A berechnet für 2 cm²-Fokus |
| 15 | *„Leistungsdichte?"* | I = P/(π·r²) in MW/cm² |
| 16 | *„Fokusverdichtung auf 5mm Durchmesser"* | R(∅5mm) nach Beugungsgrenze berechnet |
| 17 | *„Durchmesser 2mm / 3mm"* | Tabellarische Reichweiten- und Intensitätsberechnung |
| 18 | *„Zeige Apertur-Array im Detail"* | SVG-Skizze: 6-fach Hexagon-Array |
| 19 | *„Konzentrisch 2. Laserring, 6→11 mit je 15kW"* | 6+11 Doppelring-Analyse, r₁=10cm, r₂=20cm |
| 20 | *„Vertausche Ringe, optimiere Array-Durchmesser"* | Pentagon-Innen (5), 12-fach Außen → 5+12 als optimal erkannt |
| 21 | *„Einzeldurchmesser 8cm (Klein) / 20cm (Groß)"* | Kleinsystem ∅49cm, Großsystem ∅107cm |
| 22 | *„Anzahl 11 Laser im äußeren Ring, 10kW – Klein/Großsystem?"* | Vollständige Parametertabelle |
| 23 | *„Zeichne Array-Skizze"* | SVG: 6+11 Pentagon+11-fach, Annotationen, Vergleichstabelle |
| 24 | *„Welche max. Einzelleistung ist ungekühlt realisierbar?"* | 100–300W passiv, ~1kW Heat-Pipe, 10kW nur Wasserkühlung |
| 25 | *„Was bedeutet Apertur?"* | Definition: Lichtdurchlassfläche, Öffnungsdurchmesser |
| 26 | *„Packe die Segmente max. dicht"* | Optimierung 6+11→5+12: Pentagon+12-fach, ∅49cm (−2,4cm) |
| 27 | *„Fasse Systemdaten zu Dossier"* | `CBC_Drohnenabwehr_Dossier.pdf` (5 Seiten, ReportLab) |
| 28 | *„Verwende für Dossier die Vorlage"* | `CBC_Dossier_Vorlage.pdf` (Formatvorlage, DejaVu-Fonts, InfoBoxen) |
| 29 | *„Fasse Chat, Prompts und Artefakte zusammen – strukturiertes MD-File"* | Diese Datei |

---

## 2  Physikalische Grundlagen

### 2.1  Laserphysik

```
Laserlicht:        TEM-Welle, E⊥B⊥k, kohärent, monochomatisch, kollimiert
Wechselwirkung:    Elektrische Ladung (dominant), mag. Moment, Gravitation (QED)
Nichtlin. Optik:   P(E) = ε₀·[χ⁽¹⁾E + χ⁽²⁾E² + χ⁽³⁾E³ + ...]
SHG:               2×ω → 2ω  |  BBO-Kristall, θ_PM≈22°
OPA:               ωₚ → ωₛ + ωᵢ  |  Abstimmbarer Ausgang
SPM:               Selbst-Phasen-Modulation → Spektralverbreiterung → Kompression
Soliton:           GVD vs. SPM im Gleichgewicht (Glasfaser)
```

### 2.2  CBC-Prinzip (Coherent Beam Combining)

```
Intensitätsgewinn:  N² (nicht N) bei phasenkohärenter Überlagerung
N=17:               17² = 289× gegenüber Einzellaser
Phasendetektion:    SHG-Kreuzterm 2·E_ref·Eᵢ → Fehlersignal εᵢ
SHG-Signal:         ∝ N⁴ bei vollem Lock aller N Kanäle
Aktuator:           PZT-Spiegel pro Kanal, BW > 10 kHz
Referenz:           Kanal A1 (phasenfest, SHG-Quelle)
```

### 2.3  BBO-Kristall

```
Formel:             β-BaB₂O₄
Struktur:           Trigonal, Raumgruppe R3c
Bausteine:          Ba²⁺-Ionen + planare B₃O₆³⁻-Gruppen
Nichtlinearität:    χ⁽²⁾ ≈ 2 pm/V  (d₂₂-Koeffizient)
Phasenanpassung:    θ_PM ≈ 22° (Typ I, 1070→535nm)
Lieferanten:        Eksma Optics, Crystech, CASTECH
```

---

## 3  Systemdaten (finale Konfiguration)

### 3.1  Array-Konfiguration: 5+12 Pentagon (optimal)

| Parameter | Wert |
|-----------|------|
| Topologie | 5× Pentagon innen (72°) + 12× außen (30°) |
| Kanäle gesamt | N = 17 |
| Einzelleistung | 10 kW/Kanal |
| Gesamtleistung | 170 kW |
| CBC-Gewinn | N² = 289× |
| Warum 5+12 besser als 6+11 | 12-fach Eigenpackung limitiert (r₂=19,3cm), kein Interring-Leerraum |
| Gehäuse-Ersparnis vs. 6+11 | −2,4 cm ∅ (Kleinsystem), −4 cm ∅ (Großsystem) |

### 3.2  Kleinsystem (∅8 cm Aperaturen)

| Parameter | Wert |
|-----------|------|
| Aperatur ∅ | 8 cm |
| Innenring r₁ | 8,5 cm |
| Außenring r₂ | 19,3 cm |
| Gehäuse ∅ | **∅ 48,6 cm** |
| Effektive Apertur D_eff | 46,6 cm |
| Mindestspalt A1↔B1 | 2,8 cm ✓ |
| Reichweite bei ∅3mm | **535 m** |
| Reichweite bei ∅2mm | 357 m |
| Reichweite bei ∅5mm | 893 m |
| Intensität bei ∅3mm | **2,40 MW/cm²** |
| Intensität bei ∅2mm | 5,41 MW/cm² |
| Thermische Abwärme/Kanal | ~28 kW |
| Plattform | Fahrzeug / Schiff |

### 3.3  Großsystem (∅20 cm Aperaturen)

| Parameter | Wert |
|-----------|------|
| Aperatur ∅ | 20 cm |
| Innenring r₁ | 18,7 cm |
| Außenring r₂ | 42,5 cm |
| Gehäuse ∅ | **∅ 107 cm** |
| Effektive Apertur D_eff | 105 cm |
| Reichweite bei ∅3mm | **1 207 m** |
| Reichweite bei ∅2mm | 805 m |
| Reichweite bei ∅5mm | 2 011 m |
| Intensität bei ∅3mm | **2,40 MW/cm²** (identisch) |
| Plattform | Stationär / Schiff groß |

### 3.4  Formeln

```
Reichweite:     R = ∅_fokus × D_eff / (2,44 × λ)       [m]
Intensität:     I = P / (π × (∅_fokus/2)²)              [W/m² → MW/cm²]
Eigenpackung:   r_min = d_min / (2 × sin(π/n))
d_min:          2 × r_ap + Mindestspalt = 2×4+2 = 10 cm (Klein)
                2 × r_ap + Mindestspalt = 2×10+2 = 22 cm (Groß)
λ = 1070 nm,   P = 170 kW,   N = 17
```

---

## 4  Laserquelle – Produktübersicht

| Hersteller | Modell | P (kW) | λ (nm) | BPP | Eignung CBC |
|------------|--------|--------|--------|-----|------------|
| **IPG Photonics** | YLS-10000-SM | 10 CW | 1070–1080 | ≤2 mm·mrad | ★★★ Marktführer |
| **IPG Photonics** | YLS-10000-NL | 10 CW | 1070 | ≤2 | ★★★ Narrow Linewidth |
| **Coherent (II-VI)** | HighLight FL-10000 | 10 CW | 1070–1080 | 2–3 | ★★ |
| **nLIGHT** | alta 10000 | 10 CW | 1065–1085 | ≤3 | ★★ |
| **Trumpf** | TruFiber 10000 | 10 CW | 1070 | ≤4 | ★ Industrierobust |
| **Lumentum / II-VI** | SM Fiber 10k | 10 CW | 1064–1080 | ≤2 | ★★ Defense |

> **Anforderungen CBC:** BPP ≤ 2 mm·mrad, Linienbreite < 0,1 nm, SM-Betrieb

---

## 5  Komponenten (BOM-Kurzliste)

| Pos. | Komponente | Stk. | Produkt / Hersteller |
|------|-----------|------|---------------------|
| 1 | Yb-Faserlaser 10kW (SM, CBC) | 17 | IPG YLS-10000-SM / -NL |
| 2 | Faserkollimator | 17 | Thorlabs F810APC-1064 |
| 3 | PZT-Phasenspiegel | 16 | Physik Instrumente S-325 |
| 4 | Referenzhalter A1 (kein PZT) | 1 | Feste Optomechanik |
| 5 | BBO-Kristall SHG-Sensor | 1 | Eksma 5-9BB-2286 |
| 6 | SHG-Fotodetektor 535nm | 1 | Thorlabs APD430A/M |
| 7 | Lock-in Verstärker | 1 | Zurich Instruments HF2LI |
| 8 | DSP/FPGA-Controller | 1 | NI cRIO-9049 + FPGA |
| 9 | Strahlteiler-Array 1070nm | 1 | Layertec kundenspezifisch |
| 10 | Pentagon-Montageplatte A | 1 | Al-Optomechanik r=8,5cm |
| 11 | 12-fach-Montagering B | 1 | Al-Optomechanik r=19,3cm |
| 12 | Fokussier-Parabolspiegel | 1 | Jenoptik / Coherent |
| 13 | Tracking/Pointing | 1 | Elbit MUSIC / DIRCM |
| 14 | Wasserkühlung (Chiller) | 1 | Laird / Parker 500kW |
| 15 | Optomechan. Gehäuse | 1 | Kundenspezifisch ∅49cm IP67 |
| 16 | Bordstromversorgung | 1 | Military DC/AC 500kW |

---

## 6  Erstellte Artefakte / Dateien

### 6.1  PDF-Dokumente

| Datei | Inhalt | Seiten | Besonderheit |
|-------|--------|--------|-------------|
| `CBC_Dossier_Vorlage.pdf` | Systemdossier (finale Version) | ~8 | **Formatvorlage** (DejaVu, InfoBoxen, chapter()) |
| `CBC_Drohnenabwehr_Dossier.pdf` | Systemdossier (erste Version) | 5 | ReportLab, eigenes Design |
| `Laserphysik_Tutorial.pdf` | Laserphysik-Tutorial aus Phase 1 | ~10 | 8 Matplotlib-Grafiken, 25 Glossareinträge |

### 6.2  Python-Skripte

| Datei | Beschreibung |
|-------|-------------|
| `cbc_dossier_vorlage.py` | Dossier mit Formatvorlage (finale Version) |
| `cbc_dossier.py` | Dossier erste Version (eigenes ReportLab-Layout) |
| `laserphysik_tutorial.py` | Laserphysik-Tutorial-Generator |
| `38139342-Tutorial_Vorlage.py` | **Originalvorlage** (DejaVu, InfoBox, CompareBox, make_image) |

### 6.3  SVG-Visualisierungen (inline im Chat)

| Titel | Inhalt |
|-------|--------|
| `array_6plus11_skizze` | 6+11 Array-Skizze (Hexagon innen + 11-fach außen), Vergleichstabelle |
| `array_5plus12_optimal` | **5+12 Pentagon-Array** (optimale Konfiguration), Vergleich 6+11 vs 5+12 |

---

## 7  Abkürzungsverzeichnis

| Kürzel | Bedeutung |
|--------|-----------|
| CBC | Coherent Beam Combining – Kohärente Strahlkombination |
| BBO | β-BaB₂O₄ – Beta-Bariumborat (nichtlinearer SHG-Kristall) |
| SHG | Second Harmonic Generation – Frequenzverdopplung (ω→2ω) |
| OPA | Optical Parametric Amplification |
| SPM | Self-Phase Modulation – Selbst-Phasen-Modulation |
| GVD | Group Velocity Dispersion – Gruppengeschwindigkeitsdispersion |
| PZT | Piezoelement-Spiegel (Phasenaktuator) |
| BPP | Beam Parameter Product [mm·mrad] |
| SM | Single-Mode (einmodiger Laser/Faser) |
| CW | Continuous Wave (Dauerstrich) |
| η_WP | Wandstromwirkungsgrad (wall-plug efficiency) |
| D_eff | Effektiver Aperturdurchmesser des Arrays |
| χ⁽²⁾ | Nichtlineare Suszeptibilität 2. Ordnung |
| N² | CBC-Intensitätsgewinn (N = Kanalanzahl) |
| N⁴ | SHG-Signalverstärkung bei N kohärenten Kanälen |
| r₁, r₂ | Innen-/Außenring-Radius des Apertur-Arrays |
| θ_PM | Phasenanpassungswinkel im BBO-Kristall (≈22°) |

---

## 8  Schlüsselerkenntnisse

1. **Optimale Apertur-Aufteilung N=17:** Pentagon innen (5×, 72°) + 12-fach außen (12×, 30°) ist dichter als Hexagon+11-fach, weil beim 5+12-Array die Außenring-Eigenpackungsbedingung (r₂=19,32cm) bindend ist – nicht der Interring-Zwang (r₁+10=18,5cm).

2. **CBC-Schlüsselvorteil:** N²-Intensitätsgewinn (nicht N-fach). Bei N=17: 289× Intensität im Fokus gegenüber einem Einzellaser – entscheidend für Drohnenabwehr.

3. **Reichweite ≠ Intensität:** Klein- und Großsystem erreichen *identische Intensität* im Fokus – das Großsystem erzielt diese auf 2,3× größerer Reichweite.

4. **Kühlung ist der Engpass:** 10 kW/Kanal bei η_WP=35% → ~28 kW Wärme/Kanal → Wasserkühlung zwingend. Ungekühlt max. 100–300 W (passiv).

5. **SHG-Sensor ist ideal für CBC:** Der Kreuzterm 2·E_ref·Eᵢ liefert ein eindeutiges Phasen-Fehlersignal mit N⁴-Signalverstärkung bei vollem Lock.

---

*Erstellt mit Claude Sonnet 4.6 · Dezember 2026*
