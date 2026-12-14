# HaushaltsKasse – Teilprompt 1c: App-Shell + Navigation
Reihenfolge: **Nach 1b** (danach 1c2-Design ausführen)
Änderungen v5: Farbwerte auf MatchLife-Palette; App-Name zweifarbig

```
Füge die App-Shell mit responsiver Navigation hinzu.
Verändere Login, Registrierung und Datenbankschema nicht.

## App-Shell (/app/*)
Wrapper-Layout für alle eingeloggten Seiten.
Hintergrund: #f8fafc (volle Höhe)

## Globaler Modal-State in der App-Shell
Definiere in der App-Shell-Komponente:
  const [isAddModalOpen, setIsAddModalOpen] = useState(false)

Übergib diese Props an alle Kind-Komponenten die sie benötigen:
  - Navigation erhält: onAddClick={() => setIsAddModalOpen(true)}
  - Dashboard-Seite erhält: isAddModalOpen, onAddModalClose={() => setIsAddModalOpen(false)}
  - Add-Modal-Komponente (wird in 1f gebaut) erhält: isOpen={isAddModalOpen}, onClose={() => setIsAddModalOpen(false)}

## Navigation – Mobile (Viewport < 768px)
Fixierte Bottom Navigation Bar:
  Position: fixed, bottom: 0, left: 0, right: 0
  Höhe: 56px, Hintergrund: weiß, Box-Shadow: 0 -1px 0 #e2e8f0
  Content-Bereich: padding-bottom 56px

4 Tabs gleichmäßig verteilt, Icon (24px) über Label (11px):
  Tab 1: 🏠  "Übersicht"      → /app/dashboard
  Tab 2: ➕  "Ausgabe"        → ruft onAddClick() auf (öffnet Modal, kein Route-Wechsel)
  Tab 3: ⚖️  "Ausgleich"     → /app/settlement
  Tab 4: ⚙️  "Einstellungen" → /app/settings
Aktiver Tab: Farbe #8B1558, font-weight bold, Unterstrich 3px #F5A500
Inaktiver Tab: Farbe #9ca3af
Tab 2 (➕): Icon-Farbe #F5A500 (immer), kein aktiv-Zustand

## Navigation – Desktop (Viewport ≥ 768px)
Linke Sidebar statt Bottom Bar:
  Position: fixed, left: 0, top: 0, bottom: 0
  Breite: 240px, Hintergrund: weiß, Border-right: 1px solid #e2e8f0
  App-Name oben (padding: 1.5rem 1rem 1rem):
    "Haushalt" in #8B1558 font-weight 900, "Kasse" in #F5A500 font-weight 900
  4 Nav-Links vertikal: Icon (20px) + Label, padding 0.75rem 1rem
    Aktiv: bg #FDF0F7, border-left 4px solid #F5A500, Text #8B1558, font-weight 700
    Inaktiv: Text #9ca3af, hover bg #FDF0F7, hover Text #8B1558
  Main-Content: margin-left 240px, max-width 1200px, padding 2rem
  "Ausgabe"-Link ruft onAddClick() auf, kein Route-Wechsel

## Add-Modal: responsiv (Platzhalter – wird in 1f gefüllt)
Erstelle eine leere AddTransactionModal-Komponente:
  Mobile (< 768px): ShadCN Sheet, side="bottom", Titel "Neue Ausgabe"
  Desktop (≥ 768px): ShadCN Dialog, zentriert, max-width 480px, Titel "Neue Ausgabe"
  Props: isOpen: boolean, onClose: () => void
  Inhalt: vorerst nur Text "Modal wird in 1f implementiert"
  Binde sie in die App-Shell ein: <AddTransactionModal isOpen={isAddModalOpen} onClose={...} />

## /setup: kein App-Shell-Layout
Die /setup-Seite hat keine Navigation (Sidebar/Bottom-Bar).
Sie ist ein eigenständiges zentriertes Layout ohne Wrapper.

## Routen-Struktur
/login          → LoginPage       (kein App-Shell-Wrapper)
/register       → RegisterPage    (kein App-Shell-Wrapper)
/setup          → SetupPage       (kein App-Shell-Wrapper, Platzhalter: "Haushalt einrichten")
/app/dashboard  → DashboardPage   (mit App-Shell, Platzhalter: "Dashboard")
/app/settlement → SettlementPage  (mit App-Shell, Platzhalter: "Ausgleich")
/app/settings   → SettingsPage    (mit App-Shell, Platzhalter: "Einstellungen")

## Route-Guards (vollständig)
Alle Guards werden beim Routenwechsel und beim ersten Laden geprüft.

Guard 1 – Nicht eingeloggt:
  Zugriff auf /app/* oder /setup → redirect /login

Guard 2 – Eingeloggt, kein Haushalt:
  Prüfung: SELECT COUNT(*) FROM household_members WHERE profile_id = auth.uid()
  Wenn 0 Einträge: Zugriff auf /app/* → redirect /setup
  Wenn 0 Einträge: /login oder /register nach Login → redirect /setup

Guard 3 – Eingeloggt, hat Haushalt:
  Zugriff auf /login oder /register → redirect /app/dashboard
  Zugriff auf /setup → redirect /app/dashboard

Baue noch keinen echten Seiteninhalt – nur Platzhalter-Texte.
Verändere Authentication-Logik nicht.
```
