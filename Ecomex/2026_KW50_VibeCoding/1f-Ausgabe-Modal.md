# HaushaltsKasse – Teilprompt 1f: Ausgabe hinzufügen (Modal)
Reihenfolge: **Nach 1e** (empfohlen nach 1e)
Änderungen v4: Split-Formel korrigiert; Modal via Props aus App-Shell; Reload-Logik präzisiert

```
Ersetze den Platzhalter der AddTransactionModal-Komponente aus 1c mit dem echten Inhalt.
Verändere keine anderen Seiten, keine Navigation, kein Schema.

## Komponente: AddTransactionModal
Props (bereits in App-Shell aus 1c definiert):
  isOpen: boolean
  onClose: () => void
  onSaved: () => void   (NEU: App-Shell ruft nach erfolgreichem Speichern onSaved auf)

Mobile (< 768px): ShadCN Sheet, side="bottom"
Desktop (≥ 768px): ShadCN Dialog, zentriert, max-width 480px
Titel: "Neue Ausgabe"

Beim Öffnen: alle Felder auf Standardwerte zurücksetzen.
Beim Schließen (X oder Abbrechen): Felder werden geleert, kein Speichern.

## Felder in dieser Reihenfolge

1. Input "Betrag"
   type=text, placeholder="0,00"
   Erlaube: Ziffern + genau ein Komma als Dezimaltrennzeichen
   Ablehnen: Buchstaben, mehr als ein Komma, Leerzeichen
   Beim Speichern: ersetze Komma durch Punkt für DB-Speicherung
   Inline-Fehler: "Bitte einen gültigen Betrag eingeben (z.B. 12,50)"

2. Input "Beschreibung"
   type=text, max. 80 Zeichen
   Inline-Fehler: "Bitte eine Beschreibung eingeben"

3. DatePicker "Datum"
   Default: heutiges Datum, Anzeige: TT.MM.JJJJ

4. Kategorie-Auswahl
   Horizontales Scroll-Grid (flex, overflow-x: auto, gap: 0.5rem, padding: 0.25rem)
   Jede Kategorie: Emoji + Name als Chip/Button (ShadCN Badge variant)
   Ausgewählt: bg #8B1558, text weiß, border-radius 10px
   Nicht ausgewählt: bg #f1f5f9, text #1e293b
   Inline-Fehler wenn nicht gewählt: "Bitte eine Kategorie wählen"

5. Dropdown "Bezahlt von"
   Alle Haushaltsmitglieder: [Avatar-Farbkreis 20px] [display_name]
   Default: eingeloggter Nutzer (hat immer einen Wert, keine Validierung nötig)

6. Toggle "Gemeinsame Ausgabe" (default: aus)
   Wenn an → Live-Text direkt darunter (font-size 0.85rem, Farbe: muted):
   "Wird auf alle X Mitglieder aufgeteilt (je X,XX €)"
   Berechnung live beim Tippen:
     const anteil = Math.round((amount / n) * 100) / 100
     const payerShare = amount - anteil * (n - 1)
     Anzeige des anteil-Werts (alle zahlen gleich viel, Zahler übernimmt ggf. 1 Cent mehr)

## Button "Speichern" (volle Breite, bg: #8B1558, text: weiß, border-radius: 12px, font-weight: 700, margin-top: 1.5rem)
Prüfe vor dem Speichern: Betrag, Beschreibung, Kategorie (Fehler inline unter dem Feld).
"Bezahlt von" hat immer einen Default, keine Prüfung nötig.

## Speicher-Logik: is_shared = true
-- KORRIGIERTE FORMEL: Gesamtbetrag wird exakt aufgeteilt --
n = Anzahl Haushaltsmitglieder (alle profile_ids aus household_members)
anteil = Math.round((amount / n) * 100) / 100        -- gleicher Anteil für alle anderen
payerShare = amount - anteil * (n - 1)                -- Zahler übernimmt Rundungsrest
  (Beispiel: 10€ / 3 Personen → anteil=3,33, payerShare=10-6,66=3,34)
  (Prüfung: payerShare + anteil*(n-1) = amount ✓)

1. INSERT transactions { household_id, category_id, paid_by_profile_id, description,
                         amount, date, is_shared: true }
2. INSERT n Einträge in transaction_splits:
   - paid_by_profile_id: { amount_owed: payerShare, is_settled: true }
   - alle anderen Mitglieder: { amount_owed: anteil, is_settled: false }

## Speicher-Logik: is_shared = false
Nur INSERT in transactions { ..., is_shared: false }.
Keine Einträge in transaction_splits.

## Nach dem Speichern
1. Modal schließen (onClose())
2. onSaved() aufrufen → App-Shell aktualisiert die aktive Seite
   (Die App-Shell ruft auf der aktuell aktiven Route einen Reload/Refetch aus,
    nicht nur auf dem Dashboard)
```
