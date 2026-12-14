# HaushaltsKasse – Teilprompt 1e: Dashboard
Reihenfolge: **Nach 1d**
Änderungen v4: MonthSelector als benannte Komponente; dynamischer Prozentsatz; Avatar-Größe explizit; Modal-Trigger via Props

```
Baue die /app/dashboard-Seite. Ersetze den Platzhalter-Text.
Verändere keine anderen Seiten, keine Navigation, kein Schema.

## MonthSelector-Komponente (wiederverwendbar)
Erstelle eine Komponente mit dem Namen "MonthSelector".
Sie wird auch in 1g (Ausgleich) wiederverwendet.

Props:
  selectedMonth: string  (Format "YYYY-MM", z.B. "2026-12")
  onChange: (month: string) => void

Darstellung:
  Zentriert, flex-row, align-items: center, gap: 1rem
  [← Button] [Monatsname Jahr] [→ Button]
  Monatsname: ausgeschrieben auf Deutsch + Jahr (z.B. "Dezember 2026"), Farbe #8B1558, font-weight 700
  Pfeile: ShadCN Button variant="ghost", Icon ChevronLeft / ChevronRight, Farbe #8B1558

Logik:
  ← Pfeil: Monat um 1 zurück
  → Pfeil: Monat um 1 vor
  Initial-State: aktueller Monat vom System-Datum (new Date())

## Header
Zeile (flex, justify-between, align-items: center):
  Links: Haushalt-Name (font-weight bold, font-size 1rem)
  Rechts: Avatar-Kreis 32px + display_name
  Avatar-Kreis: 32px Durchmesser, Hintergrund = profile.avatar_color,
    weiße Initiale (1. Buchstabe des display_name, uppercase, font-size 14px)

## MonthSelector einbinden
Platziere <MonthSelector> direkt unter dem Header.
Alle Daten auf der Seite reagieren auf selectedMonth.

## Summen-Card (ShadCN Card)
Label: "Ausgaben im [Monatsname]" (Monatsname aus selectedMonth berechnen, Farbe #9ca3af, font-size 0.85rem)
Betrag groß (font-weight 900, color #8B1558, font-size 2rem): Summe aller transactions.amount des Haushalts im gewählten Monat
  (alle Transaktionen unabhängig von is_shared, gefiltert nach household_id + Monat)
Format: 1.234,56 € (Intl.NumberFormat('de-DE', {style:'currency', currency:'EUR'}))

## Budget-Fortschrittsbalken
Überschrift: "Kategorien"
Nur Kategorien mit mindestens 1 Transaktion im gewählten Monat anzeigen.
Jede Zeile: [Emoji] [Name] [Betrag / Limit ODER nur Betrag]

Für jede Kategorie berechnen:
  betrag = Summe transactions.amount WHERE category_id = X AND Monat = selectedMonth
  limit = budgets.limit_amount WHERE category_id = X AND month = selectedMonth (oder null)
  pct = limit ? Math.round(betrag / limit * 100) : null

Zustände:
  limit = null:    grauer Balken (bg #E5C8DC), kein Prozentsatz, nur Betrag anzeigen
  pct < 80:        grüner Balken (bg #22c55e), Text "X,XX € von Y,XX €"
  80 ≤ pct < 100:  oranger Balken (bg #F5A500), Text "(${pct} % erreicht)"
  pct ≥ 100:       roter Balken (bg #ef4444), Text "Überschritten um X,XX €" in #ef4444

## Letzte Buchungen
Überschrift: "Letzte Buchungen"
Query: SELECT * FROM transactions WHERE household_id = X
  ORDER BY date DESC, created_at DESC LIMIT 5
  (kein Monats-Filter – zeigt immer die letzten 5, unabhängig vom Monats-Selector)

Jede Zeile (flex, align-items: center, gap: 0.75rem):
  [Kategorie-Emoji 20px] [Beschreibung max.30 Zeichen + "…" flex-grow]
  [Betrag] [Datum TT.MM.] [Avatar-Kreis 24px des paid_by-Nutzers]
  Betrag: Farbe #ef4444 wenn is_shared=true, sonst #1e293b
  Avatar-Kreis 24px: Hintergrund = avatar_color des paid_by-Profils, weiße Initiale 10px

Wenn keine Transaktionen im Haushalt vorhanden:
  Text: "Noch keine Buchungen"
  Button "Erste Ausgabe eintragen" → ruft onAddClick() aus Props auf

## Props der DashboardPage
Die Dashboard-Seite erhält vom App-Shell (aus 1c):
  onAddClick: () => void
  (zum Öffnen des Add-Modals vom Dashboard-Button aus)
```
