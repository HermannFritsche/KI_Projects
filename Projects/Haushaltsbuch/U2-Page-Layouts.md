# HaushaltsKasse – U2: Page Layouts
Phase: **UI** | Reihenfolge: Nach U1 | Mode: Plan → Build

```
Wende die endgültigen Seiten-Layouts auf alle Seiten an.
Verändere KEINE TypeScript-Logik, Hooks, Datenbankabfragen oder Routing.
Nur Layout-Struktur, Abstände und visuelle Anordnung.

## /login – Layout

Zentrierter Container: min-h-screen flex items-center justify-center
  bg-gradient-to-b from-primary-light to-surface px-4

Card: w-full max-w-sm bg-white rounded-2xl p-8 shadow-[0_2px_12px_rgba(139,21,88,0.07)]
  border border-border-DEFAULT

Inhalt von oben nach unten mit gap-4:
  1. App-Name zweifarbig: text-2xl font-black text-center mb-1
  2. Subtext: text-xs text-muted text-center mb-4
  3. Label "Benutzername" + Input (Klasse aus U1)
  4. Label "Passwort" + Input (Klasse aus U1)
  5. Primärer Button "Anmelden" (Klasse aus U1)
  6. Text: text-xs text-center text-muted
     "Noch kein Konto?" + Link text-accent-DEFAULT font-semibold hover:underline

## /register – Layout

Gleiche äußere Struktur wie /login.
Card-Inhalt:
  1. App-Name + "Konto erstellen" (H2 text-primary-DEFAULT font-bold text-sm mb-4)
  2. Felder: Benutzername, Anzeigename, Passwort, Bestätigung (je Label + Input + Fehlermeldung)
     Fehlermeldung: text-xs text-danger mt-1
  3. Primärer Button "Konto erstellen"
  4. Link zurück: text-xs text-center text-muted + Link text-accent-DEFAULT

## /setup – Layout

Gleiche äußere Struktur (kein App-Shell-Wrapper, kein Nav).
Card-Inhalt:
  1. App-Name zweifarbig: text-xl text-center
  2. H2 "Willkommen! Erstelle deinen Haushalt." text-sm font-bold text-center mt-1
  3. Subtext: text-xs text-muted text-center mb-5
     "Mitglieder kannst du später in den Einstellungen einladen."
  4. Hinterlegte Box (bg-primary-light rounded-xl p-4 mb-4):
     Label "Name des Haushalts" text-xs font-bold text-primary-DEFAULT mb-2
     Input (Klasse aus U1)
  5. Primärer Button "Haushalt erstellen"
  6. Info-Box (bg-accent-light rounded-xl p-3 border border-[#FDDFA0]):
     text-xs text-amber-800 font-semibold mb-1 "8 Kategorien werden automatisch angelegt:"
     text-xs text-amber-800 "🛒 Lebensmittel · 🏠 Miete · ⚡ Strom · 🌐 Internet · ..."

## /app/dashboard – Layout

Header (bg-white border-b border-border-DEFAULT px-4 py-3):
  flex items-center justify-between
  Links: Haushalt-Name (font-bold text-primary-DEFAULT text-sm)
  Rechts: Avatar 32px + display_name (text-xs font-semibold)
  Avatar: w-8 h-8 rounded-full flex items-center justify-center text-xs font-bold text-white

MonthSelector: bg-white px-4 py-2 border-b border-border-DEFAULT

Summen-Card (Card-Klasse aus U1, mx-4 mt-4 text-center):
  Label: text-xs text-muted mb-1
  Betrag: text-3xl font-black text-primary-DEFAULT

Kategorien-Abschnitt (mt-4 px-4):
  Überschrift: text-xs font-bold text-muted uppercase tracking-wide mb-2
  Jede Zeile (flex items-center gap-2 mb-3):
    Emoji: text-base w-5 text-center
    Name: text-xs flex-1 font-medium
    Balken-Container: w-16 h-1.5 bg-border-DEFAULT rounded-full overflow-hidden
    Balken-Fill: h-full rounded-full (Farbe via data-state aus U1)
    Betrag: text-xs text-muted min-w-[40px] text-right

Letzte Buchungen (mt-4 px-4):
  Überschrift: text-xs font-bold text-muted uppercase tracking-wide mb-2
  Jede Zeile (flex items-center gap-2 py-2 border-b border-border-DEFAULT):
    Emoji: text-sm
    Beschreibung: text-xs flex-1 truncate
    Betrag: text-xs font-semibold (text-danger wenn is_shared, sonst text-primary-DEFAULT)
    Datum: text-xs text-muted
    Avatar: w-4 h-4 rounded-full text-[8px] font-bold text-white

## AddTransactionModal – Layout

Modal-Inhalt (flex flex-col gap-4 p-1):
  1. Betrag: Label + Input (groß, text-lg)
  2. Beschreibung: Label + Input
  3. Datum: Label + Input type=date
  4. Kategorien-Grid (flex flex-wrap gap-2):
     Chips aus U1
  5. "Bezahlt von": Label + Select (Klasse aus U1 Styling)
  6. "Gemeinsame Ausgabe"-Zeile (flex items-center justify-between):
     Label text-sm
     ShadCN Switch (accent-colored wenn an: thumb bleibt weiß, Track: bg-accent-DEFAULT)
  7. Aufteilung-Text (wenn isShared): text-xs text-muted
  8. Primärer Button "Speichern"

## /app/settlement – Layout

Header wie Dashboard.
MonthSelector.

Wenn Transfers vorhanden:
  Überschrift: text-sm font-bold text-primary-DEFAULT px-4 mt-4 mb-3

  Jede Transfer-Card (Settlement-Card-Klasse aus U1, mx-4 mb-3):
    Transfer-Zeile (flex items-center gap-2 flex-wrap mb-3):
      Avatar A (28px) + Name A (text-xs font-semibold)
      "schuldet" (text-xs text-muted)
      Avatar B (28px) + Name B (text-xs font-semibold)
      Betrag (font-black text-primary-DEFAULT text-sm ml-auto)
    Outline-Button "Als beglichen markieren" (Klasse aus U1)

Wenn keine Transfers:
  Zentriert (py-12 text-center):
    "✓ Alles beglichen" (text-lg font-bold text-success)
    "Keine offenen Beträge in diesem Monat" (text-xs text-muted mt-1)

## /app/settings – Layout

Budgets-Card (Card-Klasse aus U1, mx-4 mt-4):
  Überschrift "Budgets" (text-sm font-bold text-primary-DEFAULT)
  Subtext "Monatliche Limits – [Monatsname Jahr]" (text-xs text-muted mb-4)
  Jede Kategorie-Zeile (flex items-center gap-3 mb-3):
    Emoji (text-base w-5)
    Name (text-xs flex-1 font-medium)
    Input (w-20 text-xs) (Klasse aus U1 ohne w-full)
    Button "OK" (bg-primary-DEFAULT text-white text-xs font-bold px-2 py-1 rounded-lg)

Mitglieder-Card (Card-Klasse aus U1, mx-4 mt-4):
  Überschrift "Mitglieder" (text-sm font-bold text-primary-DEFAULT mb-3)
  Jede Mitglied-Zeile (flex items-center gap-3 mb-3):
    Avatar 36px
    Name (text-sm font-semibold) + @username (text-xs text-muted)
    Rollen-Badge (Klassen aus U1, ml-auto)

  Trennlinie (border-t border-border-DEFAULT my-4)

  Wenn role='owner':
    Label "Mitglied einladen" (text-xs font-bold text-primary-DEFAULT mb-2)
    Input (Klasse aus U1)
    Outline-Button "Suchen" (Klasse aus U1, mt-2)
    Ergebnis-Karte wenn gefunden:
      bg-surface border border-border-DEFAULT rounded-xl p-3 mt-3
      flex items-center gap-3
      Avatar 32px + Name + @username
      Primärer Button "Hinzufügen" (mt-2, Klasse aus U1)
    Fehlermeldung: text-xs text-danger mt-1

  Wenn role='member':
    text-xs text-muted italic "Nur der Eigentümer kann Mitglieder einladen."

## Ergebnis
Alle Seiten haben vollständige Layouts mit dem MatchLife-Design.
Typografie, Abstände, Farbgebung und Komponenten sind einheitlich.
Kein TypeScript-Code wurde geändert.
```
