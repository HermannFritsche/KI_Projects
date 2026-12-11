# HaushaltsKasse – U1: Design System
Phase: **UI** | Reihenfolge: Nach P3 (Logik getestet) | Mode: Plan → Build

```
Wende das globale Design-System auf die gesamte App an.
Verändere KEINE TypeScript-Logik, Hooks, Datenbankabfragen oder Routing.
Nur CSS/Tailwind-Klassen und visuelle Markup-Struktur.

## Font
In index.html hinzufügen:
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;900&display=swap" rel="stylesheet">
In tailwind.config.ts:
  fontFamily: { sans: ['Poppins', 'system-ui', 'sans-serif'] }

## Design Tokens in tailwind.config.ts
colors: {
  primary:  { DEFAULT: '#8B1558', dark: '#6E0F45', light: '#FDF0F7' },
  accent:   { DEFAULT: '#F5A500', dark: '#E8890A', light: '#FFF8E6' },
  success:  '#22c55e',
  danger:   '#ef4444',
  muted:    '#9ca3af',
  surface:  '#fafafa',
  border:   { DEFAULT: '#F3E8F0', input: '#E5C8DC' },
}

## App-Name "HaushaltsKasse" – überall wo er als Titel erscheint
<span class="text-primary-DEFAULT font-black">Haushalt</span>
<span class="text-accent-DEFAULT font-black">Kasse</span>

## Hintergründe
Globaler Seitenhintergrund: bg-surface (#fafafa)
Login, Register, /setup: Hintergrund radial-gradient(ellipse at top, #FDF0F7 0%, #fafafa 60%)
  → Tailwind: bg-gradient-to-b from-primary-light to-surface

## Buttons
Primärer Button (überall in der App):
  bg-primary-DEFAULT text-white rounded-xl font-bold px-4 py-2 w-full
  hover:bg-primary-dark active:scale-95 transition-all

Outline-Button:
  border-2 border-primary-DEFAULT text-primary-DEFAULT rounded-xl font-bold px-4 py-2 w-full
  hover:bg-primary-light transition-all

## Cards (ShadCN Card)
Alle Cards erhalten:
  rounded-2xl border border-border-DEFAULT shadow-[0_2px_12px_rgba(139,21,88,0.07)] bg-white

## Inputs & Textfelder (alle Inputs in der App)
rounded-xl border-[1.5px] border-border-input bg-white px-3 py-2 text-sm
focus:border-primary-DEFAULT focus:ring-2 focus:ring-primary-light outline-none
placeholder:text-muted

## Toasts / Alerts
Erfolg: bg-primary-light border-l-4 border-primary-DEFAULT text-primary-DEFAULT rounded-lg p-3
Fehler: bg-red-50 border-l-4 border-danger text-danger rounded-lg p-3
Info:   bg-accent-light border-l-4 border-accent-DEFAULT text-amber-800 rounded-lg p-3

## Avatar-Kreise
Alle Avatare: rounded-full flex items-center justify-center font-bold text-white
Farbwerte bleiben wie im Profil gespeichert (avatar_color aus DB)

## Rollen-Badges
"Eigentümer": bg-primary-light text-primary-DEFAULT border border-border-input
  rounded-full text-xs font-bold px-2 py-0.5
"Mitglied": bg-accent-light text-amber-800 border border-[#FDDFA0]
  rounded-full text-xs font-bold px-2 py-0.5

## Kategorie-Chips (Add-Modal)
Ausgewählt:   bg-primary-DEFAULT text-white rounded-xl px-3 py-1.5 text-xs font-semibold
Nicht gewählt: bg-primary-light text-primary-DEFAULT border border-border-input rounded-xl px-3 py-1.5 text-xs
Hover: bg-[#F3E8F0]

## Navigation – Mobile Bottom Bar (Viewport < 768px)
nav: fixed bottom-0 left-0 right-0 h-14 bg-white border-t border-border-DEFAULT
  flex items-stretch shadow-[0_-2px_8px_rgba(139,21,88,0.06)]
Aktiver Tab: text-primary-DEFAULT font-bold border-t-[2.5px] border-accent-DEFAULT pt-0.5
Inaktiver Tab: text-muted
Tab "Ausgabe" (➕): text-accent-DEFAULT (immer, kein aktiv-Zustand)
Content-Bereich: pb-14

## Navigation – Desktop Sidebar (Viewport ≥ 768px)
aside: fixed left-0 top-0 bottom-0 w-60 bg-white border-r border-border-DEFAULT flex flex-col
App-Name oben: p-5 text-xl
Nav-Links: px-4 py-3 flex items-center gap-3 text-sm font-semibold rounded-xl mx-2
  Aktiv: bg-primary-light text-primary-DEFAULT border-l-4 border-accent-DEFAULT
  Inaktiv: text-muted hover:bg-primary-light hover:text-primary-DEFAULT transition-colors
Main-Content: ml-60 max-w-5xl p-6

## Add-Modal: responsiv
Mobile (<768px): ShadCN Sheet side="bottom" mit rounded-t-2xl
Desktop (≥768px): ShadCN Dialog max-w-[480px]
Modal-Header: border-b border-border-DEFAULT pb-3 mb-4
  Titel: text-primary-DEFAULT font-bold text-base
  X-Button: text-muted hover:text-primary-DEFAULT

## MonthSelector-Komponente
Pfeile: p-1.5 rounded-lg hover:bg-primary-light text-primary-DEFAULT transition-colors
Monatsname: font-bold text-primary-DEFAULT text-sm
Container: flex items-center justify-center gap-4 py-2 bg-white

## Budget-Fortschrittsbalken – Farben nach data-state
[data-state="no-budget"] → Balken: bg-border-input (helles Lila-Grau)
[data-state="ok"]        → Balken: bg-success
[data-state="warn"]      → Balken: bg-accent-DEFAULT
[data-state="over"]      → Balken: bg-danger, Betrag-Text: text-danger

## Settlement-Cards (Ausgleich-Seite)
background: linear-gradient(135deg, #FDF0F7 0%, #FFF8E6 100%)
border border-border-input rounded-2xl p-4

Betrag in der Karte: font-black text-primary-DEFAULT text-base

## Ergebnis
Die gesamte App hat das MatchLife-Design (Bordeaux-Lila + Orange-Gold + Poppins).
Alle Seiten sehen einheitlich aus. Kein TypeScript-Code wurde geändert.
```
