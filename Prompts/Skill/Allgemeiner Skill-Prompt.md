# Allgemeiner Skill-Prompt

> **Vorlage für wiederverwendbare KI-Fähigkeiten (Skills)** – ersetze alle Platzhalter in `[eckigen Klammern]`.
> Ein Skill ist eine fokussierte, auf Abruf aktivierbare Fähigkeit mit klarer Eingabe-/Ausgabestruktur.

---

## Was ist ein Skill?

| Merkmal | Beschreibung |
|---------|-------------|
| **Fokus** | Löst genau eine klar abgegrenzte Aufgabe |
| **Wiederverwendbarkeit** | Jederzeit mit gleicher Qualität abrufbar |
| **Trigger** | Wird durch Schlüsselwort, Slash-Befehl oder Kontext aktiviert |
| **Eingabe/Ausgabe** | Festes Schema – reproduzierbare Ergebnisse |
| **Abgrenzung** | Klare Definition, was der Skill *nicht* macht |

---

## Vorlage (zum Ausfüllen)

```
# Skill: [Skill-Name *]
Kategorie: [Textverarbeitung | Datenanalyse | Kommunikation | Recherche | …]
Beschreibung: [Ein Satz: wann wird dieser Skill eingesetzt?]
Slug: /[skill-name-als-slug]

## Trigger
Aktivierung: [Slash-Befehl | Schlüsselwort | Datei-Upload | Webhook | Manuell | Kontextuell]
Schlüsselwörter: [Komma-getrennte Trigger-Begriffe]

## Eingabe
Typ: [Freitext | Strukturierter Text | Datei | URL | Code | Tabelle | JSON | Bild | Kombiniert]
Pflicht: [Ja – Skill fragt nach, wenn fehlend | Nein | Optional]
Beschreibung: [Was genau wird als Eingabe erwartet?]

## Verarbeitungsschritte
1. [Schritt 1: Was passiert intern als erstes?]
2. [Schritt 2]
3. [Schritt 3: Ergebnis ausgeben]
   …

## Ausgabe
Format: [Stichpunkte | Fließtext | Tabelle | JSON | Markdown | Code-Block | …]
Länge:  [Sehr kurz | Kompakt | Mittel | Ausführlich | An Eingabe anpassen]

Beispiel:
[Konkrete Beispielausgabe einfügen – verbessert Konsistenz erheblich]

## Qualität & Grenzen
Qualitätskriterien: [Woran erkennt man eine gute Ausgabe?]
Nicht im Scope:    [Was dieser Skill explizit nicht macht]
Bei ungültiger Eingabe: [Fehlermeldung | Bestmöglich verarbeiten | Abbrechen | Nachfragen]
```

---

## Erläuterungen

| Abschnitt | Pflicht | Beschreibung |
|-----------|---------|-------------|
| **Skill-Name** | **ja** | Kurz, eindeutig, aktionsorientiert |
| **Kategorie** | nein | Thematische Einordnung |
| **Beschreibung** | empfohlen | 1 Satz – wird als Trigger-Erkennung genutzt |
| **Slug** | empfohlen | Kebab-case, für Slash-Befehle (`/email-zusammenfassen`) |
| **Trigger** | empfohlen | Wie und womit wird der Skill aktiviert? |
| **Eingabe** | empfohlen | Typ, Pflicht, genaue Erwartung |
| **Verarbeitungsschritte** | empfohlen | Transparenz über interne Logik |
| **Ausgabe** | **ja** | Format, Länge und Beispiel |
| **Qualität & Grenzen** | empfohlen | Qualitätssicherung und Abgrenzung |

---

## Trigger-Typen im Überblick

| Typ | Beispiel | Typischer Einsatz |
|-----|---------|------------------|
| **Slash-Befehl** | `/zusammenfassen` | Claude-Plugins, Slack, Discord |
| **Schlüsselwort** | „fasse zusammen", „TL;DR" | Allgemeine Assistenten |
| **Datei-Upload** | PDF hochgeladen | Dokumenten-Skills |
| **Webhook / API** | POST-Request | Automatisierte Pipelines |
| **Manuell** | Skill namentlich aufrufen | Entwicklung & Tests |
| **Kontextuell** | KI erkennt Bedarf selbst | Fortgeschrittene Agenten |

---

## Beispiel 1: E-Mail-Zusammenfassungs-Skill

```
# Skill: E-Mail zusammenfassen
Kategorie: Kommunikation
Beschreibung: Fasst eine E-Mail in maximal 3 Stichpunkten zusammen.
Slug: /email-zusammenfassen

## Trigger
Aktivierung: Schlüsselwort, Slash-Befehl
Schlüsselwörter: fasse zusammen, Zusammenfassung, TL;DR, kürze ab, worum geht es

## Eingabe
Typ: Strukturierter Text (E-Mail)
Pflicht: Ja – Skill fragt nach, wenn fehlend
Beschreibung: Vollständiger E-Mail-Text inkl. Betreff und Absender.

## Verarbeitungsschritte
1. E-Mail vollständig lesen und Kontext erfassen.
2. Betreff, Kernanliegen und geforderte Aktion identifizieren.
3. Ergebnis als 3 Stichpunkte ausgeben: Betreff, Kern, Aktion.

## Ausgabe
Format: Stichpunkte (Bullet Points)
Länge:  Sehr kurz (max. 3 Punkte)

Beispiel:
• Betreff: Projektstatus KW 50
• Kern: Verzögerung in Phase 2 um 1 Woche
• Aktion: Review-Meeting bis Freitag einberufen

## Qualität & Grenzen
Qualitätskriterien: Vollständig, keine Meinungen, keine Halluzinationen, max. 3 Punkte.
Nicht im Scope: Kein Verfassen von Antworten, keine Bewertung, kein Übersetzen.
Bei ungültiger Eingabe: Fehlermeldung ausgeben und E-Mail-Text erneut anfordern.
```

---

## Beispiel 2: Code-Review-Skill

```
# Skill: Code reviewen
Kategorie: Code & Entwicklung
Beschreibung: Analysiert Code auf Fehler, Sicherheit und Stil.
Slug: /code-review

## Trigger
Aktivierung: Slash-Befehl, Datei-Upload, Schlüsselwort
Schlüsselwörter: review, prüfe den Code, code review, was ist falsch

## Eingabe
Typ: Code
Pflicht: Ja – Skill fragt nach, wenn fehlend
Beschreibung: Code-Snippet oder Datei in beliebiger Programmiersprache.
              Optional: Kontext (Ziel des Codes, erkanntes Problem).

## Verarbeitungsschritte
1. Sprache und Kontext des Codes erkennen.
2. Syntaxfehler und Logikfehler identifizieren.
3. Sicherheitsrisiken prüfen (Injections, ungeschützte Eingaben).
4. Lesbarkeit und Stil bewerten.
5. Konkrete Verbesserungsvorschläge mit Codebeispielen ausgeben.

## Ausgabe
Format: Markdown mit Code-Blöcken
Länge:  Mittel – je Kategorie (Fehler / Sicherheit / Stil) max. 3 Punkte

Beispiel:
### Fehler
- Zeile 12: `undefined variable x` – vor Verwendung deklarieren

### Sicherheit
- Zeile 34: SQL-String nicht escaped → SQL-Injection möglich
  ```python
  # Statt: query = f"SELECT * FROM users WHERE id={user_id}"
  # Besser: query = "SELECT * FROM users WHERE id=?", (user_id,)
  ```

### Stil
- Funktionsname `doStuff()` nicht aussagekräftig → umbenennen

## Qualität & Grenzen
Qualitätskriterien: Jeder Fund belegt mit Zeilennummer und Korrekturvorschlag.
Nicht im Scope: Kein komplettes Neuschreiben, keine Erklärung der Programmiersprache.
Bei ungültiger Eingabe: Bestmöglich verarbeiten und Einschränkung benennen.
```

---

## Beispiel 3: Datenvalidierungs-Skill

```
# Skill: Daten validieren
Kategorie: Datenanalyse
Beschreibung: Prüft Tabellen oder JSON auf Vollständigkeit, Format und Plausibilität.
Slug: /daten-validieren

## Trigger
Aktivierung: Datei-Upload, Schlüsselwort, Webhook
Schlüsselwörter: validiere, prüfe Daten, Datenqualität, check data

## Eingabe
Typ: Tabelle / CSV oder JSON
Pflicht: Ja – Skill fragt nach, wenn fehlend
Beschreibung: Datei oder eingefügter Datensatz.
              Optional: Erwartetes Schema oder Validierungsregeln.

## Verarbeitungsschritte
1. Datenstruktur und Format erkennen.
2. Fehlende Pflichtfelder identifizieren.
3. Formatfehler je Spalte prüfen (Datum, Zahlen, E-Mail …).
4. Plausibilitätsprüfung (z. B. negative Alter, Zukunftsdaten).
5. Validierungsbericht mit Fehleranzahl und -orten ausgeben.

## Ausgabe
Format: Tabelle + Zusammenfassung
Länge:  An Datenmenge anpassen

Beispiel:
| Zeile | Feld        | Fehler                        |
|-------|-------------|-------------------------------|
| 3     | email       | Kein gültiges E-Mail-Format   |
| 7     | birthdate   | Datum liegt in der Zukunft    |
| 12    | phone       | Leer (Pflichtfeld)            |

Zusammenfassung: 3 Fehler in 100 Datensätzen (3 %).

## Qualität & Grenzen
Qualitätskriterien: Jeder Fehler mit Zeile, Feld und Beschreibung dokumentiert.
Nicht im Scope: Keine automatische Korrektur der Daten.
Bei ungültiger Eingabe: Fehlermeldung ausgeben und Datei erneut anfordern.
```

---

## Vergleich der vier Prompt-Typen

| | Workflow | Assistent | Agent | **Skill** |
|--|---------|-----------|-------|-----------|
| **Fokus** | Prozessablauf | Konversation | Autonomes Ziel | Einzelne Fähigkeit |
| **Aufruf** | Trigger/Plan | Jede Anfrage | Ziel-gesteuert | Schlüsselwort/Befehl |
| **Wiederholung** | Feste Schritte | Pro Anfrage | Schleife bis DoD | Einmalig pro Aufruf |
| **Ausgabe** | Workflow-Ergebnis | Antwort | Final Answer | Strukturiertes Ergebnis |
| **Typisch für** | n8n, Copilot | Chatbot, FAQ | Recherche, Pipelines | Plugin, Slash-Befehl |

---

## Checkliste vor dem Einsatz

- [ ] Skill-Name kurz und aktionsorientiert?
- [ ] Trigger klar definiert (Schlüsselwörter, Slash-Befehl)?
- [ ] Eingabe-Typ und Pflicht-Status festgelegt?
- [ ] Verarbeitungsschritte logisch geordnet?
- [ ] Ausgabeformat und -länge definiert?
- [ ] Beispielausgabe vorhanden?
- [ ] Abgrenzung (was der Skill nicht macht) klar?
- [ ] Fallback bei ungültiger Eingabe definiert?
- [ ] Mit 3–5 Testfällen geprüft?

---

*Erstellt mit dem Allgemeinen Skill-Prompt-Builder · Dezember 2026*
