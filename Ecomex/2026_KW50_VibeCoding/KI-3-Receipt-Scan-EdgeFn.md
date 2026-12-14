# HaushaltsKasse – KI-3: Kassenbon-Scan Edge Function
Phase: **PROCESS** | Reihenfolge: Nach KI-1 | Mode: Plan → Build

```
Erstelle eine Supabase Edge Function für den Kassenbon-Scan.
Verändere keine bestehenden Seiten, kein Schema, kein Frontend.
Verwendet GPT-4o Vision (nicht gpt-4o-mini – Vision ist erforderlich).

## Datei: supabase/functions/scan-receipt/index.ts

import { serve } from "https://deno.land/std@0.168.0/http/server.ts"

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', {
      headers: {
        'Access-Control-Allow-Origin': '*',
        'Access-Control-Allow-Headers': 'authorization, content-type',
      }
    })
  }

  /* ============================================================
     SCHRITT 1: EINGABE EMPFANGEN
     ============================================================ */

  const { image_base64, mime_type } = await req.json()

  // Sicherheitsprüfung: nur Bilder erlaubt
  const allowedTypes = ['image/jpeg', 'image/png', 'image/webp', 'image/heic']
  if (!allowedTypes.includes(mime_type)) {
    return new Response(
      JSON.stringify({ error: 'Nur Bildformate erlaubt (JPEG, PNG, WebP).' }),
      { status: 400, headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' } }
    )
  }

  // Größenprüfung: max. 4 MB (GPT-4o Limit)
  const sizeBytes = (image_base64.length * 3) / 4
  if (sizeBytes > 4_000_000) {
    return new Response(
      JSON.stringify({ error: 'Bild zu groß. Bitte max. 4 MB.' }),
      { status: 400, headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' } }
    )
  }

  /* ============================================================
     SCHRITT 2: MODULARER PROMPT
     ============================================================ */

  // MODUL A: AUFGABE
  const MODULE_AUFGABE =
    `Du bist ein Kassenbons-Analyse-Assistent.
Deine einzige Aufgabe: Extrahiere strukturierte Daten aus einem Kassenbon-Foto.
Antworte IMMER NUR mit einem gültigen JSON-Objekt. Kein Text davor oder danach.`

  // MODUL B: FELDER (nur sicher erkennbare)
  const MODULE_FELDER =
    `## Zu extrahierende Felder

Extrahiere NUR diese 4 Felder:

1. total_amount (number | null)
   - Der Gesamtbetrag den der Kunde bezahlt hat
   - Suche nach: SUMME, GESAMT, TOTAL, ZU ZAHLEN, BETRAG, EUR
   - Nimm IMMER den höchsten ausgewiesenen Endbetrag
   - Format: Dezimalzahl mit Punkt (z.B. 42.50)
   - Bei mehreren Summen (Zwischensumme + Rabatt + Endsumme): nimm die letzte/größte
   - null wenn nicht erkennbar

2. date (string | null)
   - Das Kaufdatum auf dem Bon
   - Format der Ausgabe: YYYY-MM-DD (z.B. "2026-12-08")
   - Erkenne: TT.MM.JJJJ, TT/MM/JJ, TT-MM-JJJJ
   - null wenn nicht erkennbar

3. merchant_name (string | null)
   - Name des Geschäfts / Händlers
   - Steht meist ganz oben auf dem Bon (erste 1-3 Zeilen)
   - Beispiele: "REWE", "Lidl", "dm", "Edeka", "Kaufland", "Aldi"
   - Nur den Geschäftsnamen, keine Adresse oder Filialnummer
   - null wenn nicht erkennbar

4. category_suggestion (string)
   - Leite die Kategorie aus dem Händlernamen ab
   - Mapping-Regeln:
     * Supermarkt / Lebensmittelhandel → "Lebensmittel"
       (REWE, Lidl, Aldi, Edeka, Kaufland, Penny, Netto, Norma, Spar)
     * Drogerie / Apotheke → "Sonstiges"
       (dm, Rossmann, Müller, DocMorris)
     * Tankstelle / Autohandel → "Auto"
       (Shell, Aral, Esso, Total, BP, ADAC)
     * Restaurant / Café / Bäckerei → "Freizeit"
       (McDonald's, Subway, Starbucks, Backhaus)
     * Elektronik / Baumarkt → "Sonstiges"
       (MediaMarkt, Saturn, Bauhaus, OBI)
     * Versicherung / Bank → "Versicherung"
     * Strom / Gas / Wasser → "Strom"
     * Telekommunikation → "Internet"
     * Wenn unklar: "Sonstiges"
   - IMMER einen Wert angeben (kein null)`

  // MODUL C: AUSGABEFORMAT
  const MODULE_FORMAT =
    `## Ausgabeformat (strikt einhalten)

Antworte NUR mit diesem JSON – kein Markdown, keine Erklärung:

{
  "total_amount": 42.50,
  "date": "2026-12-08",
  "merchant_name": "REWE",
  "category_suggestion": "Lebensmittel"
}

Bei nicht erkennbaren Feldern (außer category_suggestion): Wert = null
Dezimaltrennzeichen: Punkt (nicht Komma)`

  // SYSTEM PROMPT: Module zusammensetzen
  const systemPrompt = [MODULE_AUFGABE, MODULE_FELDER, MODULE_FORMAT].join('\n\n---\n\n')

  /* ============================================================
     SCHRITT 3: GPT-4o VISION API AUFRUFEN
     ============================================================ */

  const openaiResponse = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${Deno.env.get('OPENAI_API_KEY')}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      model: 'gpt-4o',         // Vision-fähig (nicht gpt-4o-mini)
      temperature: 0,           // Deterministisch – kein Raten
      max_tokens: 150,          // JSON ist kurz
      response_format: { type: 'json_object' },  // Erzwingt gültiges JSON
      messages: [
        { role: 'system', content: systemPrompt },
        {
          role: 'user',
          content: [
            {
              type: 'image_url',
              image_url: {
                url: `data:${mime_type};base64,${image_base64}`,
                detail: 'high'  // Hohe Auflösung für kleine Bon-Schrift
              }
            },
            {
              type: 'text',
              text: 'Analysiere diesen Kassenbon und gib das JSON zurück.'
            }
          ]
        }
      ]
    })
  })

  if (!openaiResponse.ok) {
    const err = await openaiResponse.text()
    return new Response(
      JSON.stringify({ error: 'KI-Scan fehlgeschlagen. Bitte erneut versuchen.' }),
      { status: 500, headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' } }
    )
  }

  /* ============================================================
     SCHRITT 4: ANTWORT VALIDIEREN UND ZURÜCKGEBEN
     ============================================================ */

  const { choices } = await openaiResponse.json()
  let result

  try {
    result = JSON.parse(choices[0].message.content)
  } catch {
    return new Response(
      JSON.stringify({ error: 'Bon konnte nicht gelesen werden. Bitte erneut versuchen.' }),
      { status: 422, headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' } }
    )
  }

  // Felder validieren und bereinigen
  const cleanResult = {
    total_amount:        typeof result.total_amount === 'number' ? result.total_amount : null,
    date:                typeof result.date === 'string' && result.date.match(/^\d{4}-\d{2}-\d{2}$/)
                           ? result.date : null,
    merchant_name:       typeof result.merchant_name === 'string' ? result.merchant_name.trim() : null,
    category_suggestion: typeof result.category_suggestion === 'string'
                           ? result.category_suggestion : 'Sonstiges'
  }

  return new Response(
    JSON.stringify(cleanResult),
    { headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' } }
  )
})

## Umgebungsvariablen (Supabase Dashboard → Settings → Edge Functions)
OPENAI_API_KEY = sk-proj-...

## Edge Function deployen
npx supabase functions deploy scan-receipt --no-verify-jwt

## Ergebnis
Edge Function unter /functions/v1/scan-receipt erreichbar.
Akzeptiert: { image_base64: string, mime_type: string }
Gibt zurück: { total_amount, date, merchant_name, category_suggestion }
Kosten: ~0,003 $ pro Scan (GPT-4o mit Bild-Input)
```
