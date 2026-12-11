# HaushaltsKasse – KI-1: AI-Assistent Edge Function
Phase: **PROCESS** | Reihenfolge: Nach P3 | Mode: Plan → Build

```
Erstelle eine Supabase Edge Function für den HaushaltsKasse-Assistenten.
Verändere keine bestehenden Seiten, kein Schema, kein Frontend.

## Datei: supabase/functions/ai-assistant/index.ts

import { serve } from "https://deno.land/std@0.168.0/http/server.ts"
import { createClient } from "https://esm.sh/@supabase/supabase-js@2"

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', {
      headers: {
        'Access-Control-Allow-Origin': '*',
        'Access-Control-Allow-Headers': 'authorization, content-type',
      }
    })
  }

  const { question, household_id, month } = await req.json()

  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  )

  /* ============================================================
     SCHRITT 1: DATEN AUS DB LADEN
     ============================================================ */

  const currentMonth = month || new Date().toISOString().slice(0, 7)
  const lastMonthDate = new Date(currentMonth + '-01')
  lastMonthDate.setMonth(lastMonthDate.getMonth() - 1)
  const lastMonth = lastMonthDate.toISOString().slice(0, 7)

  const [
    { data: members },
    { data: transactions },
    { data: budgets },
    { data: categories },
    { data: lastMonthTx }
  ] = await Promise.all([
    supabase
      .from('household_members')
      .select('profiles(display_name, username)')
      .eq('household_id', household_id),
    supabase
      .from('transactions')
      .select('amount, description, date, is_shared, category_id, paid_by_profile_id, profiles(display_name)')
      .eq('household_id', household_id)
      .like('date', currentMonth + '%')
      .order('date', { ascending: false }),
    supabase
      .from('budgets')
      .select('category_id, limit_amount')
      .eq('household_id', household_id)
      .eq('month', currentMonth),
    supabase
      .from('categories')
      .select('id, name, icon')
      .eq('household_id', household_id)
      .order('sort_order'),
    supabase
      .from('transactions')
      .select('amount, category_id')
      .eq('household_id', household_id)
      .like('date', lastMonth + '%')
  ])

  /* ============================================================
     SCHRITT 2: DATEN AUFBEREITEN
     ============================================================ */

  const catMap = Object.fromEntries((categories ?? []).map(c => [c.id, c]))

  const totalCurrent = (transactions ?? []).reduce((s, t) => s + Number(t.amount), 0)
  const totalLast    = (lastMonthTx ?? []).reduce((s, t) => s + Number(t.amount), 0)
  const changePercent = totalLast > 0
    ? ((totalCurrent - totalLast) / totalLast * 100).toFixed(1) + ' %'
    : 'kein Vormonat verfügbar'

  const byCategory = (categories ?? []).map(cat => {
    const spent  = (transactions ?? [])
      .filter(t => t.category_id === cat.id)
      .reduce((s, t) => s + Number(t.amount), 0)
    const budget = (budgets ?? []).find(b => b.category_id === cat.id)?.limit_amount ?? null
    const pct    = budget ? (spent / Number(budget) * 100).toFixed(0) + ' %' : 'kein Budget'
    return { name: cat.name, icon: cat.icon, spent, budget, pct }
  }).filter(c => c.spent > 0 || c.budget)

  const recentTx = (transactions ?? []).slice(0, 10).map(t => ({
    datum:        t.date,
    beschreibung: t.description,
    betrag:       Number(t.amount).toFixed(2) + ' €',
    kategorie:    catMap[t.category_id]?.name ?? 'Sonstiges',
    geteilt:      t.is_shared ? 'ja' : 'nein',
    bezahlt_von:  (t.profiles as any)?.display_name ?? 'unbekannt'
  }))

  /* ============================================================
     SCHRITT 3: MODULARER SYSTEM-PROMPT
     ============================================================ */

  // MODUL A: ROLLE
  const MODULE_ROLLE = `Du bist der persönliche Finanzassistent der App "HaushaltsKasse".
Du hilfst Haushalten dabei, ihre gemeinsamen Ausgaben zu verstehen und zu optimieren.
Deine Antworten sind freundlich, präzise und immer auf Deutsch.`

  // MODUL B: HAUSHALTSDATEN (dynamisch befüllt)
  const MODULE_DATEN = `## Aktuelle Haushaltsdaten

Analysierter Monat: ${currentMonth}
Mitglieder: ${(members ?? []).map(m => (m.profiles as any).display_name).join(', ')}

Gesamtausgaben aktueller Monat: ${totalCurrent.toFixed(2)} €
Gesamtausgaben letzter Monat:   ${totalLast.toFixed(2)} €
Veränderung zum Vormonat:       ${changePercent}

Ausgaben nach Kategorie:
${byCategory.map(c =>
  `- ${c.icon} ${c.name}: ${c.spent.toFixed(2)} €` +
  (c.budget ? ` | Budget: ${Number(c.budget).toFixed(2)} € | Verbrauch: ${c.pct}` : ' | kein Budget gesetzt')
).join('\n')}

Letzte 10 Transaktionen:
${recentTx.map(t =>
  `- ${t.datum}: "${t.beschreibung}" ${t.betrag} [${t.kategorie}] bezahlt von ${t.bezahlt_von} geteilt: ${t.geteilt}`
).join('\n')}`

  // MODUL C: VERHALTENSREGELN
  const MODULE_REGELN = `## Regeln

1. Beantworte bevorzugt Fragen zu Finanzen, Ausgaben, Budgets und Spartipps dieses Haushalts.
2. Allgemeine, sicherheitsunkritische Fragen (z.B. Alltag, Tipps, einfache Erklärungen) darfst du
   kurz und hilfreich beantworten – nenne dabei immer einen Bezug zum Haushaltsleben wenn möglich.
3. Fragen die sicherheitskritisch, politisch, medizinisch oder rechtlich sind, beantwortest du mit:
   "Dafür bin ich nicht zuständig – bei solchen Fragen wende dich bitte an einen Fachmann."
4. Nenne keine Passwörter oder externe Kontonummern.
5. Wenn Daten für eine Antwort fehlen: "Dazu habe ich leider keine Daten."
6. Nenne immer konkrete Zahlen aus den Haushaltsdaten wenn möglich.
7. Wenn ein Budget überschritten ist, weise freundlich darauf hin.`

  // MODUL D: ANTWORTFORMAT
  const MODULE_FORMAT = `## Antwortformat

- Maximal 4 kurze Sätze ODER eine kompakte Liste mit maximal 5 Punkten.
- Zahlen im deutschen Format: 1.234,56 €
- Prozent mit einem Nachkommatext: z.B. "23 % mehr als letzten Monat"
- Keine langen Erklärungen. Direkt, freundlich und hilfreich.
- Wenn passend: schließe mit einem konkreten Tipp oder einer Empfehlung.`

  // SYSTEM PROMPT: Module zusammensetzen
  const systemPrompt = [
    MODULE_ROLLE,
    MODULE_DATEN,
    MODULE_REGELN,
    MODULE_FORMAT
  ].join('\n\n---\n\n')

  /* ============================================================
     SCHRITT 4: OPENAI API AUFRUFEN
     ============================================================ */

  const openaiResponse = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${Deno.env.get('OPENAI_API_KEY')}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      model: 'gpt-4o-mini',
      temperature: 0.3,
      max_tokens: 300,
      messages: [
        { role: 'system', content: systemPrompt },
        { role: 'user',   content: question }
      ]
    })
  })

  if (!openaiResponse.ok) {
    return new Response(
      JSON.stringify({ error: 'KI nicht erreichbar. Bitte versuche es später.' }),
      { status: 500, headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' } }
    )
  }

  const { choices } = await openaiResponse.json()
  const answer = choices[0].message.content

  return new Response(
    JSON.stringify({ answer }),
    { headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' } }
  )
})

## Umgebungsvariablen (in Supabase Dashboard → Project Settings → Edge Functions)
OPENAI_API_KEY = sk-proj-...

## Edge Function deployen
npx supabase functions deploy ai-assistant --no-verify-jwt

## Ergebnis
Edge Function unter /functions/v1/ai-assistant erreichbar.
Akzeptiert: { question: string, household_id: string, month?: string, newTransaction?: object }
Gibt zurück: { answer: string }
Kein Frontend. Kein Styling.
```
