# HaushaltsKasse – KI-5: AI-Monitoring (Logs + Dashboard)
Phase: **PROCESS + UI** | Reihenfolge: Nach KI-1 und KI-3 | Mode: Plan → Build

```
Füge AI-Logging zur App hinzu: neue Tabelle, Logging in Edge Functions,
und ein Monitoring-Dashboard in den Einstellungen.
Verändere keine bestehende Logik außer den Edge Functions ai-assistant und scan-receipt.

## ============================================================
## SCHRITT 1: DATENBANK – neue Tabelle ai_logs
## ============================================================

CREATE TABLE ai_logs (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  created_at timestamptz DEFAULT now(),
  household_id uuid REFERENCES households(id) ON DELETE SET NULL,
  feature text NOT NULL
    CHECK (feature IN ('assistant','receipt-scan')),
  model text NOT NULL,
  prompt_tokens integer,
  completion_tokens integer,
  total_tokens integer,
  cost_usd numeric(10,6),
  duration_ms integer,
  success boolean NOT NULL DEFAULT true,
  error_message text
);

-- RLS: nur Mitglieder des eigenen Haushalts dürfen Logs lesen
ALTER TABLE ai_logs ENABLE ROW LEVEL SECURITY;
CREATE POLICY "ai_logs_member_read" ON ai_logs FOR SELECT
  USING (household_id IN (SELECT get_my_household_ids()));

-- Kein INSERT/UPDATE/DELETE von außen (nur Service Role schreibt)
CREATE POLICY "ai_logs_no_client_write" ON ai_logs FOR INSERT
  WITH CHECK (false);

## ============================================================
## SCHRITT 2: LOGGING IN EDGE FUNCTIONS EINBAUEN
## ============================================================

## Ergänzung in supabase/functions/ai-assistant/index.ts

Füge DIREKT nach "const supabase = createClient(...)" hinzu:
  const startTime = Date.now()

Füge NACH dem erfolgreichen API-Call (nach "const answer = ...") hinzu:
  const usage = choices[0].usage ?? {}
  const RATE_INPUT  = 0.15   // $ pro 1M Tokens (gpt-4o-mini)
  const RATE_OUTPUT = 0.60
  const costUsd = ((usage.prompt_tokens ?? 0) * RATE_INPUT +
                   (usage.completion_tokens ?? 0) * RATE_OUTPUT) / 1_000_000

  // Fire-and-forget – blockiert nicht die Antwort
  supabase.from('ai_logs').insert({
    household_id,
    feature:           'assistant',
    model:             'gpt-4o-mini',
    prompt_tokens:     usage.prompt_tokens ?? null,
    completion_tokens: usage.completion_tokens ?? null,
    total_tokens:      usage.total_tokens ?? null,
    cost_usd:          costUsd,
    duration_ms:       Date.now() - startTime,
    success:           true
  })

Füge im catch/error-Block hinzu:
  supabase.from('ai_logs').insert({
    household_id,
    feature:       'assistant',
    model:         'gpt-4o-mini',
    duration_ms:   Date.now() - startTime,
    success:       false,
    error_message: 'OpenAI API Fehler'
  })

## Ergänzung in supabase/functions/scan-receipt/index.ts

Gleiche Logik, aber:
  feature: 'receipt-scan'
  model:   'gpt-4o'
  RATE_INPUT  = 2.50    // $ pro 1M Tokens (gpt-4o)
  RATE_OUTPUT = 10.00

## ============================================================
## SCHRITT 3: MONITORING-DASHBOARD IN /app/settings
## ============================================================

Füge in der /app/settings-Seite einen neuen dritten Bereich hinzu
(unter Budgets und Mitglieder, als eigene ShadCN Card):

## Daten laden beim Mount der Settings-Seite:

const [aiStats, setAiStats] = useState<{
  totalRequests: number
  successRate: number
  totalCostUsd: number
  avgDurationMs: number
  byFeature: Array<{ feature: string, count: number, cost: number }>
  last7Days: Array<{ date: string, count: number, cost: number }>
} | null>(null)

useEffect(() => {
  const loadAiStats = async () => {
    // Alle Logs der letzten 30 Tage
    const { data: logs } = await supabase
      .from('ai_logs')
      .select('*')
      .eq('household_id', currentHousehold.id)
      .gte('created_at', new Date(Date.now() - 30 * 86400000).toISOString())
      .order('created_at', { ascending: false })

    if (!logs?.length) { setAiStats(null); return }

    const successful = logs.filter(l => l.success)
    const totalCost  = logs.reduce((s, l) => s + (l.cost_usd ?? 0), 0)
    const avgMs      = logs.reduce((s, l) => s + (l.duration_ms ?? 0), 0) / logs.length

    // Nach Feature gruppieren
    const byFeature = ['assistant','receipt-scan'].map(f => ({
      feature: f,
      count: logs.filter(l => l.feature === f).length,
      cost:  logs.filter(l => l.feature === f).reduce((s,l) => s + (l.cost_usd ?? 0), 0)
    })).filter(f => f.count > 0)

    // Letzte 7 Tage (je Tag aggregiert)
    const last7Days = Array.from({ length: 7 }, (_, i) => {
      const d = new Date(); d.setDate(d.getDate() - (6 - i))
      const dateStr = d.toISOString().slice(0, 10)
      const dayLogs = logs.filter(l => l.created_at.startsWith(dateStr))
      return {
        date:  d.toLocaleDateString('de-DE', { weekday: 'short', day: 'numeric' }),
        count: dayLogs.length,
        cost:  dayLogs.reduce((s, l) => s + (l.cost_usd ?? 0), 0)
      }
    })

    setAiStats({
      totalRequests: logs.length,
      successRate:   (successful.length / logs.length) * 100,
      totalCostUsd:  totalCost,
      avgDurationMs: avgMs,
      byFeature,
      last7Days
    })
  }
  loadAiStats()
}, [currentHousehold.id])

## ============================================================
## SCHRITT 4: LAYOUT DES MONITORING-DASHBOARDS
## ============================================================

Neuer Bereich in /app/settings (als dritte ShadCN Card, mx-4 mt-4 mb-8):

Überschrift: "KI-Monitoring" (text-sm font-bold text-primary-DEFAULT)
Subtext: "Letzte 30 Tage" (text-xs text-muted mb-4)

Wenn aiStats = null:
  text-xs text-muted italic "Noch keine KI-Anfragen in diesem Haushalt."

Wenn aiStats vorhanden:

  ## Kennzahlen-Grid (grid grid-cols-2 gap-3 mb-5)

  Jede Kennzahl-Card (bg-surface border border-border-DEFAULT rounded-xl p-3):

    Card 1 – Anfragen gesamt:
      Label: text-xs text-muted "Anfragen gesamt"
      Wert:  text-xl font-black text-primary-DEFAULT
      Inhalt: aiStats.totalRequests

    Card 2 – Erfolgsrate:
      Label: text-xs text-muted "Erfolgsrate"
      Wert:  text-xl font-black (text-success wenn ≥95%, sonst text-warning)
      Inhalt: aiStats.successRate.toFixed(0) + " %"

    Card 3 – Kosten gesamt:
      Label: text-xs text-muted "Kosten (30 Tage)"
      Wert:  text-xl font-black text-primary-DEFAULT
      Inhalt: "$ " + aiStats.totalCostUsd.toFixed(4)
      Subtext: text-xs text-muted mt-1 "≈ " + (aiStats.totalCostUsd * 0.93).toFixed(4) + " €"

    Card 4 – Ø Antwortzeit:
      Label: text-xs text-muted "Ø Antwortzeit"
      Wert:  text-xl font-black text-primary-DEFAULT
      Inhalt: aiStats.avgDurationMs.toFixed(0) + " ms"

  ## Nach Feature aufgeteilt (mt-4 mb-4)

  Überschrift: text-xs font-bold text-muted uppercase tracking-wide mb-2 "Nach Funktion"
  Je Feature eine Zeile (flex items-center gap-3 mb-2):
    Feature-Badge:
      'assistant'    → bg-primary-light text-primary-DEFAULT rounded-full px-2 py-0.5 text-xs font-bold "Assistent"
      'receipt-scan' → bg-accent-light text-amber-800 rounded-full px-2 py-0.5 text-xs font-bold "Bon-Scan"
    Anfragen: text-xs text-muted "X Anfragen"
    Kosten:   text-xs text-muted ml-auto "$ X.XXXX"

  ## Mini-Balkendiagramm: Anfragen letzte 7 Tage (mt-4)

  Überschrift: text-xs font-bold text-muted uppercase tracking-wide mb-3 "Letzte 7 Tage"
  
  Implementierung als reines CSS/HTML-Balkendiagramm (kein Chart.js):
    Container (flex items-end gap-1 h-16):
      Je Tag (flex flex-col items-center gap-1 flex-1):
        Balken (bg-primary-DEFAULT rounded-t-sm w-full transition-all):
          Höhe: (count / maxCount * 100) + "%" (min 2px wenn count > 0, 0 wenn 0)
          Wenn count = 0: bg-border-DEFAULT
        Tag-Label (text-[9px] text-muted): z.B. "Mo 8"

  Darunter rechts: text-xs text-muted "Anfragen pro Tag"

  ## Letzten 5 Anfragen (mt-4)

  Überschrift: text-xs font-bold text-muted uppercase tracking-wide mb-2 "Letzte Anfragen"

  Query: SELECT * FROM ai_logs WHERE household_id=X ORDER BY created_at DESC LIMIT 5
  Je Eintrag (flex items-center gap-2 py-1.5 border-b border-border-DEFAULT text-xs):
    Status-Dot: w-2 h-2 rounded-full (bg-success wenn success, bg-danger wenn !success)
    Feature-Badge (wie oben, kompakt)
    Datum+Zeit: text-muted (TT.MM. HH:MM)
    Tokens: text-muted ml-auto (total_tokens + " Tokens")
    Kosten: text-muted ($ + cost_usd?.toFixed(5))
    Dauer: text-muted (duration_ms + " ms")

## Ergebnis
- Neue Tabelle ai_logs in Supabase
- Jede KI-Anfrage wird automatisch geloggt (Tokens, Kosten, Dauer, Erfolg)
- Monitoring-Dashboard in Einstellungen zeigt 30-Tage-Übersicht
- Kein anderer Code außer den zwei Edge Functions wurde verändert
```
