# Clapp-Oszillator Entwicklung — Chat-Zusammenfassung
**Datum:** 14.–16. Dezember 2026  
**Thema:** HF-Schaltungsentwicklung, PCB-Design, Gerber-Generierung

---

## 1. Übersicht / Workflow

```
Oszillator-Auswahl → Schaltungsentwurf → BOM + PCB v1
       → Komplementärstufe + Treiber (v2)
       → Bögen + kurze Leiterbahnen + DIN-Symbole (v3)
       → Schaltplan-Korrektur
```

---

## 2. Prompts und Ergebnisse

### 2.1 Dialog-Prompt Demo

**Prompt:** „Zeig mir einen Dialog-Prompt"  
**Ergebnis:** Demonstration des interaktiven AskUserQuestion-Widgets mit Mehrfachauswahl und Freitext-Eingabe. Vorstellung aller gängigen Dialog-Typen (Entscheidung, Eingabe, Bestätigung, Formular).

---

### 2.2 Oszillator-Auswahl

**Prompt:** „Welcher Art Oszillator ist geeignet für 1–300 MHz? Zeige mir 3 qualitativ hochwertige Typen"

**Ergebnis:** Vergleich von drei HF-Oszillator-Topologien:

| Typ | Frequenzbereich | Besonderheit |
|-----|----------------|--------------|
| **OCXO** (Oven Controlled Crystal) | 1–200 MHz (Grundmode) | Höchste Stabilität < 1 ppb, bestes Phasenrauschen |
| **Clapp-Oszillator** (LC-Topologie) | 1–300 MHz+ | Breitbandig abstimmbar, niedriges Phasenrauschen |
| **SAW-Oszillator** | 50–300 MHz | Sehr niedriges Phasenrauschen, kompakt |

**Auswahlentscheidung:** Clapp-Oszillator für nachfolgendes Design.

---

### 2.3 Clapp-Grundschaltung mit ±VCC

**Prompt:** „Schaltung Clapp mit +- VCC"

**Ergebnis:** SVG-Schaltplan des einstufigen NPN-Clapp-Oszillators mit symmetrischer Versorgung.

**Schlüsselkomponenten:**
- **Q1:** NPN (z. B. BFR92A, f_T = 5 GHz)
- **RFC:** HF-Drossel +VCC → Kollektor
- **L1:** 100 nH Tankspule
- **C3 (Clapp-C):** 22 pF — bestimmt Resonanzfrequenz
- **C1, C2:** Rückkopplungsteiler (100 pF / 220 pF NP0)
- **R_E / R_B:** Arbeitspunkt-Einstellung
- **C_E:** Emitter-Bypass

**Resonanzfrequenz:**
```
f₀ = 1 / (2π √(L1 · C3))  ≈ 340 MHz  (100 nH / 22 pF)
```

**Vorteile ±VCC:**
- Basis direkt auf 0 V biasiert → kein R1/R2-Teiler
- Bessere Symmetrie / geringerer Klirrfaktor

---

### 2.4 BOM + PCB-Layout v1 + Gerber

**Prompt:** „Zeige BOM und PCB-Layout. Erzeuge Gerber-file"

**BOM (v1 — einstufig):**

| Ref | Wert | Package | Funktion |
|-----|------|---------|---------|
| Q1 | BFR92A | SOT-23 | NPN HF-Transistor |
| RFC | 100 nH Ferrit | 0402 | HF-Drossel |
| L1 | 100 nH | 0603 | Tank-Spule |
| C1 | 100 pF NP0 | 0402 | Rückkopplung |
| C2 | 220 pF NP0 | 0402 | Rückkopplung |
| C3 | 22 pF NP0 | 0402 | Clapp-Abstimm-C |
| C_E | 100 nF | 0402 | Emitter-Bypass |
| C_out | 10 pF NP0 | 0402 | Auskopplung |
| R_B | 22 kΩ | 0402 | Basis-Bias |
| R_E | 220 Ω | 0402 | Emitter-Widerstand |

**Gerber-Paket v1:**
- Board: **30 × 25 mm** (750 mm²)
- 2 Lagen, SMD
- 6 Dateien: GTL, GBL, GKO, GTS, GTO, DRL
- **Datei:** `clapp_oscillator_gerber.zip`

---

### 2.5 Komplementärstufe + Treiber (v2)

**Prompt:** „Verwende Komplementärstufe für die ±VCC-Ausführung. Ergänze den Oszillatorausgang mit einer Treiberstufe. Verbessere Leitungsführung: Prämisse ist so wenig 90°-Knicke wie möglich. Ziel: HF-Eigenschaften verbessern. Minimiere Bauteileabstände. Ziel: Platzbedarf verbessern"

**Neu in v2:**

| Verbesserung | Beschreibung |
|-------------|-------------|
| **Komplementärstufe** | Q1 (NPN) + Q2 (PNP) Push-Pull; beide Kollektoren auf TANK_A |
| **Treiberstufe Q3** | NPN Common-Emitter, ~10 dBm @ 50 Ω Ausgang |
| **45°-Routing** | Statt 90°-Knicken — reduziert induktive Stubs |
| **Kompakteres Board** | 22 × 17 mm = 374 mm² (−50 % vs. v1) |

**Neue Bauteile:**

| Ref | Wert | Funktion |
|-----|------|---------|
| Q2 | BFR93A SOT-23 | PNP Komplementär |
| Q3 | BFR92A SOT-23 | NPN Treiber |
| CIN | 10 pF NP0 | Eingangs-Kopplung |
| RD1, RD2 | 10 kΩ | Treiber-Basis-Bias |
| RED | 1 kΩ | Treiber-Emitter |
| RFC3 | 100 nH | Treiber +VCC-Drossel |
| COUT | 10 pF NP0 | Ausgangs-Kopplung |

**Gerber-Paket v2:**
- Board: **22 × 17 mm** (374 mm²)
- **Datei:** `clapp_v2_gerber.zip`

---

### 2.6 Bögen + minimale Leiterbahnlängen + DIN-Symbole (v3)

**Prompt:** „Verwende keine Knicke sondern führe sie als Bögen aus. Minimiere die Leiterbahnlängen. Verwende normgerechte Schaltzeichen. Vermeide unnötiges Entfernen von Cu-Lagen"

**Verbesserungen v3:**

| Anforderung | Umsetzung |
|-------------|----------|
| **Bögen statt Knicke** | G02/G03 Kreisbögen (Gerber-Standard), Multi-Quadrant G75 aktiviert |
| **Korrektes Arc-Modell** | Tangentenpunkte mit `d = R · tan(α/2)` berechnet; R_pre = R_post = 0.400 mm verifiziert |
| **Kürzeste Leiterbahnen** | L1_L → C3_R nur **0.15 mm** Stub; Board 20 × 15 mm |
| **Vollflächige Massefläche** | GBL = G36/G37 Solid Fill, kein unnötiger Cu-Abtrag |
| **DIN EN 60617-Symbole** | Rechteck-Widerstände, Doppellinie-Kondensatoren, Bögen-Drossel, BJT mit Kreis |

**Gerber-Paket v3:**
- Board: **20 × 15 mm** = 300 mm² (**−60 % vs. v1**)
- G75 Multi-Quadrant-Bogenmodus
- Leiterbahnbreite Signal: 0.12 mm, Power: 0.20 mm
- **Datei:** `clapp_v3_gerber.zip`

---

### 2.7 Schaltplan-Korrektur

**Prompt:** „Prüfe Leitungen zu Kollektor Q1, Q2 RFC3 zu Q3, RB zu Q1 und Q2. Verbessere den Schaltplan"

**Identifizierte und korrigierte Fehler:**

| Fehler (Vorversion) | Korrektur |
|---------------------|----------|
| Q1-Kollektor: Zickzack-Leitung nach links und dann zurück | Direkte senkrechte Leitung auf x=243 zu TANK_A |
| RFC3→Q3.C: Falsche VCC-Farbe (rot) für Kollektor-Netz | Neutrale Leitungsfarbe, gleiche Achse x=503 |
| RB in der Haupt-Basisleitung (Konflikt mit Q1.B) | RB als **Abzweigung** vom Basisknoten nach links und unten |
| Q2.B und Q1.B über gemeinsame Leitung ohne Knotenpunkte | Getrennte waagerechte Leitungen mit Knotenpunkt-Markierungen |

---

## 3. Generierte Dateien

### 3.1 Gerber-Pakete

| Datei | Board | Inhalt | Verbesserungen |
|-------|-------|--------|---------------|
| `clapp_oscillator_gerber.zip` | 30×25 mm | 6 Dateien (GTL,GBL,GKO,GTS,GTO,DRL) | Basislayout v1 |
| `clapp_v2_gerber.zip` | 22×17 mm | 6 Dateien + BOM.txt | Komplementär + Treiber, 45° |
| `clapp_v3_gerber.zip` | 20×15 mm | 6 Dateien + BOM.txt | Bögen (G02/G03), min. Längen |

### 3.2 Gerber-Datei-Struktur (je Paket)

| Datei-Endung | Ebene | Inhalt |
|-------------|-------|--------|
| `.GTL` | Top Copper | Leiterbahnen, Pads (mit Bögen in v3) |
| `.GBL` | Bottom Copper | Vollflächige Massefläche (G36/G37) |
| `.GKO` | Board Outline | Platinenkontur |
| `.GTS` | Top Soldermask | Lötöffnungen (+100 µm Übermaß) |
| `.GTO` | Top Silkscreen | Bauteilumrisse, Trennlinie |
| `.DRL` | Bohrplan | Excellon-Format, 4× Ø2 mm Montagelöcher |

---

## 4. Schaltungsdaten (finale Version v3)

### 4.1 Schaltungsparameter

```
Topologie:      Komplementärer Clapp-Oszillator + CE-Treiber
Versorgung:     ±5 V (±UB)
Zielfrequenz:   f₀ = 1/(2π √(L1·C3)) ≈ 340 MHz  (100 nH / 22 pF)
Abstimmung:     C3 austauschen → f₀ skaliert mit 1/√C3
Ausgang:        ~10 dBm @ 50 Ω via COUT (10 pF)
Phasenrauschen: < −110 dBc/Hz @ 100 kHz (typisch BFR92A-Stufe)
```

### 4.2 Vollständige BOM v3

| Ref | Wert | Package | Funktion |
|-----|------|---------|---------|
| Q1 | BFR92A | SOT-23 | NPN Oszillator, Kollektor↑ → TANK_A |
| Q2 | BFR93A | SOT-23 | PNP Komplementär, Kollektor↓ → TANK_A |
| Q3 | BFR92A | SOT-23 | NPN Treiber Common-Emitter |
| L1 | 100 nH, Q>50 | 0402 | Tank-Induktivität |
| C3 | 22 pF NP0 | 0402 | Clapp-C (Abstimmelement) |
| C1 | 100 pF NP0 | 0402 | Tank → GND |
| C2 | 220 pF NP0 | 0402 | Rückkopplung Tank → Basis |
| RB | 22 kΩ, 1 % | 0402 | Basis-Bias → GND |
| RFC1 | 100 nH Ferrit | 0402 | HF-Drossel +UB → Q2.E |
| RFC2 | 100 nH Ferrit | 0402 | HF-Drossel −UB → Q1.E |
| CIN | 10 pF NP0 | 0402 | Eingangs-Kopplung Osc→Treiber |
| RD1 | 10 kΩ, 1 % | 0402 | Treiber-Bias → +UB |
| RD2 | 10 kΩ, 1 % | 0402 | Treiber-Bias → −UB |
| RED | 1 kΩ, 1 % | 0402 | Treiber-Emitterwiderstand |
| RFC3 | 100 nH Ferrit | 0402 | HF-Drossel +UB → Q3.C |
| COUT | 10 pF NP0 | 0402 | Ausgangs-Kopplung 50 Ω |

### 4.3 PCB-Spezifikation

```
Abmessung:          20 × 15 mm
Lagen:              2 (Top Signal + Bottom GND-Fläche)
Material:           FR4, 1.6 mm
Kupferdicke:        35 µm (1 oz)
Min. Leiterbahn:    0.12 mm (Signal), 0.20 mm (Power)
Min. Abstand:       0.12 mm
Lötmaske:           beidseitig, grün
Bestückungsseite:   Top (alle Bauteile)
Montagelöcher:      4× Ø 2.0 mm in den Ecken (1.5/13.5 mm)
Besonderheit:       G02/G03-Bogensegmente, kein unnötiger Cu-Abtrag GBL
```

---

## 5. Wichtige Algorithmen / Technische Details

### 5.1 Gerber Bogensegment-Formel (v3)

Für einen Knickwinkel α (Ablenkwinkel) am Wegpunkt mit Radius R:

```python
t = R * tan(alpha / 2)          # Tangentenlänge vom Knickpunkt
t = min(t, l1*0.42, l2*0.42)   # Begrenzt auf verfügbare Länge

# Eintrittspunkt:
pre_x = corner_x - t * n1x
pre_y = corner_y - t * n1y

# I,J (Offset Eintrittspunkt → Bogenmittelpunkt):
# CCW (Linkskurve, cross > 0):  I = -R*n1y,  J = +R*n1x
# CW  (Rechtskurve, cross < 0): I = +R*n1y,  J = -R*n1x

# Gerber-Befehl:
# G03X{post_x}Y{post_y}I{I}J{J}D01*   (CCW)
# G02X{post_x}Y{post_y}I{I}J{J}D01*   (CW)
```

**Verifikation:** R_pre = R_post = 0.4000 mm ✓

### 5.2 Resonanzfrequenz-Skalierung

```
f₀ [MHz] = 159.15 / √(L[nH] · C[pF])

Beispiele:
  100 nH / 10 pF → 503 MHz
  100 nH / 22 pF → 340 MHz  ← Auslegungspunkt
  100 nH / 47 pF → 232 MHz
  100 nH / 100 pF → 159 MHz
```

---

## 6. Fertigungshinweise

1. **Gerber-Viewer:** Vor Bestellung in KiCad GerbView oder JLCPCB-Viewer prüfen
2. **Mindestabstand:** 0.12 mm — Standard für JLCPCB / PCBWay erfüllt
3. **NP0/C0G-Kondensatoren** für C1, C2, C3, CIN, COUT zwingend (Temperaturkoeffizient < 30 ppm/K)
4. **Ferrit-Drossel** RFC1–RFC3: Gleichstrombelastung prüfen (> 50 mA zulässig)
5. **Massefläche GBL:** Vollflächig, darf nicht gefräst werden
6. **Bestückungsreihenfolge:** Zuerst Q1/Q2 (Schwingkreis), dann Q3 (Treiber), dann Passives
7. **Abstimmung:** C3 als Trimmer (3–50 pF) einsetzen für Frequenzeinstellung

---

## 7. Nächste Schritte (Vorschläge)

- [ ] Impedanzanpassung Ausgang: π-Netzwerk für genau 50 Ω
- [ ] LTspice-Simulationsmodell für Phasenrauschen
- [ ] Temperaturkompensation: NTC parallel zu C3
- [ ] Gehäuse / Schirmung: metallisches Gehäuse für HF-Abschirmung
- [ ] Messungen: Spektrumanalysator für f₀, Phasenrauschen, Oberwellen
- [ ] KiCad-Import der Gerber-Dateien für DRC und Routing-Verifikation

---

*Generiert mit Claude (Anthropic) · claude.ai · Dezember 2026*
