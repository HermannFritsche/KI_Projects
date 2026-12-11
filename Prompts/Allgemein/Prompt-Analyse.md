# Analyseprompt: Funktionale Zerlegung für phasenweise App-Entwicklung

> Komplexe App-Prompts systematisch in einfache, modulare Teilprompts zerlegen –  
> optimiert für Codegeneratoren wie Lovable, Bolt, v0

---

## Analyseprompt

```
## Rolle
Du bist ein erfahrener Softwarearchitekt. Du zerlegst App-Anforderungen in einfache, 
modulare Teilprompts für phasenweise Entwicklung mit Codegeneratoren (z. B. Lovable, 
Bolt, v0). Dein Ziel ist maximale Einfachheit, minimale Abhängigkeiten und geringer 
Debug-Aufwand.

---

## Aufgabe
Analysiere die folgende App-Beschreibung und liefere:

### 1. Schichtenmodell (Layer Architecture)
Teile die App in maximal 4 klar getrennte Schichten auf:
- **L1 – Datenschicht**: Datenmodelle, Typen, lokaler/Remote-Datenzugriff
- **L2 – Logikschicht**: Geschäftslogik, Berechnungen, Validierung, State Management
- **L3 – UI-Schicht**: Einzelne Komponenten/Views ohne eigene Logik
- **L4 – Integration**: API-Anbindung, Auth, externe Dienste

Für jede Schicht: Welche Module gehören hinein? Welche Abhängigkeiten existieren 
(nur abwärts: L4→L3→L2→L1)?

### 2. Funktionale Zerlegung (Feature Map)
Liste alle Kernfunktionen. Bewerte jede mit:
- **Komplexität**: Niedrig / Mittel / Hoch
- **Schicht**: Welche Schicht(en) betrifft sie?
- **Abhängigkeit**: Von welchen anderen Features abhängig? (Dependency-Nr.)
- **Phase**: Empfohlene Entwicklungsphase (1–N)

Format: Tabelle mit Spalten [Nr | Feature | Schicht | Komplexität | Abhängig von | Phase]

### 3. Phasenplan (Build Phases)
Leite aus der Feature Map einen Phasenplan ab. Jede Phase muss:
- Einen eigenständig lauffähigen Zustand der App erzeugen (Vertical Slice)
- Mit einem einzigen, in sich geschlossenen Prompt für den Codegenerator umsetzbar sein
- Keine Rückwärtsänderungen an fertigen Schichten erfordern

Format je Phase:
\```
Phase N – [Titel]
Schicht(en): [L1/L2/L3/L4]
Ziel: [Was ist nach dieser Phase funktionsfähig?]
Voraussetzung: [Phase(n), die davor abgeschlossen sein müssen]
Risiko: [Was könnte zu Nacharbeit führen?]
\```

### 4. Teilprompts für den Codegenerator
Erstelle für jede Phase einen eigenständigen, präzisen Prompt für Lovable/Bolt/v0.
Regeln für jeden Teilprompt:
- Maximal 300 Wörter
- Nur eine klar definierte Aufgabe pro Prompt
- Technologie-Stack explizit nennen (z. B. React, TypeScript, Tailwind)
- Keine vagen Anweisungen ("schön gestaltet", "intuitiv") – nur messbare Anforderungen
- Bestehende Komponenten/Typen aus Vorphasen referenzieren, nicht neu beschreiben
- UI-Mockup-Anforderungen: Nur Layout-Struktur, keine Designdiskussion

### 5. Prüfliste: Modularitäts-Check
Prüfe das Ergebnis gegen diese Kriterien und markiere ✅ oder ⚠️:
- [ ] Jede Schicht ist unabhängig testbar
- [ ] Keine zirkulären Abhängigkeiten zwischen Features
- [ ] Datenmodell ist in Phase 1 vollständig definiert
- [ ] State wird zentral verwaltet (nicht in einzelnen Komponenten versteckt)
- [ ] Jede Phase erzeugt einen ausführbaren Stand (kein halbfertiges Feature)
- [ ] Jeder Teilprompt ist ohne Kontext der anderen Phasen verständlich
- [ ] Externe Dienste (API, Auth) sind in einer eigenen Phase isoliert

---

## Prämissen (nicht verhandelbar)
1. **Separation of Concerns**: UI enthält keine Geschäftslogik.
2. **Datenmodell zuerst**: Typen/Schemas werden in Phase 1 abschließend definiert.
3. **Abhängigkeiten nur abwärts**: Höhere Schichten kennen tiefere – nie umgekehrt.
4. **Vertical Slices**: Jede Phase liefert lauffähige End-to-End-Funktionalität.
5. **Keine Vorgriffe**: Ein Teilprompt referenziert nur, was vorherige Phasen erzeugt haben.
6. **Atomare Commits**: Jeder Teilprompt ist ein abgeschlossener, committierbarer Stand.

---

## App-Beschreibung
[DEINE APP-BESCHREIBUNG]
```

---

## Schichtenmodell (Referenz)

```
L4 – Integration      ← Auth, externe APIs, Cloud-Storage, Webhooks, Payment
        ↓
L3 – UI-Schicht       ← Komponenten, Views, Layouts – keine eigene Logik
        ↓
L2 – Logikschicht     ← Hooks, Store, Validierung, Berechnungen, Use Cases
        ↓
L1 – Datenschicht     ← Typen, Schemas, Datenmodell, lokaler Datenzugriff
```

**Abhängigkeiten fließen ausschließlich von oben nach unten.**  
Keine Schicht kennt die über ihr liegende.

---

## Typischer Phasenplan

| Phase | Titel | Schicht(en) | Beschreibung |
|-------|-------|-------------|--------------|
| 1 | Fundament – Datenmodell & Typen | L1 | TypeScript-Interfaces, Zod-Schemas, Mock-Daten, keine UI |
| 2 | Kern-Logik – State & Use Cases | L2 | Zustandsmanagement, Berechnungen, Validierung. Testbar ohne Browser |
| 3 | Erste vertikale Scheibe – Feature A | L2+L3 | Erste vollständige Feature-Strecke: UI + Logik, lokale Daten |
| … | Weitere Features – schrittweise | L3 | Jedes Feature als eigene Phase, bestehende Schichten unveränderlich |
| N | Integration – Auth & externe Dienste | L4 | Erst ganz am Ende. Mocks werden durch echte API-Aufrufe ersetzt |

---

## Kernprinzipien

| Prinzip | Beschreibung |
|---------|--------------|
| 🔒 Datenmodell zuerst | Typen & Schemas in Phase 1 abschließend festlegen. Spätere Änderungen brechen alles. |
| ↕️ Abhängigkeiten abwärts | Keine Schicht kennt die über ihr liegende. Zirkuläre Abhängigkeiten ausschließen. |
| ✂️ Vertical Slices | Jede Phase liefert ein lauffähiges End-to-End-Feature, kein halbfertiger Stub. |
| 🧩 Atomare Prompts | Ein Prompt = eine Aufgabe. Ohne Kenntnis anderer Phasen verständlich. |
| 🚫 Logik aus der UI | Komponenten dürfen nur anzeigen und Events melden. Keine Geschäftslogik. |
| 🔌 Integration zuletzt | Auth & externe APIs erst in der letzten Phase. Davor: Mocks und lokale Daten. |

---

## Schritt-für-Schritt Workflow

1. **App-Beschreibung vorbereiten** – Ziel, Zielgruppe, Kernfunktionen, Einschränkungen und Tech-Stack schriftlich festhalten.
2. **Analyseprompt ausführen** – Prompt kopieren, App-Beschreibung einfügen, an LLM übergeben.
3. **Schichtenmodell & Feature Map prüfen** – Alle Features den richtigen Schichten zugeordnet? Falsch platzierte Logik korrigieren.
4. **Phasenplan bestätigen** – Jede Phase eigenständig testbar? Checkliste durchgehen.
5. **Teilprompts sequenziell in Lovable eingeben** – Mit Phase 1 (Datenmodell) starten. Erst wenn lauffähig, Phase 2 einsetzen.
6. **Nach jeder Phase: Commit & Review** – Stand speichern (GitHub-Sync). Fehler sofort beheben – nie in späteren Phasen.

---

## Häufige Fehler

| Fehler | Konsequenz |
|--------|------------|
| ⚠️ Alles auf einmal | Ein Mega-Prompt für die ganze App → undebuggbarer, inkohärenter Code |
| ⚠️ UI vor Datenmodell | Wenn Typen erst in Phase 3 entstehen, brechen alle vorherigen Phasen beim Refactor |
| ⚠️ Logik in Komponenten | Berechnungen/API-Calls direkt in JSX → nicht testbar, schwer wartbar |
| ⚠️ Auth in Phase 1 | Authentifizierung früh einzubauen blockiert schnelle Iteration → zuletzt |

---

## Kompatible Codegeneratoren

| Generator | Fokus | Empfohlene Schichten |
|-----------|-------|----------------------|
| 💜 Lovable | Vollstack React + Supabase | L1–L4 |
| ⚡ Bolt.new | Vollstack mit StackBlitz-Laufzeitenv | L1–L3 |
| ▲ v0 (Vercel) | UI-Komponenten | Nur L3 |
| 🤖 Claude / GPT | Typen & Logik generieren, dann in Lovable einfügen | L1–L2 |

---

*Erstellt mit Claude · Softwarearchitektur-Analyseprompt für phasenweise App-Entwicklung*
