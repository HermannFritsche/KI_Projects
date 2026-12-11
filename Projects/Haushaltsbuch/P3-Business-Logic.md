# HaushaltsKasse – P3: Business Logic (alle Seiten)
Phase: **PROCESS** | Reihenfolge: Nach P2 | Mode: Plan → Build

```
Implementiere die gesamte Geschäftslogik für alle Seiten.
Kein Styling. Nur funktionale Logik, Datenbankabfragen und State-Management.
HTML-Struktur als unstyled divs und native Elemente.
Verändere Schema, Auth und Routing nicht.

## /setup – Haushalt erstellen

Formular: Input (Haushalt-Name) + Button "Erstellen"
Logik beim Klick:
  1. Validiere: nicht leer, 1–50 Zeichen
  2. INSERT households { name, created_by: auth.uid() }
  3. INSERT household_members { household_id: neu.id, profile_id: auth.uid(), role: 'owner' }
  4. INSERT 8 Kategorien (je mit household_id: neu.id):
     { icon:'🛒', name:'Lebensmittel', color:'#22c55e', sort_order:1 }
     { icon:'🏠', name:'Miete',        color:'#3b82f6', sort_order:2 }
     { icon:'⚡', name:'Strom',        color:'#eab308', sort_order:3 }
     { icon:'🌐', name:'Internet',     color:'#8b5cf6', sort_order:4 }
     { icon:'🛡️', name:'Versicherung', color:'#64748b', sort_order:5 }
     { icon:'🎉', name:'Freizeit',     color:'#f97316', sort_order:6 }
     { icon:'🚗', name:'Auto',         color:'#ef4444', sort_order:7 }
     { icon:'📦', name:'Sonstiges',    color:'#94a3b8', sort_order:8 }
  5. navigate('/app/dashboard')

## MonthSelector-Komponente (MonthSelector.tsx)
Props: selectedMonth: string (Format "YYYY-MM"), onChange: (month: string) => void
State: intern, default = neues Date() als YYYY-MM
Darstellung: [←] [Monatsname Jahr auf Deutsch] [→]
Logik: Pfeile navigieren monatsweise, onChange wird aufgerufen

## /app/dashboard

State: selectedMonth (YYYY-MM), Daten vom Supabase

Datenfetching bei selectedMonth-Änderung:
  1. Summe: SELECT SUM(amount) FROM transactions WHERE household_id=X AND date LIKE 'YYYY-MM-%'
  2. Kategorien mit Transaktionen: JOIN categories + SUM(amount) GROUP BY category
  3. Budget je Kategorie: SELECT * FROM budgets WHERE household_id=X AND month='YYYY-MM'
  4. Letzte 5 Transaktionen: SELECT * FROM transactions WHERE household_id=X ORDER BY date DESC, created_at DESC LIMIT 5

Anzeige:
  - Haushalt-Name + Avatar (display_name, avatar_color)
  - MonthSelector
  - Gesamtbetrag (Intl.NumberFormat('de-DE',{style:'currency',currency:'EUR'}))
  - Kategorieliste: Emoji + Name + Betrag + Budgetbalken-Zustand als data-Attribut:
      data-state="no-budget" | "ok" | "warn" (≥80%) | "over" (≥100%)
  - Letzte-Buchungen-Liste: Emoji + Beschreibung (max 30 Zeichen) + Betrag + TT.MM. + Avatar
  - Button "Erste Ausgabe eintragen" wenn keine Transaktionen → ruft onAddClick() auf

## AddTransactionModal-Komponente (AddTransactionModal.tsx)
Ersetze den Platzhalter aus P2 mit echter Logik.
Props: isOpen, onClose, onSaved

State: amount(string), description(string), date(string=heute), categoryId, paidByProfileId, isShared(bool)
Beim Öffnen: alle Felder zurücksetzen.

Betrag-Input: type=text, nur Ziffern + max. 1 Komma. Beim Speichern: Komma → Punkt.
Live-Berechnung wenn isShared=true:
  const n = haushaltsMembers.length
  const anteil = Math.round((parseFloat(amount.replace(',','.')) / n) * 100) / 100
  Anzeige: `Aufgeteilt auf ${n} Mitglieder (je ${anteil.toFixed(2).replace('.',',')} €)`

Validierung vor Speichern: amount > 0, description nicht leer, categoryId gesetzt

Speicher-Logik is_shared=true:
  const amountNum = parseFloat(amount.replace(',','.'))
  const anteil = Math.round((amountNum / n) * 100) / 100
  const payerShare = Math.round((amountNum - anteil * (n - 1)) * 100) / 100
  INSERT transactions { ..., is_shared: true }
  INSERT n transaction_splits:
    - paid_by: { amount_owed: payerShare, is_settled: true }
    - alle anderen: { amount_owed: anteil, is_settled: false }

Speicher-Logik is_shared=false: nur INSERT transactions.
Nach Speichern: onClose(), onSaved()

## /app/settlement

State: selectedMonth

Datenfetching:
  SELECT ts.profile_id, ts.amount_owed, ts.transaction_id, t.paid_by_profile_id
  FROM transaction_splits ts JOIN transactions t ON t.id = ts.transaction_id
  WHERE t.household_id=X AND ts.is_settled=false
  AND to_char(t.date,'YYYY-MM') = selectedMonth

Schulden-Berechnung (JavaScript):
  Für jeden Nutzer:
    gutschrift = Summe(amount_owed) der anderen für Transaktionen wo paid_by=dieser Nutzer
    schulden = Summe(ts.amount_owed) wo profile_id=dieser Nutzer
    netto = gutschrift - schulden
  Greedy minimale Transfers:
    glaeubigerList (netto>0, absteigend), schuldnerList (netto<0, aufsteigend)
    Solange beide nicht leer: transfer=min(gl[0].netto, abs(sch[0].netto))
    → Eintrag: { von: sch[0].profile_id, an: gl[0].profile_id, betrag: transfer }

"Als beglichen markieren"-Logik:
  UPDATE transaction_splits SET is_settled=true, settled_at=now()
  WHERE is_settled=false
  AND profile_id = von_profile_id
  AND transaction_id IN (SELECT id FROM transactions WHERE paid_by_profile_id = an_profile_id
    AND household_id=X AND to_char(date,'YYYY-MM')=selectedMonth)
  Dann Daten neu laden.

## /app/settings

Budgets-Logik:
  Beim Laden: SELECT * FROM budgets WHERE household_id=X AND month=aktueller_monat
  Speichern (je Kategorie):
    Input leer → DELETE FROM budgets WHERE household_id=X AND category_id=Y AND month=M
    Input gefüllt → UPSERT budgets { household_id, category_id, month, limit_amount: parseFloat(val.replace(',','.')) }

Mitglieder-Logik:
  SELECT hm.role, p.username, p.display_name, p.avatar_color
  FROM household_members hm JOIN profiles p ON p.id = hm.profile_id
  WHERE hm.household_id=X ORDER BY hm.role='owner' DESC, hm.joined_at

Einladen-Logik (nur wenn eingeloggter Nutzer role='owner'):
  Suche: SELECT id, display_name, avatar_color, username FROM profiles WHERE username=eingabe
  Ergebnis A – gefunden, noch nicht Mitglied:
    Button "Hinzufügen" → INSERT household_members { household_id, profile_id: foundUser.id, role:'member' }
  Ergebnis B – bereits Mitglied → Meldung (plain text)
  Ergebnis C – nicht gefunden → Meldung (plain text)
  Ergebnis D – eigener username → Meldung (plain text)
  Debounce: 500ms | Rate-Limit: max. 10 Suchen/Minute

## Ergebnis
Alle Seiten funktional mit echter Datenbankanbindung.
Kein Styling außer funktionalen Strukturen (flex für Ausrichtung erlaubt).
Alle Daten korrekt aus Supabase geladen und gespeichert.
```
