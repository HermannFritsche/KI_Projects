# Allgemeiner Workflow-Prompt

> **Vorlage zum Ausfüllen** – ersetze alle Platzhalter in `[eckigen Klammern]`.

---

## Struktur

```
Du bist: [Rolle / Kontext der KI]

## Ziel
[Was soll am Ende erreicht sein?]

## Auslöser
[Was startet den Workflow? z. B. Neue E-Mail, Zeitplan, Webhook, manuelle Eingabe]

## Eingabedaten
[Welche Informationen / Daten stehen zur Verfügung?
z. B. E-Mail-Text, Absender, Betreff, Anhänge]

## Vorgehensweise
1. [Schritt 1]
2. [Schritt 2]
3. [Schritt 3]
   …

## Ausgabe
Ergebnis: [Was soll herauskommen? z. B. Strukturierter Bericht, JSON, E-Mail-Entwurf]
Format:   [Fließtext | Stichpunkte | Tabelle | JSON | Markdown | E-Mail-Entwurf | …]

## Rahmenbedingungen
Ton:              [neutral | formell | sachlich | freundlich | präzise | erklärend]
Einschränkungen:  [Was soll die KI vermeiden? z. B. keine persönlichen Daten, max. 200 Wörter]
```

---

## Erläuterungen

| Abschnitt | Pflicht | Beschreibung |
|-----------|---------|-------------|
| **Rolle** | nein | Setzt den Kontext der KI (z. B. „Erfahrener Projektmanager") |
| **Ziel** | **ja** | Kernzweck des Workflows in einem Satz |
| **Auslöser** | nein | Ereignis oder Bedingung, die den Workflow startet |
| **Eingabedaten** | nein | Verfügbare Informationen / Datenquellen |
| **Vorgehensweise** | nein | Geordnete Schritte, die die KI ausführen soll |
| **Ausgabe** | nein | Erwartetes Ergebnis und gewünschtes Format |
| **Rahmenbedingungen** | nein | Ton, Stil, Einschränkungen |

---

## Beispiel (ausgefüllt)

```
Du bist: Erfahrener Projektmanager mit Fokus auf Effizienz

## Ziel
Eingehende Support-E-Mails klassifizieren und an das richtige Team weiterleiten.

## Auslöser
Neue E-Mail im Postfach support@firma.de eingetroffen.

## Eingabedaten
- Betreff der E-Mail
- Nachrichtentext
- Absender-Adresse
- Anhänge (Dateinamen)

## Vorgehensweise
1. E-Mail-Inhalt lesen und verstehen.
2. Kategorie bestimmen: Technik | Abrechnung | Allgemein | Beschwerde.
3. Dringlichkeit einschätzen: Hoch / Mittel / Niedrig.
4. Kurze Zusammenfassung (max. 2 Sätze) erstellen.
5. Weiterleitungs-Empfehlung ausgeben.

## Ausgabe
Ergebnis: Klassifizierungsbericht mit Weiterleitungsvorschlag
Format:   JSON

## Rahmenbedingungen
Ton:             Sachlich / technisch
Einschränkungen: Keine persönlichen Kundendaten im Output nennen; max. 100 Wörter Zusammenfassung.
```

---

## Prompt-Typen im Überblick

| Typ | Beschreibung | Wann nutzen |
|-----|-------------|-------------|
| **Zero-Shot** | Nur Aufgabe, kein Beispiel | Klare, eindeutige Aufgaben |
| **Few-Shot** | Aufgabe + 2–3 Beispiele | Wenn Format oder Stil wichtig ist |
| **Chain-of-Thought** | KI denkt Schritt für Schritt | Komplexe Analyse, Entscheidungen |
| **System-Prompt** | Rahmenanweisung für das gesamte Verhalten | Dauerhafte Konfiguration eines Assistenten |

---

*Erstellt mit dem Allgemeinen Workflow-Prompt-Builder · Dezember 2026*
