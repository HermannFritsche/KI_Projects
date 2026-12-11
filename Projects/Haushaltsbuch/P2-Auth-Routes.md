# HaushaltsKasse – P2: Auth + Routes + Guards
Phase: **PROCESS** | Reihenfolge: Nach P1 | Mode: Plan → Build

```
Füge Authentication, Routing und Route Guards hinzu.
Kein Styling. Alle UI-Elemente als unstyled HTML (keine Tailwind-Klassen außer
Layout-Grundlagen wie flex, grid, w-full).
Verändere das Datenbankschema nicht.

## Supabase Auth – internes E-Mail-Konzept
Die E-Mail wird dem Nutzer NIEMALS angezeigt.
Generierung: const internalEmail = crypto.randomUUID() + "@haushalts-app.internal"
Diese wird als internal_email in profiles gespeichert und für den Login verwendet.

## Modal-State in App-Shell
Erstelle in der App-Shell-Komponente (AppShell.tsx):
  const [isAddModalOpen, setIsAddModalOpen] = useState(false)
Übergib als Props:
  - Navigation: onAddClick={() => setIsAddModalOpen(true)}
  - Dashboard: onAddClick, isAddModalOpen, onAddModalClose
  - AddTransactionModal: isOpen={isAddModalOpen}, onClose, onSaved

## Routen-Struktur
Erstelle diese Seiten als leere Komponenten mit Platzhaltertext:
  /login          → <p>Login</p>
  /register       → <p>Registrierung</p>
  /setup          → <p>Haushalt einrichten</p>  (kein App-Shell-Wrapper)
  /app/dashboard  → <p>Dashboard</p>            (mit App-Shell-Wrapper)
  /app/settlement → <p>Ausgleich</p>            (mit App-Shell-Wrapper)
  /app/settings   → <p>Einstellungen</p>        (mit App-Shell-Wrapper)

## App-Shell (AppShell.tsx)
Wrapper für /app/* Seiten. Enthält:
- Platzhalter-Navigation (4 Links: Übersicht | Ausgabe | Ausgleich | Einstellungen)
- Platzhalter AddTransactionModal-Komponente (leerer Dialog)
- Modal-State (isAddModalOpen, setIsAddModalOpen)
- Kein Styling

## Route Guards (vollständig)
Guard 1 – Nicht eingeloggt + /app/* oder /setup → /login
Guard 2 – Eingeloggt + kein Haushalt + /app/* → /setup
Guard 2b– Eingeloggt + kein Haushalt + /login oder /register → /setup
Guard 3 – Eingeloggt + hat Haushalt + /login, /register, /setup → /app/dashboard
Prüfung "hat Haushalt": SELECT COUNT(*) FROM household_members WHERE profile_id = auth.uid()

## Login-Logik (/login)
1. SELECT internal_email FROM profiles WHERE username = eingegebener_username
2. supabase.auth.signInWithPassword({ email: internal_email, password })
3. Fehler: Toast/Alert "Falscher Benutzername oder Passwort" (unstyled)
4. Erfolg: React Router navigate('/app/dashboard')

## Registrierungs-Logik (/register)
1. Clientseitige Validierung (username: 3–20 Zeichen a-z0-9-, passwort min. 8 Zeichen)
2. SELECT id FROM profiles WHERE username = eingabe (Duplikat-Prüfung)
3. const internalEmail = crypto.randomUUID() + "@haushalts-app.internal"
4. avatar_color zufällig aus: ['#8B1558','#F5A500','#C41E7A','#E8890A','#6E0F45','#FFB833']
5. supabase.auth.signUp({ email: internalEmail, password })
6. INSERT profiles { id: user.id, username, display_name, avatar_color, internal_email }
7. navigate('/app/dashboard') (Guard leitet zu /setup weiter wenn kein Haushalt)

## Session
localStorage (Supabase Standard). Beim App-Start: Session prüfen → Guards steuern.

## Ergebnis
Alle Routen navigierbar. Guards funktionieren. Login/Register-Logik implementiert.
Platzhalter-Texte auf allen Seiten. Kein Styling.
```
