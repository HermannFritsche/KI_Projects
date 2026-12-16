# PCB-Design HF-Oszillator 300/500 MHz
**Erstellt:** 2026-12-14 bis 2026-12-16  
**Autor:** Konversationsprotokoll Claude · Sonnet 4.6  
**Thema:** Leiterplattenentwicklung, HF-taugliches Substrat, Bauteileplatzierung, Miniaturisierung

---

## 1. Anforderungsprofil

| Parameter | Wert |
|---|---|
| Anwendung | Oszillator-Schaltung |
| Ausgangsfrequenz f_out | 300 MHz (Basis) → 500 MHz (Ziel) |
| Lagenanzahl | max. 4-lagig |
| Substrat | HF-tauglich |
| Features | Bohrungen, Vias, Durchkontaktierungen, Bauteiledruck |
| Ausgangsgröße | max. 60 × 60 mm |

---

## 2. PCB-Hersteller Deutschland (günstig, HF-tauglich)

### Empfehlungen nach Priorität

| # | Hersteller | Stärke | HF-Material | Bemerkung |
|---|---|---|---|---|
| 1 | **Leiton** (Berlin) | HF-Spezialist | Rogers 4000-Serie, PTFE | Rogers/FR4-Hybrid-Multilayer; beste Wahl für 500 MHz |
| 2 | **AISLER** (Venlo/NL) | Günstigster Pool | FR4 Standard | 4-lagig 60×50mm: ~10–11 € / 9 Platinen; bis ~1–2 GHz ausreichend |
| 3 | **Würth Elektronik – WEdirekt** (Künzelsau) | Made in Germany | Standard + Sondermaterialien | Teurer, sehr schnelle Lieferzeit |
| 4 | **Eurocircuits** (BE) | RF-Pool | Rogers-Hybrid 2- und 4-lagig | Transparente Online-Kalkulation |
| 5 | **Multi-CB** (Wuppertal) | Günstig DE | FR4 Standard | Pool-Fertigung, kompetitive Preise |

### Substrat-Entscheidungsmatrix

| Frequenzbereich | Empfehlung | Bemerkung |
|---|---|---|
| < 500 MHz | FR4 | Günstig, überall verfügbar |
| 500 MHz – 6 GHz | Rogers 4350B / 4003C | Leiton, Eurocircuits RF-Pool |
| > 6 GHz | Rogers / PTFE | Einzelfertigung erforderlich |

---

## 3. Substrat-Vergleich FR4 vs. Rogers 4003C (500 MHz)

| Parameter | FR4 | Rogers 4003C |
|---|---|---|
| Dk (Dielektrizitätszahl) | 4,3–4,8 (variiert!) | **3,55 (± 0,05, stabil)** |
| Verlustfaktor tan δ | 0,020 | **0,0027** |
| Vorteil | günstig | niedrige Verluste, reproduzierbar |
| Risiko bei 500 MHz | Dk-Schwankung → Impedanzabweichung ±5–10 % | keines |

---

## 4. Modifikationen 300 MHz → 500 MHz

### 4.1 Leiterbahngeometrie (50-Ω-Mikrostreifen)

| Substrat | Dicke h | Breite W (50 Ω) |
|---|---|---|
| FR4 | 1,6 mm | ≈ 2,8 mm |
| Rogers 4003C | 0,508 mm | ≈ **1,0–1,1 mm** |
| Rogers 4003C | 0,813 mm | ≈ 1,8 mm |

**Impedanzformel (Mikrostreifen, vereinfacht):**
```
Z0 = (87 / √(Dk + 1,41)) × ln(5,98·h / (0,8·W + t))
Ergebnis: W ≈ 1,0 mm bei h=0,508 mm, Dk=3,55, t=35 µm
```

### 4.2 Via-Design

| Parameter | 300 MHz | 500 MHz |
|---|---|---|
| GND-Stitching-Abstand | ≤ 50 mm (λ/20) | **≤ 30 mm** |
| Via-Induktivität | unkritisch | Via-Länge < 1,6 mm anstreben |
| Entkopplungs-Via | 1× GND-Via | **2× GND-Via symmetrisch** |

### 4.3 Entkopplungsnetzwerk (3-stufig)

| Stufe | 300 MHz | 500 MHz |
|---|---|---|
| Stufe 1 | 100 nF | 100 nF |
| Stufe 2 | 10 nF | **1 nF** |
| Stufe 3 | — | **100 pF** |
| Abstand zum IC | < 3 mm | **< 1,5 mm** |
| Bauform | 0402 | **0402 / 0201** |

### 4.4 Hersteller-Empfehlung nach Frequenz

| | 300 MHz | 500 MHz |
|---|---|---|
| FR4-Pool | ✅ AISLER, Multi-CB | ⚠️ möglich, Impedanztoleranz prüfen |
| Rogers-Hybrid | — | ✅ **Leiton** |
| Eurocircuits RF-Pool | — | ✅ 4-lagig HF |

---

## 5. Lagenstapel (Stackup) 4-lagig Rogers/FR4-Hybrid · 500 MHz

### 5.1 Schichtaufbau

```
┌─────────────────────────────────────────────────────────┐
│  L1  Signal / HF (RF)      Cu 35 µm (1 oz)              │  ← 50-Ω-Mikrostreifen, W = 1,0 mm
├─────────────────────────────────────────────────────────┤
│        Rogers 4003C         Dk = 3,55 ± 0,05            │
│        0,508 mm             tan δ = 0,0027               │  ← HF-kritische Lage ✓
├─────────────────────────────────────────────────────────┤
│  L2  GND (Masse)           Cu 35 µm · durchgehend        │  ← Referenzebene für L1
├─────────────────────────────────────────────────────────┤
│        FR4 Prepreg 7628     Dk ≈ 4,4                     │
│        2× 7628 ≈ 0,40 mm                                 │  ← HF-unkritisch (Bonding)
├─────────────────────────────────────────────────────────┤
│  L3  PWR (Versorgung)      Cu 35 µm · durchgehend        │  ← DC-Ebene, kein HF
├─────────────────────────────────────────────────────────┤
│        Rogers 4003C         Dk = 3,55 ± 0,05            │
│        0,508 mm             tan δ = 0,0027               │  ← HF-kritische Lage ✓
├─────────────────────────────────────────────────────────┤
│  L4  Signal / DC (Bottom)  Cu 35 µm (1 oz)              │  ← 50-Ω-Mikrostreifen falls RF
└─────────────────────────────────────────────────────────┘
  Gesamtdicke: ≈ 1,56 mm  (Standard-1,6-mm-Slot bei Leiton)
```

### 5.2 Via-Spezifikation

| Via-Typ | Bohrung Ø | Annular Ring | Raster | Induktivität |
|---|---|---|---|---|
| PTH Durchkontaktierung | 0,2 mm | 0,15 mm | bedarfsweise | ~ — |
| GND-Stitching | 0,2 mm | 0,15 mm | **≤ 30 mm** | ~ — |
| Entkopplung (L1→L2) | 0,2 mm | 0,15 mm | < 0,5 mm zum C | **~0,8 nH** |
| Thermisch (unter IC) | 0,2 mm | 0,15 mm | 3×3 Cluster | — |

### 5.3 Wellenlänge bei 500 MHz (Rogers 4003C)

```
λ = c / (f × √Dk) = 3×10⁸ / (500×10⁶ × √3,55)
λ = 318 mm
λ/4 = 79,5 mm  → Board 60 mm < λ/4  ✓
λ/20 = 15,9 mm → Maximale unkritische Trace-Länge
```

### 5.4 Fertigungshinweis (Leiton)

> Im Bestellformular explizit angeben:  
> **„Rogers/FR4-Hybrid, L1+L4 auf Rogers 4003C 0,508 mm, Bonding FR4 7628"**  
> → Ohne diesen Hinweis wird automatisch reines FR4 verwendet.

---

## 6. Bauteileplatzierung (Original 60 × 60 mm)

### 6.1 Stückliste (BOM)

| Ref. | Bauteil | Wert | Bauform | Funktion |
|---|---|---|---|---|
| U1 | Oszillator IC | — | QFN-8 (2,5×2,0 mm) | HF-Signalerzeugung |
| L1 | Ferrite Bead | 600 Ω @ 500 MHz | 0402 | Versorgungsentkopplung |
| C1 | Kerko | 100 nF | 0402 | Entkopplung Stufe 1 |
| C2 | Kerko | 1 nF | 0402 | Entkopplung Stufe 2 |
| C3 | Kerko | 100 pF | 0201 | Entkopplung Stufe 3 |
| R1 | Widerstand | 33 Ω | 0402 | Serienterminierung RF-Ausgang |
| J1 | SMA-Connector | — | Edge-Mount | RF-Ausgang |
| J2 | PWR-Connector | — | 2-Pin SMD | Versorgung 3,3 V |

### 6.2 Platzierungsregeln (Reihenfolge)

1. **U1** zuerst setzen (Ausgangspunkt)
2. **C1–C3** direkt an VCC-Pin, max. 1,5 mm Abstand, in Frequenz-Reihenfolge (100 nF → 1 nF → 100 pF) vom IC weg
3. **R1** unmittelbar am Ausgangspin von U1 (dämpft Reflexionen)
4. **L1** auf Versorgungsleitung vor IC
5. **J1** SMA zuletzt; RF-Trace dann in einem Zug ohne Knicke oder Vias

### 6.3 HF-Sperrzone

- **Keine** Cu-Fläche, kein Via, kein Trace auf L1 innerhalb der Zone
- Ausnahme: 50-Ω-Trace (L1) + GND-Referenzplane (L2)
- Clearance: 3 × Trace-Breite = **3 mm** seitlich von RF-Trace-Mitte

### 6.4 R1-Dimensionierung

```
Z_IC_out ≈ 17 Ω (typisch)
R1 = 33 Ω  →  Z_gesamt ≈ 50 Ω
Verifikation: Netzwerkanalysator nach Bestückung → ggf. auf 22 Ω oder 47 Ω anpassen
```

---

## 7. Miniaturisierung – Optimiertes Design 18 × 14 mm

### 7.1 Flächenreduktion

| | Original | Optimiert |
|---|---|---|
| Abmessungen | 60 × 60 mm | **18 × 14 mm** |
| Fläche | 3.600 mm² | **252 mm²** |
| Reduktion | — | **− 93 %** |
| RF-Trace-Länge | ~30 mm | **~4 mm** |
| λ/20-Grenze | 15,9 mm | 4 mm << 15,9 mm ✓ |

### 7.2 Optimierungsschritte

| # | Maßnahme | Auswirkung |
|---|---|---|
| ① | Leerraum entfernt | Hauptbeitrag zur Flächenreduktion |
| ② | Edge-mount SMA statt Panel-SMA | Footprint von 15×10mm auf 7×5mm |
| ③ | 0201 für alle Caps (C1–C3) | Kompaktere Entkopplung |
| ④ | SMD-Pads für PWR (kein Stecker) | Entfällt Connector-Footprint |
| ⑤ | Via-Raster auf 15 mm reduziert | Angepasst an kleinere Fläche |
| ⑥ | Caps auf Bottom-Layer (unter U1) | Kürzeste VCC-Verbindung |
| ⑦ | Montagelöcher auf 2 × Ø 1,6 mm | Minimal notwendig |
| ⑧ | Courtyard 0,1 mm IPC-7351 Tight | Maximale Packungsdichte |
| ⑨ | IC-Auswahl: QFN-8 2,5 × 2,0 mm | Kleinste verfügbare Bauform |

### 7.3 Physikalische Minimum-Grenze

```
Bestimmende Dimension: SMA Edge-Mount Connector
  → Groundtabs erzwingen ≥ 14 mm Mindesthöhe
  → Schaltung allein käme auf ~10 mm

Weitere Miniaturisierung:
  MMCX statt SMA  →  ~14 × 10 mm  (Handlötbar, aber Adapterkabel nötig)
  WLCSP + 01005   →  ~10 × 8 mm   (Maschinenmontage zwingend)
  < 10 × 8 mm     →  Kein Standard-SMA mehr möglich
```

### 7.4 Fertigbarkeitsgrenze

| Größe | Lötbarkeit | Besonderheit |
|---|---|---|
| 18 × 14 mm | ✅ Handlötbar | QFN-8 + 0402/0201, Standard |
| 14 × 10 mm | ⚠️ Maschinenmontage | MMCX + 0201/01005 |
| < 10 × 8 mm | ❌ Spezialprozess | Kein Standard-SMA möglich |

---

## 8. Zusammenfassung Designentscheidungen

```
Zielfrequenz 500 MHz
├── Substrat:       Rogers 4003C (Dk=3,55, tan δ=0,0027)
├── Stackup:        4-lagig Rogers/FR4-Hybrid, Gesamtdicke 1,56 mm
├── 50-Ω-Trace:     W = 1,0 mm auf Rogers 4003C h=0,508 mm
├── Entkopplung:    3-stufig 100nF + 1nF + 100pF, Abstand < 1,5mm
├── GND-Stitching:  Raster ≤ 15 mm (optimiert) / ≤ 30 mm (original)
├── HF-Sperrzone:   3 mm Clearance um RF-Trace, alle Lagen
├── Hersteller:     Leiton (Rogers/FR4-Hybrid) oder Eurocircuits RF-Pool
└── Mindestgröße:   18 × 14 mm (SMA-limitiert), handlötbar
```

---

## 9. Weiterführende Schritte (offen)

- [ ] Entkopplungsnetzwerk Detail-Schaltplan (Bauteilwerte, GND-Via-Zuordnung)
- [ ] MMCX-Variante für 14 × 10 mm Board
- [ ] Gerber-Export Dateiliste / Stückliste für Fertigung
- [ ] Netzwerkanalysator-Messplan zur Verifikation nach Bestückung
- [ ] Thermisches Via-Cluster unter U1 dimensionieren (Θ_jc → Θ_via)

---

*Dokument automatisch erstellt aus Chat-Konversation · Claude Sonnet 4.6 · 2026-12-16*
