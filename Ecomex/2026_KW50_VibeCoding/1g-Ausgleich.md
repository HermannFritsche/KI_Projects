# HaushaltsKasse – Teilprompt 1g: Ausgleich
Reihenfolge: **Nach 1f**
Änderungen v4: MonthSelector-Import benannt; Avatar-Größe ergänzt; Berechnungslogik präzisiert

```
Baue die /app/settlement-Seite. Ersetze den Platzhalter-Text.
Verändere keine anderen Seiten, kein Schema.

## MonthSelector einbinden
Importiere die MonthSelector-Komponente aus 1e.
Platziere sie am Seitenanfang (gleiche Optik wie auf dem Dashboard).
Default: aktueller Monat vom System-Datum.
Alle Berechnungen auf dieser Seite reagieren auf selectedMonth.

## Schulden-Berechnung für selectedMonth
Schritt 1 – Hole Daten:
  SELECT ts.profile_id, ts.amount_owed, t.paid_by_profile_id, t.amount
  FROM transaction_splits ts
  JOIN transactions t ON t.id = ts.transaction_id
  WHERE t.household_id = [aktueller Haushalt]
    AND t.is_shared = true
    AND ts.is_settled = false
    AND DATE_TRUNC('month', t.date) = DATE_TRUNC('month', [selectedMonth])

Schritt 2 – Berechne Netto-Saldo je Mitglied:
  Für jeden Nutzer A:
    guthaben_A = Summe der amount_owed aller anderen Mitglieder
                 für Transaktionen wo paid_by_profile_id = A
    schulden_A = Summe der ts.amount_owed wo ts.profile_id = A AND is_settled = false
    netto_A = guthaben_A - schulden_A
    netto_A > 0 → bekommt Geld
    netto_A < 0 → schuldet Geld

Schritt 3 – Minimale Transfers (greedy):
  glaeubigerList = Mitglieder mit netto > 0 (absteigend sortiert)
  schuldnerList  = Mitglieder mit netto < 0 (aufsteigend sortiert)
  Solange beide Listen nicht leer:
    transfer = min(glaeubigerList[0].netto, abs(schuldnerList[0].netto))
    Eintrag: { von: schuldnerList[0], an: glaeubigerList[0], betrag: transfer }
    glaeubigerList[0].netto -= transfer
    schuldnerList[0].netto += transfer
    Entferne Einträge mit netto ≈ 0 (< 0.01 €)

## Anzeige
Wenn Transfers vorhanden:
  Überschrift "Offene Beträge" (font-weight bold, margin-bottom: 1rem)
  Je Transfer eine ShadCN Card (padding: 1rem, margin-bottom: 0.75rem,
    background: linear-gradient(135deg, #FDF0F7 0%, #FFF8E6 100%),
    border: 1px solid #E5C8DC, border-radius: 16px):
    Zeile: [Avatar A 32px] [display_name A] schuldet [Avatar B 32px] [display_name B] [X,XX €]
    Avatar 32px: Kreis, Hintergrund = avatar_color, weiße Initiale 14px
    Betrag: font-weight bold, Farbe #8B1558
    Button "Als beglichen markieren" (ShadCN variant="outline", volle Breite, margin-top: 0.75rem)

  Klick "Als beglichen markieren":
    UPDATE transaction_splits
    SET is_settled = true, settled_at = now()
    WHERE is_settled = false
      AND transaction_id IN (
        SELECT id FROM transactions
        WHERE household_id = [aktueller Haushalt]
          AND DATE_TRUNC('month', date) = DATE_TRUNC('month', [selectedMonth])
      )
      AND (
        (profile_id = [von] AND transaction_id IN (
          SELECT id FROM transactions WHERE paid_by_profile_id = [an]
        ))
        OR
        (profile_id = [an] AND transaction_id IN (
          SELECT id FROM transactions WHERE paid_by_profile_id = [von]
        ))
      )
    Seite nach Update neu laden (Daten neu fetchen, kein Hard-Reload).

Wenn keine Transfers:
  Zentriert, padding: 3rem 0:
    Text "✓ Alles beglichen" (Farbe #22c55e, font-size 1.2rem, font-weight 700)
    Text "Keine offenen Beträge in diesem Monat" (Farbe muted, font-size 0.9rem, margin-top: 0.5rem)
```
