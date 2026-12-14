# CAN-Konfigurator – Entwicklungs-Workflow
**Tool:** Lovable · **Stack:** React 18 + TypeScript + Tailwind CSS + Zustand + Zod

---

## Schichtenmodell

```
L4 – Integration      ← C-Header-Export, JSON-Export/-Import
        ↓
L3 – UI-Schicht       ← Komponenten (kein eigene Logik)
        ↓
L2 – Logikschicht     ← Bitrate-Calc, Validierung, Store
        ↓
L1 – Datenschicht     ← TypeScript-Typen, Zod-Schemas, Mock-Daten
```

> Abhängigkeiten fließen **nur abwärts**. Keine Schicht kennt die über ihr liegende.

---

## Phase 1 – Fundament: Datenmodell & Typen
**Schicht:** L1  
**Ziel:** Alle Typen und Mock-Daten definiert. Keine UI. Kompiliert fehlerfrei.  
**Voraussetzung:** –  
**Risiko:** Datenmodell zu eng → Refactor bricht L2/L3. Lieber zu weit als zu eng.

### Lovable-Prompt

```
Create a TypeScript type definitions file `src/types/can.ts` with the following types:

1. `CanFrameType = 'standard' | 'extended'`
2. `CanBitratePreset = 125 | 250 | 500 | 1000`
3. `CanTimingConfig`: { prescaler: number; tseg1: number; tseg2: number; sjw: number; clockFreqKHz: number; }
4. `CanMessage`: { id: number; frameType: CanFrameType; dlc: number; data: number[]; rtr: boolean; timestamp?: number; }
5. `CanConfig`: { bitratePreset: CanBitratePreset | 'custom'; customBitrate?: number; timing: CanTimingConfig | null; frameType: CanFrameType; clockFreqKHz?: number; }
6. `CanFilter`: { id: number; mask: number; frameType: CanFrameType; }
7. `McuParams`: { clockFreqKHz: number; label?: string; } – separate type for the late-binding MCU parameter dialog

Then create `src/data/mockData.ts` with:
- `DEFAULT_CONFIG`: CanConfig with preset 500, frameType 'standard', timing: null, clockFreqKHz: undefined
  (Timing is computed later when the user provides MCU clock frequency)
- `EXAMPLE_MESSAGES`: CanMessage[] with 3 sample messages (mix of standard/extended)

No UI, no logic. Only type exports and const exports.
```

---

## Phase 2 – Kern-Logik: Bitrate, Validierung, Store
**Schicht:** L2  
**Ziel:** Bitrate-Berechnung und ID-Validierung testbar ohne Browser. Store initialisiert.  
**Voraussetzung:** Phase 1 abgeschlossen  
**Risiko:** Bitrate-Formel ist parameterabhängig – `clockFreqKHz` immer als Argument, kein Hardcode.

### Lovable-Prompt

```
Using the types from `src/types/can.ts`, create the following logic files. Tech stack: TypeScript, Zustand for state.

**`src/lib/canCalc.ts`** – pure functions, no side effects:
- `calcTiming(bitrateKbps: number, clockFreqKHz: number): CanTimingConfig` – computes prescaler, tseg1, tseg2, sjw. Formula: prescaler = floor(clockFreqKHz / (bitrateKbps * (1 + tseg1 + tseg2))). Use tseg1=13, tseg2=2, sjw=1 as defaults. `clockFreqKHz` is always a caller-supplied parameter – no default value, no hardcoded MCU assumption.
- `validateMessageId(id: number, frameType: CanFrameType): boolean` – standard: 0–0x7FF, extended: 0–0x1FFFFFFF
- `validateDlc(dlc: number): boolean` – range 0–8
- `hexToBytes(hex: string): number[]` – converts hex string to byte array
- `bytesToHex(bytes: number[]): string`

**`src/store/canStore.ts`** – Zustand store:
- State: `config: CanConfig` (timing starts as null), `messages: CanMessage[]`, `mcuParams: McuParams | null`
- Actions: `updateBitrate`, `updateFrameType`, `setMcuParams(p: McuParams)` – when called, also recomputes timing via calcTiming and stores result in config.timing
- Initialize with `DEFAULT_CONFIG` (timing: null) from `src/data/mockData.ts`

No UI components.
```

---

## Phase 3 – Konfigurator-UI: Bitrate & Frame-ID
**Schicht:** L2 + L3  
**Ziel:** Vollständig bedienbare Konfigurationsseite. Daten im Store. Lauffähig.  
**Voraussetzung:** Phase 2 abgeschlossen  
**Risiko:** Hex-Eingabe mit „0x"-Präfix – Konvention früh festlegen.

### Lovable-Prompt

```
Using `src/store/canStore.ts` and `src/lib/canCalc.ts`, build the CAN configurator UI. Tech stack: React 18, TypeScript, Tailwind CSS.

**`src/components/BitrateSelector.tsx`**:
- 4 preset buttons: 125 / 250 / 500 / 1000 kbit/s. Active preset highlighted.
- "Custom" button that reveals a numeric input (kbit/s, 10–1000).
- On change: call `updateBitrate` in store, recalculate timing via `calcTiming`.

**`src/components/FrameTypeToggle.tsx`**:
- Two-state toggle: "Standard (11-Bit)" / "Extended (29-Bit)".
- Calls `updateFrameType` in store on switch.

**`src/components/MessageIdInput.tsx`**:
- Hex text input with "0x" prefix label.
- Live validation using `validateMessageId` from store's current frameType.
- Red border + error text if out of range. Shows max value: 7FF or 1FFFFFFF.

**`src/components/TimingDisplay.tsx`**:
- Read-only table showing current timing: Prescaler, TSEG1, TSEG2, SJW, Clock.
- If `config.timing === null`: shows placeholder "Set MCU clock to calculate timing".
- Reads from store config.timing.

**`src/pages/ConfigPage.tsx`**: Layout with all 4 components, dark background, two-column grid on desktop.
```

---

## Phase 4 – Nachrichtenkomposer & Log
**Schicht:** L3  
**Ziel:** Kompletter Nachrichteneditor mit Datenbytes, RTR-Flag und Nachrichtenlog.  
**Voraussetzung:** Phase 3 abgeschlossen  
**Risiko:** Bei gesetztem RTR-Flag sind Datenbytes leer – Logik muss das erzwingen.

### Lovable-Prompt

```
Extend the app with a CAN message composer. Use existing store (`src/store/canStore.ts`) and validators from `src/lib/canCalc.ts`. Tech stack: React 18, TypeScript, Tailwind CSS.

**`src/components/DataByteEditor.tsx`**:
- 8 hex input fields (2 chars each, 00–FF per byte).
- DLC selector (0–8) that enables/disables byte fields accordingly.
- If RTR flag is active, all byte fields are disabled and shown grey.
- Reads/writes to local state; calls parent callback on change.

**`src/components/RtrToggle.tsx`**:
- Checkbox or toggle: "RTR (Remote Transmission Request)".
- When enabled: set DLC to 0 and disable DataByteEditor.

**`src/components/MessageComposer.tsx`**:
- Combines `MessageIdInput` (Phase 3), `FrameTypeToggle` (Phase 3), `RtrToggle`, `DataByteEditor`.
- "Send" button: validates all fields, calls `addMessage` on store with timestamp = Date.now(). Disabled if any validation fails.

**`src/components/MessageLog.tsx`**:
- List of `messages` from store. Each row: timestamp, ID (hex), frame type badge, DLC, data bytes (hex), RTR badge if set.
- "Clear" button calls `clearMessages`.
- Max 100 entries, oldest removed first.

Add `MessageComposer` and `MessageLog` to `ConfigPage.tsx`.
```

---

## Phase 5 – Code-Generator & Export
**Schicht:** L2 + L3 + L4  
**Ziel:** MCU-Parameter-Dialog → C-Header-Generierung → Download. JSON-Export/-Import.  
**Voraussetzung:** Phase 4 abgeschlossen  
**Risiko:** HAL-spezifische Register (STM32 HAL, NXP SDK) sind bewusst ausgeschlossen → als Phase 5b erweiterbar.

### Lovable-Prompt

```
Add C code generation and export. All source from previous phases remains unchanged. Tech stack: React 18, TypeScript, Tailwind CSS.

**`src/components/McuParamDialog.tsx`** – modal dialog, shown before any export action:
- Fields: "MCU Clock Frequency" (number input, MHz, e.g. 48), converted internally to kHz.
- Optional label field: "MCU / Board description" (free text, used as comment in generated header).
- "Apply & Generate" button: calls `setMcuParams({ clockFreqKHz, label })` on store (which also recomputes timing). Dialog closes. Export proceeds.
- If `mcuParams` is already set in store, pre-fill fields with existing values.
- Dialog is triggered by any export button when `mcuParams === null` OR when user clicks a "Change MCU..." link.

**`src/lib/codeGen.ts`** – pure function:
- `generateCanHeader(config: CanConfig, mcuParams: McuParams): string`
- Requires both arguments; throws if `config.timing === null`.
- Output – valid C header `can_config.h`:

  /* Generated by CAN Configurator – Target: <mcuParams.label> */
  /* Clock: <clockFreqKHz/1000> MHz */
  #ifndef CAN_CONFIG_H
  #define CAN_CONFIG_H
  #define CAN_BITRATE_KBPS   <value>
  #define CAN_CLOCK_FREQ_KHZ <value>
  #define CAN_PRESCALER      <value>
  #define CAN_TSEG1          <value>
  #define CAN_TSEG2          <value>
  #define CAN_SJW            <value>
  #define CAN_FRAME_MODE     <0=standard / 1=extended>
  #endif /* CAN_CONFIG_H */

**`src/components/CodePreview.tsx`**:
- Reads `config` and `mcuParams` from store. If `mcuParams === null`, shows placeholder "Set MCU parameters to generate code".
- Otherwise calls `generateCanHeader` and displays output in `<pre>` with C syntax highlight (inline CSS only).
- "Copy to clipboard" button.

**`src/components/ExportPanel.tsx`**:
- "Download can_config.h": opens McuParamDialog if needed, then downloads Blob via `URL.createObjectURL`.
- "Export JSON": downloads store config as `can_config.json` (no MCU dialog needed).
- "Import JSON": file input, validates with Zod, calls store actions to restore state.
- "Change MCU..." link: reopens McuParamDialog to update clock/label.

Add `CodePreview`, `ExportPanel` and `McuParamDialog` to `ConfigPage.tsx`.
```

---

## Modularitäts-Checkliste

| # | Kriterium | Status |
|---|-----------|--------|
| 1 | Jede Schicht ist unabhängig testbar | ✅ L1/L2 ohne Browser testbar |
| 2 | Keine zirkulären Abhängigkeiten | ✅ L3→L2→L1, nie rückwärts |
| 3 | Datenmodell in Phase 1 vollständig | ✅ inkl. `McuParams`-Typ |
| 4 | State zentral verwaltet | ✅ `useCanStore` (Zustand) |
| 5 | Jede Phase erzeugt lauffähigen Stand | ✅ Phase 3 voll bedienbar, 4+5 additiv |
| 6 | Jeder Teilprompt kontextfrei verständlich | ✅ explizite Dateipfade in jedem Prompt |
| 7 | Externe Dienste isoliert | ✅ nur in Phase 5 (L4) |
| 8 | MCU-Taktfrequenz generisch | ✅ `clockFreqKHz` immer als Argument |
| 9 | Generische C-Header-Ausgabe | ✅ HAL-spezifik als Phase 5b erweiterbar |

---

## Wichtige Architektur-Entscheidungen

| Entscheidung | Begründung |
|---|---|
| `timing: null` bis MCU-Dialog | Kein Hardcode, keine MCU-Annahme in der App-Logik |
| `McuParamDialog` nur vor Export | Nutzer kann die App vollständig konfigurieren und testen, ohne MCU-Daten zu kennen |
| Generische `#define`-Ausgabe | MCU-unabhängig; HAL-Layer als optionale Erweiterung (Phase 5b) |
| `setMcuParams` triggert Timing-Neuberechnung | Single Source of Truth im Store; keine Inkonsistenz möglich |
| Zod-Validierung beim JSON-Import | Laufzeitfehler durch korrupte Configs verhindert |

---

*Erstellt mit Claude · CAN-Kommunikationsmodul Konfigurations-Tool · Entwicklungs-Workflow für Lovable*
