# HaushaltsKasse – Teilprompt 1h: Einstellungen
Reihenfolge: **Nach 1d** (empfohlen zuletzt)
Änderungen v4: profile_id bei Mitglieder-Hinzufügen explizit; Budget-Monat dokumentiert; Toast-Dauer ergänzt

```
Baue die /app/settings-Seite. Ersetze den Platzhalter-Text.
Verändere keine anderen Seiten, kein Schema.

## Bereich A: Budgets (ShadCN Card)
Überschrift: "Budgets"
Subtext: "Monatliche Limits für [aktueller Monatsname, z.B. 'Dezember 2026']"
Hinweis-Text (klein, Farbe muted): "Budgets gelten immer für den aktuellen Kalendermonat."

Alle 8 Kategorien, sortiert nach sort_order.
Jede Zeile (flex, align-items: center, gap: 0.75rem):
  [Emoji 20px] [Kategorie-Name flex-grow] [Input max-width 120px] [Button "Speichern"]

Input:
  type=text, placeholder="kein Limit"
  Komma als Dezimaltrennzeichen (z.B. "150,00")
  Beim Laden: vorausgefüllt mit bestehendem limit_amount für
    month = aktueller Kalendermonat im Format YYYY-MM
    oder leer wenn kein Budget gesetzt
  Beim Speichern: ersetze Komma durch Punkt

Klick "Speichern" (je Kategorie einzeln):
  Input leer →
    DELETE FROM budgets
    WHERE household_id = X AND category_id = Y AND month = 'YYYY-MM'
    Toast "Budget entfernt" für 2 Sekunden
  Input gefüllt (Zahl > 0) →
    UPSERT budgets { household_id, category_id, month: aktuellerMonat, limit_amount }
    Toast "Budget gespeichert" für 3 Sekunden
  Input ungültig (kein gültiger Betrag) →
    Inline-Fehler unter dem Input: "Bitte einen gültigen Betrag eingeben"

## Bereich B: Mitglieder (ShadCN Card, darunter)
Überschrift: "Mitglieder"

Mitgliederliste: owner zuerst, dann member, sortiert nach joined_at.
Jede Zeile (flex, align-items: center, gap: 0.75rem):
  [Avatar-Kreis 36px mit Initiale] [display_name bold] [@username Farbe muted]
  [Rolle-Badge flex-shrink-0]
  "Eigentümer": bg #FDF0F7, text #8B1558, border 1px solid #E5C8DC, border-radius 999px, font-size 0.75rem, font-weight 700, padding 0.2rem 0.5rem
  "Mitglied":   bg #FFF8E6, text #9A6700, border 1px solid #FDDFA0, border-radius 999px, font-size 0.75rem, padding 0.2rem 0.5rem
  Avatar 36px: Kreis, Hintergrund = avatar_color, weiße Initiale 15px

Trennlinie (ShadCN Separator, margin: 1rem 0)

## Unterbereich "Mitglied einladen"
Prüfe: role des eingeloggten Nutzers im aktuellen Haushalt
  → SELECT role FROM household_members WHERE profile_id = auth.uid() AND household_id = X

Wenn role = 'member':
  Zeige grauen Text (Farbe muted, font-size 0.9rem):
  "Nur der Eigentümer kann Mitglieder einladen."
  Kein Eingabefeld anzeigen.

Wenn role = 'owner':
  Label "Mitglied einladen"
  Input (type=text, placeholder="Benutzername eingeben")
  Button "Suchen" (ShadCN variant="outline")
  Debounce: 500ms nach letztem Tastendruck vor der Suche
  Rate-Limit clientseitig: Zähler pro Minute, max. 10 Suchen
    Bei Überschreitung: Button deaktivieren für 60 Sekunden
    Text unter Button: "Zu viele Suchen. Bitte kurz warten." (Farbe warning)

  Suche: SELECT id, display_name, avatar_color, username
         FROM profiles WHERE username = eingegebener_username

  Ergebnis A – Username gefunden, noch nicht Mitglied des Haushalts:
    Ergebnis-Karte (bg #f8fafc, border, border-radius, padding 0.75rem):
      [Avatar-Kreis 32px] [display_name bold] [@username Farbe muted]
      Button "Hinzufügen" (bg #8B1558, text weiß, border-radius 12px, font-weight 700, volle Breite, margin-top: 0.5rem)
    Klick "Hinzufügen":
      INSERT household_members {
        household_id: aktuellerHaushalt.id,
        profile_id: foundUser.id,   -- ID des GEFUNDENEN Nutzers, NICHT des eingeloggten!
        role: 'member'
      }
      Bei Erfolg: Mitgliederliste sofort neu laden, Suchfeld leeren, Ergebnis-Karte ausblenden
      Bei Fehler: Toast "Fehler beim Hinzufügen. Bitte erneut versuchen." für 4 Sekunden

  Ergebnis B – gefunden, bereits Mitglied:
    Inline-Fehler unter dem Input: "Diese Person ist bereits Mitglied"

  Ergebnis C – nicht gefunden:
    Inline-Fehler unter dem Input: "Benutzername nicht gefunden"

  Ergebnis D – eigener Username:
    Inline-Fehler unter dem Input: "Du bist bereits Mitglied dieses Haushalts"

Verändere keine anderen Seiten.
```
