# HaushaltsKasse – Teilprompt 1b: Authentication
Reihenfolge: **Nach 1a**
Änderungen v5: Farbwerte auf MatchLife-Palette aktualisiert

```
Füge Login und Registrierung hinzu. Verändere das Datenbankschema nicht.

## WICHTIG: Supabase-Konfiguration vor dem Build
Deaktiviere E-Mail-Bestätigung in Supabase:
  Dashboard → Authentication → Providers → Email → "Confirm email" → OFF
Ohne diese Einstellung schlägt jede Registrierung fehl,
da die interne E-Mail nicht existiert.

## Konzept
Supabase Auth läuft intern mit E-Mail+Passwort.
Die E-Mail wird NIEMALS dem Nutzer angezeigt.
Generiere: const internalEmail = crypto.randomUUID() + "@haushalts-app.internal"

## Login (/login)
Layout: weiße Card, zentriert, max-width 400px, padding 2rem
Inhalt von oben nach unten:
  1. H1 zweifarbig: <span>"Haushalt"</span> in #8B1558, <span>"Kasse"</span> in #F5A500 (beide font-weight 900)
  2. Input "Benutzername" (type=text, placeholder="benutzername")
  3. Input "Passwort" (type=password, placeholder="••••••••")
  4. Button "Anmelden" (volle Breite, bg: #8B1558, text: weiß, border-radius: 12px, font-weight: 700)
  5. Text "Noch kein Konto?" + Link "Jetzt registrieren" → /register
Kein "Passwort vergessen"-Link (nicht in Phase 1).

Login-Logik:
1. Hole internal_email aus profiles WHERE username = eingegebener_username
2. supabase.auth.signInWithPassword({ email: internal_email, password })
3. Fehler (nicht gefunden oder Auth-Fehler):
   Toast "Falscher Benutzername oder Passwort" für 4 Sekunden
   (bewusst keine Unterscheidung ob Username oder Passwort falsch)
4. Erfolg: weiterleiten zu /app/dashboard
   (Der Route-Guard in 1c entscheidet dann ob /setup nötig ist)

## Registrierung (/register)
Felder in dieser Reihenfolge:
  1. Input "Benutzername"
     Validierung: 3–20 Zeichen, nur a-z, 0-9, Bindestrich
     Inline-Fehler: "Nur Kleinbuchstaben, Zahlen und Bindestriche erlaubt"
  2. Input "Anzeigename"
     Validierung: 1–30 Zeichen, beliebig
  3. Input "Passwort" (type=password, min. 8 Zeichen)
     Inline-Fehler: "Mindestens 8 Zeichen erforderlich"
  4. Input "Passwort bestätigen" (type=password)
     Inline-Fehler: "Passwörter stimmen nicht überein"
  5. Button "Konto erstellen" (volle Breite, bg: #8B1558, text: weiß, border-radius: 12px, font-weight: 700)
  6. Link "Zurück zum Login" → /login

Registrierungs-Logik (exakte Reihenfolge):
1. Clientseitige Validierung aller Felder (Fehler inline unter dem Feld)
2. Prüfe username-Duplikat: SELECT id FROM profiles WHERE username = eingabe
   → Duplikat: Fehler "Dieser Benutzername ist bereits vergeben"
3. const internalEmail = crypto.randomUUID() + "@haushalts-app.internal"
4. avatar_color zufällig aus: ['#ef4444','#f97316','#eab308','#22c55e','#3b82f6','#8b5cf6']
5. const { data, error } = await supabase.auth.signUp({ email: internalEmail, password })
6. Wenn error: Toast "Registrierung fehlgeschlagen. Bitte erneut versuchen." 4 Sekunden, abbrechen
7. INSERT profiles { id: data.user.id, username, display_name, avatar_color, internal_email }
   → Wenn INSERT fehlschlägt (z.B. Username zwischenzeitlich vergeben):
      Toast "Benutzername nicht mehr verfügbar. Bitte wähle einen anderen." 4 Sekunden
      (Der Auth-User bleibt orphaned – in Phase 1 akzeptiert)
8. Bei Erfolg: weiterleiten zu /app/dashboard
   (Der Route-Guard in 1c leitet zu /setup weiter, da noch kein Haushalt vorhanden)

## Session
- localStorage (Supabase Standard-Verhalten beibehalten)
- Beim Laden der App: Session vorhanden → /app/dashboard, sonst → /login
  (Route-Guard in 1c übernimmt dann die weitere Steuerung)

Verändere keine Datenbankstruktur.
```
