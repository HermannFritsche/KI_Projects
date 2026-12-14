# HaushaltsKasse – Teilprompt 1c2: Visuelles Design
Reihenfolge: **Nach 1c (Navigation), vor 1d**
Neu in v5: MatchLife-Designsprache (Bordeaux-Lila + Orange-Gold)

```
Passe das visuelle Design der gesamten App an.
Verändere keine Logik, keine Routen, kein Schema, keine Datenbankabfragen.
Nur CSS/Tailwind-Klassen, Farben und Typografie anpassen.

## Referenz-Designsprache
Inspiriert durch ein modernes App-Logo mit:
  - Hauptfarbe: Bordeaux-Lila #8B1558
  - Akzentfarbe: Orange-Gold #F5A500
  - Stil: runde Ecken, kräftige Schrift, hoher Kontrast, spielerisch-modern

## Google Font
Füge in index.html hinzu:
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;900&display=swap" rel="stylesheet">
Setze in tailwind.config.ts:
  fontFamily: { sans: ['Poppins', 'system-ui', 'sans-serif'] }

## App-Name "HaushaltsKasse"
Wo immer der App-Name als H1 oder H2 angezeigt wird (Login, Sidebar, /setup):
  <span style="color:#8B1558; font-weight:900">Haushalt</span><span style="color:#F5A500; font-weight:900">Kasse</span>

## Buttons
Primäre Buttons (bg primary):
  background: #8B1558
  color: weiß
  border-radius: 12px
  font-weight: 700
  hover: background #6E0F45
  active: background #5A0A38

Outline-Buttons:
  border: 2px solid #8B1558
  color: #8B1558
  border-radius: 12px
  background: transparent
  hover: background #FDF0F7

Danger-Buttons:
  background: #ef4444
  border-radius: 12px

## Cards (ShadCN Card)
border-radius: 16px
box-shadow: 0 2px 12px rgba(139,21,88,0.07)
border: 1px solid #F3E8F0
background: #ffffff

## Inputs & Textfelder
border-radius: 10px
border: 1.5px solid #E5C8DC
background: #ffffff
focus: border-color #8B1558, outline/ring rgba(139,21,88,0.15)
placeholder: color #c4a0b8

## Navigation – Mobile Bottom Bar
background: #ffffff
border-top: 1px solid #F3E8F0
box-shadow: 0 -2px 8px rgba(139,21,88,0.06)
Aktiver Tab:
  Icon + Label Farbe: #8B1558
  Unterstrich/Indikator: 3px solid #F5A500
Inaktiver Tab:
  Icon + Label Farbe: #9ca3af
Tab 2 (➕ Ausgabe): Icon-Farbe #F5A500 (immer, kein aktiv-Zustand)

## Navigation – Desktop Sidebar
background: #ffffff
border-right: 1px solid #F3E8F0
App-Name oben: "HaushaltsKasse" zweifarbig (wie oben beschrieben)
Aktiver Nav-Link:
  background: #FDF0F7
  border-left: 4px solid #F5A500
  color: #8B1558
  font-weight: 700
Inaktiver Nav-Link:
  color: #9ca3af
  hover: background #FDF0F7, color #8B1558

## Monats-Selector (MonthSelector-Komponente)
Pfeil-Buttons: color #8B1558, hover bg #FDF0F7, border-radius 8px
Monatsname: font-weight 700, color #8B1558

## Budget-Fortschrittsbalken
Kein Budget:  Balken bg #E5C8DC (helles Lila-Grau)
< 80%:        Balken bg #22c55e (grün, unverändert)
80–99%:       Balken bg #F5A500 (Orange-Gold)
≥ 100%:       Balken bg #ef4444 (rot, unverändert)

## Avatar-Kreise
Farbliste für neue Nutzer ersetzen durch:
  ['#8B1558','#F5A500','#C41E7A','#E8890A','#6E0F45','#FFB833']
Textfarbe der Initiale: immer weiß

## Badges / Rollen-Labels
"Eigentümer":
  background: #FDF0F7
  color: #8B1558
  border: 1px solid #E5C8DC
  border-radius: 999px
  font-weight: 700
"Mitglied":
  background: #FFF8E6
  color: #9A6700
  border: 1px solid #FDDFA0
  border-radius: 999px

## Kategorie-Chips (Add-Modal)
Ausgewählt:     background #8B1558, color weiß, border-radius 10px
Nicht gewählt:  background #FDF0F7, color #8B1558, border 1px solid #E5C8DC, border-radius 10px
Hover:          background #F3E8F0

## Toast-Meldungen
Erfolg:  background #FDF0F7, border-left 4px solid #8B1558,  Icon ✓ Farbe #F5A500
Fehler:  background #FFF1F0, border-left 4px solid #ef4444,  Icon ✗ Farbe #ef4444
Info:    background #FFF8E6, border-left 4px solid #F5A500,  Icon ℹ Farbe #F5A500

## Summen-Card auf Dashboard
Betrag (große Zahl): font-weight 900, color #8B1558
Label darüber: color #9ca3af, font-size 0.85rem

## Settlement-Cards (Ausgleich-Seite)
Schuldner-Karte:
  background: linear-gradient(135deg, #FDF0F7 0%, #FFF8E6 100%)
  border: 1px solid #E5C8DC
  border-radius: 16px
Betrag in Karte: color #8B1558, font-weight 700

## /setup-Seite
Hintergrund: radial-gradient(ellipse at top, #FDF0F7 0%, #fafafa 60%)
Card: weißer Hintergrund, border-radius 20px, box-shadow wie oben

## Login & Registrierung
Hintergrund: radial-gradient(ellipse at top, #FDF0F7 0%, #fafafa 60%)
Card: weißer Hintergrund, border-radius 20px
Link "Jetzt registrieren": color #F5A500, font-weight 600, hover color #8B1558
```
