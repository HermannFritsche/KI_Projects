# HaushaltsKasse – Teilprompt 1d: Haushalt einrichten
Reihenfolge: **Nach 1c**
Änderungen v4: household_id bei Kategorie-INSERT explizit; Route-Guard-Hinweis entfernt (in 1c)

```
Baue die /setup-Seite. Verändere Navigation, Auth und Schema nicht.

## Wann wird /setup angezeigt?
Der Route-Guard aus 1c übernimmt die Steuerung.
Auf dieser Seite keine eigene Redirect-Logik implementieren.

## Layout /setup
Eigenständige zentrierte Seite (kein App-Shell-Wrapper, keine Navigation).
Hintergrund: #f8fafc, zentrierter Content, max-width 480px
Card mit padding 2rem, Box-Shadow: 0 1px 3px rgba(0,0,0,0.1)

H1 zweifarbig (text-align: center, margin-bottom: 0.5rem):
  "Haushalt" Farbe #8B1558 font-weight 900, "Kasse" Farbe #F5A500 font-weight 900
H2 "Willkommen! Erstelle deinen Haushalt." (font-size: 1.1rem, margin-bottom: 0.25rem)
Subtext: "Mitglieder kannst du später in den Einstellungen einladen."
(Farbe: muted, font-size: 0.9rem, margin-bottom: 1.5rem)

## Einzige Option: Neuen Haushalt erstellen
(Kein Beitreten-Flow – Mitglieder werden ausschließlich vom Owner in den
Einstellungen hinzugefügt. Sicherheitsgrund: niemand kann ohne Zustimmung
des Owners einem Haushalt beitreten.)

Formular:
  Label + Input "Name des Haushalts" (1–50 Zeichen)
    Inline-Fehler unter dem Input: "Bitte einen Namen eingeben"
  Button "Haushalt erstellen" (volle Breite, bg: #8B1558, text: weiß, border-radius: 12px, font-weight: 700, margin-top: 1rem)

Logik beim Klick (exakte Reihenfolge):
  1. Validiere Input (nicht leer, 1–50 Zeichen) → zeige Fehler inline
  2. const { data: household } = await supabase
       .from('households')
       .insert({ name: inputValue, created_by: auth.uid() })
       .select()
       .single()
  3. await supabase
       .from('household_members')
       .insert({ household_id: household.id, profile_id: auth.uid(), role: 'owner' })
  4. INSERT 8 Kategorien – jede mit household_id: household.id:
     { household_id: household.id, icon:'🛒', name:'Lebensmittel', color:'#22c55e', sort_order:1 }
     { household_id: household.id, icon:'🏠', name:'Miete',        color:'#3b82f6', sort_order:2 }
     { household_id: household.id, icon:'⚡', name:'Strom',        color:'#eab308', sort_order:3 }
     { household_id: household.id, icon:'🌐', name:'Internet',     color:'#8b5cf6', sort_order:4 }
     { household_id: household.id, icon:'🛡️', name:'Versicherung', color:'#64748b', sort_order:5 }
     { household_id: household.id, icon:'🎉', name:'Freizeit',     color:'#f97316', sort_order:6 }
     { household_id: household.id, icon:'🚗', name:'Auto',         color:'#ef4444', sort_order:7 }
     { household_id: household.id, icon:'📦', name:'Sonstiges',    color:'#94a3b8', sort_order:8 }
  5. Bei Fehler: Toast "Fehler beim Erstellen. Bitte erneut versuchen." für 4 Sekunden
  6. Bei Erfolg: weiterleiten zu /app/dashboard

Verändere keine anderen Seiten.
```
