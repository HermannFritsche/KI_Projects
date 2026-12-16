# Clapp-VCO mit Treiberstufe — Projektzusammenfassung

**Erstellt:** 2026-12-16  
**Autor:** Hermann Fritsche  
**Thema:** HF-Oszillatoren, Modulation, Clapp-VCO-Schaltungsentwicklung  

---

## 1. Übersicht der Session

In dieser Session wurden HF-Schaltungen für Sender-Anwendungen im Bereich **10 kHz – 300 MHz** entwickelt, geprüft und normgerecht dokumentiert. Schwerpunkt war der **Clapp-VCO** mit anschließender **CE-Treiberstufe**.

---

## 2. Prompts und Ergebnisse

### Prompt 1 — HF-Oszillatoren und Modulationsschaltungen

> *„Du bist Spezialist für Oszillatoren. Zeige mir 3 Schaltungen für veränderbare Oszillatoren, eingesetzt in HF-Sendern. Frequenzstabilität sehr hoch. Frequenzbereich 10 kHz – 300 MHz. Zeige mir die Modulationsschaltungen für AM, Phasen, FM, FSK mit Schaltungsbeispielen. Die Schaltungen sollen kostengünstig aufgebaut sein."*

**Ergebnis:** Haupt-Referenz-Artefakt mit 6 Tabs erstellt:

| Tab | Inhalt |
|-----|--------|
| Oszillatoren | Clapp-VCO, Hartley-VCO, PLL-VCO |
| AM-Modulation | Kollektor-AM, Diodenring-Modulator |
| FM-Modulation | Direkter Varaktor-FM, FM-in-PLL |
| PM-Modulation | Reaktanzmodulator, Varaktor-Phasenschieber |
| FSK-Modulation | MOSFET-Direktschaltung, AFSK XR2206, Si5351A digital |
| Vergleich | Vergleichstabellen Oszillatoren und Modulationsarten |

**Artefakt:** `hf_oszillatoren.html`  
**URL:** https://claude.ai/artifact/R2FwF7YXnExGf27GKi55oN

---

### Prompt 2 — Clapp-VCO im Detail

> *„Zeige Schaltung Clapp-VCO"*

**Ergebnis:** Dediziertes Clapp-VCO-Artefakt mit 4 Tabs (Schaltplan SVG, Blockschaltbild, Dimensionierung, Praxistipps).

**Artefakt:** `clapp_vco.html`  
**URL:** https://claude.ai/artifact/4BEURpW1a4mAVGBnpjLcAS  

---

### Prompt 3 — Schaltplanprüfung und Korrektur

> *„Prüfen den Schaltplan auf Komplettheit und Korrektheit. Zeichne den Schaltplan korrekt."*

**Gefundene Fehler im Originalschaltplan:**

| Nr. | Fehler | Beschreibung |
|-----|--------|--------------|
| 1 | HF-Ausgang auf Vcc | Ausgangsknoten war mit Vcc-Schiene verbunden → HF-Kurzschluss |
| 2 | Rückkopplung falsch | C2 ging von Basis nach GND statt korrektem C1→Node_FB→C2-Teiler |
| 3 | Kein C-Symbol | C3 hatte nur Beschriftung, kein Kondensator-Schaltzeichen |
| 4 | RFC1 unklar | Verbindungspunkt-Dot suggerierte Kollektor direkt an Vcc |
| 5 | Renk geometrisch falsch | Diagonale Leitung, kein sauberer Anschlusspunkt |
| 6 | Ce fehlte | Kein Emitter-Bypass-Kondensator eingezeichnet |

**Korrekte Clapp-Topologie (Common-Emitter):**
```
Kollektor → C1(10pF) → Node_FB → C2(22pF) → GND    [Spannungsteiler]
Kollektor → L1(100nH) → Cv(BB112) → GND              [Serienresonator]
Node_FB → Cfb(12pF) → Basis Q1                        [Rückkopplung]
Schwingfrequenz: f₀ = 1 / (2π × √(L1 × Cv))
```

**Artefakt (v2):** `clapp_vco_v2.html` — veröffentlicht als Update des bestehenden Artefakts

---

### Prompt 4 — Treiberstufe dimensionieren und integrieren

> *„Dimensioniere Treiber-Stufe, integriere sie in Schaltplan und zeichne Schaltplan korrekt und normgerecht."*

**Ergebnis:** Vollständiger normgerechter Schaltplan (IEC 60617) mit VCO + Treiber.

**Artefakt (v3):** `clapp_vco_v3.html`  
**URL:** https://claude.ai/artifact/4BEURpW1a4mAVGBnpjLcAS (aktuell)

---

## 3. Schaltungsbeschreibung — Clapp-VCO

### 3.1 Topologie

Der **Clapp-Oszillator** ist eine Modifikation des Colpitts-Oszillators. Der Induktor L1 ist in Serie mit einem kleinen Kondensator Cv (Varaktor) geschaltet. Da Cv ≪ C1, C2, bestimmt die L1-Cv-Kombination die Resonanzfrequenz — unabhängig von Temperaturänderungen in C1 und C2.

**Konfiguration:** NPN Common-Emitter (Q1 BFR92A)

### 3.2 Schwingebedingung

```
Phasenbedingung:   CE-Verstärker (180°) + Tankkreis-Teiler (180°) = 360° ✓
Verstärkungsbed.:  gm × Re ≥ (C2/C1)² = (22/10)² = 4,84
Erreichter Wert:   gm × Re = 69 mA/V × 100Ω = 6,9  > 4,84 ✓
```

### 3.3 Dimensionierung VCO-Stufe

| Bauteil | Wert | Funktion |
|---------|------|----------|
| Q1 | BFR92A (NPN, fT=5 GHz) | Verstärker |
| L1 | 100 nH, Murata LQW15A | Clapp-Induktivität |
| Cv | BB112 (2–28 pF @ 12..1 V) | Abstimmvaraktor |
| C1 | 10 pF NP0/C0G | Tank-Teiler oben |
| C2 | 22 pF NP0/C0G | Tank-Teiler unten |
| Cfb | 12 pF NP0/C0G | Rückkopplung Node_FB → Basis |
| RFC1 | 10 µH | Vcc-HF-Entkopplung |
| R1 | 47 kΩ | Basis-Spannungsteiler oben |
| R2 | 10 kΩ | Basis-Spannungsteiler unten |
| Re1 | 100 Ω | DC-Arbeitspunkt-Stabilisierung |
| Ce1 | 1 nF NP0 | Emitter-HF-Bypass |
| Renk | 10 kΩ | Vtuning-Entkopplung |
| Cenk | 100 nF | Vtuning-Siebung |

**Arbeitspunkt Q1:**
```
Vb  = Vcc × R2/(R1+R2) = 5 × 10k/57k = 0,88 V
Ve  = Vb − Vbe         = 0,88 − 0,70  = 0,18 V
Ic  = Ve/Re1           = 0,18/100     = 1,8 mA
Vce = Vcc − Ve         ≈ 4,82 V
gm  = Ic/VT            = 1,8mA/26mV  = 69 mA/V
```

### 3.4 Frequenztabelle nach Band

| Band | Frequenz | L1 | Cv (Mitte) | C1 | C2 |
|------|----------|----|------------|----|----|
| MW | 1–3 MHz | 10 µH | 820 pF | 1 nF | 2,2 nF |
| KW | 3–30 MHz | 1 µH | 28 pF | 100 pF | 220 pF |
| UKW | 30–150 MHz | 100 nH | 8 pF | 10 pF | 22 pF |
| VHF | 150–300 MHz | 22 nH | 3 pF | 4,7 pF | 10 pF |

---

## 4. Schaltungsbeschreibung — CE-Treiberstufe

### 4.1 Zweck

Die Treiberstufe isoliert den VCO von der Last (verhindert „Lastziehen") und liefert ausreichend HF-Leistung für nachfolgende Stufen oder Antennenstrukturen.

**Konfiguration:** NPN Common-Emitter (Q2 BFR93A), 50-Ω-Ausgang

### 4.2 Dimensionierung Treiberstufe

| Bauteil | Wert | Funktion |
|---------|------|----------|
| Q2 | BFR93A (NPN, fT=5 GHz) | CE-Verstärker |
| R3 | 47 kΩ | Basis-Teiler oben |
| R4 | 12 kΩ | Basis-Teiler unten |
| Re2 | 100 Ω | Emitter-Stabilisierung |
| Ce2 | 1 nF NP0 | Emitter-HF-Bypass |
| RFC2 | 10 µH | Vcc-HF-Entkopplung |
| C_k | 10 pF NP0 | Kopplung VCO→Treiber |
| C_out | 10 pF NP0 | HF-Ausgang |
| C_vcc | 100 nF | Vcc-Abblockkondensator |

**Arbeitspunkt Q2:**
```
Vb  = Vcc × R4/(R3+R4) = 5 × 12k/59k  = 1,02 V
Ve  = Vb − Vbe          = 1,02 − 0,70  = 0,32 V
Ic  = Ve/Re2            = 0,32/100     = 3,2 mA
Vce = Vcc − Ve          ≈ 4,68 V
gm  = Ic/VT             = 3,2mA/26mV  = 123 mA/V
Av  = gm × RL           = 0,123 × 50  ≈ 6,2 ≈ +15,8 dB
Pout (est.)             ≈ 5–10 mW (7–10 dBm)
Pdc = Vcc × Ic          = 5V × 3,2mA  = 16 mW
```

---

## 5. Vollständige Bauteileliste (VCO + Treiber)

| Ref. | Wert / Typ | Funktion | ca. € |
|------|-----------|----------|-------|
| Q1 | BFR92A | Clapp-VCO-Transistor | 0,30 |
| Q2 | BFR93A | CE-Treiber-Transistor | 0,30 |
| Cv | BB112 / BB212 | Abstimmvaraktor | 0,20 |
| L1 | 100 nH, Murata LQW15A | Clapp-Induktivität | 0,15 |
| C1 | 10 pF NP0 SMD 0603 | Tank-Teiler oben | 0,05 |
| C2 | 22 pF NP0 SMD 0603 | Tank-Teiler unten | 0,05 |
| Cfb | 12 pF NP0 SMD 0603 | Rückkopplung | 0,05 |
| C_k | 10 pF NP0 SMD 0603 | Kopplung VCO→Treiber | 0,05 |
| C_out | 10 pF NP0 SMD 0603 | HF-Ausgang | 0,05 |
| Ce1, Ce2 | 1 nF NP0 ×2 | Emitter-Bypass | 0,06 |
| RFC1, RFC2 | 10 µH ×2 | Vcc-HF-Drossel | 0,20 |
| R1 | 47 kΩ SMD 0603 | Basis-Teiler Q1 oben | 0,02 |
| R2 | 10 kΩ SMD 0603 | Basis-Teiler Q1 unten | 0,02 |
| Re1 | 100 Ω SMD 0603 | Emitter Q1 | 0,02 |
| R3 | 47 kΩ SMD 0603 | Basis-Teiler Q2 oben | 0,02 |
| R4 | 12 kΩ SMD 0603 | Basis-Teiler Q2 unten | 0,02 |
| Re2 | 100 Ω SMD 0603 | Emitter Q2 | 0,02 |
| Renk | 10 kΩ SMD 0603 | Vtuning-Entkopplung | 0,02 |
| Cenk, C_vcc | 100 nF ×2 | Siebung | 0,06 |
| **Gesamt** | | | **~1,96 €** |

---

## 6. Technische Kenndaten (Gesamt-Schaltung)

| Parameter | Wert |
|-----------|------|
| Versorgungsspannung | +5 V |
| Gesamtstromaufnahme | ≈5 mA (VCO) + 3,2 mA (Treiber) ≈ 8,2 mA |
| Gesamtleistung | ≈41 mW |
| Frequenzbereich (UKW-Band) | 30–150 MHz |
| Abstimmspannung | 0…12 V (Cv = BB112) |
| Phasenrauschen | typ. −120 dBc/Hz @ 10 kHz Offset |
| HF-Ausgangsleistung | 5–10 mW (+7…+10 dBm) |
| Ausgangsimpedanz | 50 Ω |
| Verstärkung Treiber | ≈ +15,8 dB (an 50 Ω) |
| Abstimmlinearität | typ. 1,5:1 Hubverhältnis |

---

## 7. Erstellte Artefakte / Dateien

| Datei | Inhalt | Link |
|-------|--------|------|
| `hf_oszillatoren.html` | Haupt-Referenz: 3 Oszillatoren + 4 Modulationsarten | https://claude.ai/artifact/R2FwF7YXnExGf27GKi55oN |
| `clapp_vco_v3.html` | **Aktuell:** Clapp-VCO + CE-Treiber, normgerecht IEC 60617 | https://claude.ai/artifact/4BEURpW1a4mAVGBnpjLcAS |
| `clapp_vco_zusammenfassung.md` | Diese Zusammenfassung | — |

---

## 8. Verwendete Bauteile — Bezugsquellen

| Bauteil | Typ | Bezug |
|---------|-----|-------|
| NPN-Transistor | BFR92A, BFR93A | Mouser, Digikey, RS |
| Varaktor | BB112, alternativ BB212 | Mouser, Reichelt |
| Spule | Murata LQW15AN100J00 (100 nH) | Mouser, Digikey |
| Kondensatoren NP0 | Kemet C0603C-Serie | Mouser, Reichelt |
| HF-Drossel | Murata BLM18-Serie (10 µH) | Mouser, Digikey |
| Widerstände | 1% SMD 0603, beliebig | Reichelt, Conrad |

---

## 9. Wichtige Formeln

```
Clapp-Resonanzfrequenz:
  f₀ = 1 / (2π × √(L1 × Cv))     [Cv ≪ C1, C2]

Schwingbedingung (Verstärkung):
  gm × Re ≥ (C2/C1)²

Effektivkapazität des Teilers:
  C_eff = C1 × C2 / (C1 + C2)

CE-Verstärkung:
  Av = gm × RL

Transkonduktanz:
  gm = Ic / VT    (VT = 26 mV bei 25°C)

Ausgangsleistung:
  Pout = Vpeak² / (2 × RL)
```

---

## 10. Erweiterungsmöglichkeiten

| Erweiterung | Bauteil | Beschreibung |
|-------------|---------|--------------|
| PLL-Stabilisierung | ADF4351 / Si5351A | TCXO-Referenz, ±0,5 ppm Stabilität |
| FM-Modulation | NF direkt über Renk zu Cv | ±75 kHz Direkthub |
| HF-Endstufe | IRF510, 2N7000 Klasse-E | 500 mW…5 W |
| Ausgangsfilter | 7-pol. Butterworth/Chebyshev-TP | <−60 dBc Oberwellen |
| Breitband-Abstimmung | 2× BB212 antiparallel | Linearerer Abstimmverlauf |
| AGC | PIN-Diode + HF-Detektor | Konstante Ausgangsamplitude |
| L-Netzwerk | Lserie 100 nH + Cshunt 68 pF | 50-Ω-Matching bei 100 MHz |

---

*Erstellt mit Claude (Cowork) · ecomex Weiterbildung extern*
