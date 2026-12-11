# HaushaltsKasse – KI-2: AI-Assistent Chat-UI
Phase: **UI** | Reihenfolge: Nach KI-1 | Mode: Plan → Build

```
Füge eine Chat-Oberfläche für den HaushaltsKasse-Assistenten hinzu.
Verändere KEINE bestehende Logik, kein Schema, keine anderen Seiten.
Nur Layout-Struktur, Styling und neue Komponenten.

## Neuer Tab in der Navigation
Füge einen 5. Tab hinzu:
  Mobile Bottom Bar:  🤖  "Assistent"  → /app/assistant
  Desktop Sidebar:    gleich, unten in der Nav-Liste

## Neue Route
/app/assistant → AssistantPage (mit App-Shell-Wrapper)

## AssistantPage.tsx – State

type Message = { role: 'user' | 'assistant', text: string, ts: Date }

const [messages, setMessages] = useState<Message[]>([{
  role: 'assistant',
  text: 'Hallo! Ich bin euer HaushaltsKasse-Assistent. ' +
        'Fragt mich z.B.: "Was haben wir diesen Monat am meisten ausgegeben?"',
  ts: new Date()
}])
const [input, setInput] = useState('')
const [loading, setLoading] = useState(false)
const bottomRef = useRef<HTMLDivElement>(null)

## Senden-Logik

const sendMessage = async () => {
  if (!input.trim() || loading) return
  const question = input.trim()
  setInput('')
  setMessages(prev => [...prev, { role: 'user', text: question, ts: new Date() }])
  setLoading(true)
  try {
    const { data, error } = await supabase.functions.invoke('ai-assistant', {
      body: { question, household_id: currentHousehold.id }
    })
    setMessages(prev => [...prev, {
      role: 'assistant',
      text: error ? 'Entschuldigung, ich konnte keine Antwort laden. Bitte versuche es erneut.' : data.answer,
      ts: new Date()
    }])
  } catch {
    setMessages(prev => [...prev, {
      role: 'assistant',
      text: 'Es ist ein Fehler aufgetreten. Bitte versuche es erneut.',
      ts: new Date()
    }])
  } finally {
    setLoading(false)
  }
}

useEffect(() => {
  bottomRef.current?.scrollIntoView({ behavior: 'smooth' })
}, [messages, loading])

## Schnellvorschläge (klickbare Chips)
Konstante außerhalb der Komponente:
const QUICK_SUGGESTIONS = [
  '📊 Monatsüberblick',
  '💡 Wo können wir sparen?',
  '📈 Vergleich zum Vormonat',
  '⚠️ Welche Budgets sind überschritten?',
  '➕ Ausgabe erfassen'
]

Zeige Chips nur wenn messages.length <= 1 (nur Willkommensnachricht).
Chip-Klick: setInput(text) + sofort sendMessage() aufrufen.

## Freitext-Ausgaben-Erkennung (im sendMessage-Flow, VOR dem API-Aufruf)

Erkenne einfache Ausgaben-Eingaben per Regex im Frontend:
const EXPENSE_REGEX = /^(.+?)\s+([\d]+(?:[.,]\d{1,2})?)\s*€?$/i

Beispiele die erkannt werden sollen:
  "Rewe 47,50"  →  Beschreibung: "Rewe", Betrag: 47.50
  "Tankstelle 60€"  →  Beschreibung: "Tankstelle", Betrag: 60.00
  "Pizza mit Anna 32,80"  →  Beschreibung: "Pizza mit Anna", Betrag: 32.80

Wenn EXPENSE_REGEX matched:
1. Zeige eine Bestätigungskarte (kein Bubble) direkt im Chat:
   bg-accent-DEFAULT/10 border border-accent-DEFAULT rounded-2xl p-3 mx-9
   Inhalt:
     Zeile 1: "💰 Ausgabe erkannt" (text-xs font-bold text-accent-DEFAULT)
     Zeile 2: Beschreibung (font-semibold text-sm) + Betrag fett (text-primary-DEFAULT)
     Zeile 3: Zwei Buttons nebeneinander (gap-2 mt-2):
       [✓ Jetzt erfassen]  →  bg-primary-DEFAULT text-white rounded-xl px-3 py-1.5 text-xs
       [✗ Abbrechen]       →  bg-white border border-border-input text-muted rounded-xl px-3 py-1.5 text-xs
2. "Jetzt erfassen" öffnet das AddTransactionModal mit vorausgefüllten Feldern:
     amount: erkannter Betrag
     description: erkannter Text
     date: heute (new Date().toISOString().slice(0, 10))
3. "Abbrechen" entfernt die Karte aus messages.
4. Wenn KEIN Match: normal an Edge Function senden.

## Layout der Seite

Outer-Container:
  flex flex-col
  height: 100vh minus Navigation-Höhe (56px mobile, 0px desktop mit sidebar)

## Header
bg-white border-b border-border-DEFAULT px-4 py-3 flex items-center gap-3 flex-shrink-0

  Avatar-Kreis 36px:
    bg-primary-DEFAULT rounded-full flex items-center justify-center
    text-white font-bold text-base

  Textblock:
    "HaushaltsKasse Assistent" (font-bold text-primary-DEFAULT text-sm)
    Status-Zeile (flex items-center gap-1.5 mt-0.5):
      Dot (w-2 h-2 rounded-full bg-success)
      "Online – powered by ChatGPT" (text-xs text-muted)

## Nachrichtenbereich
flex-1 overflow-y-auto px-4 py-4 flex flex-col gap-3 bg-surface

  Jede Nutzer-Nachricht (flex justify-end):
    Bubble:
      bg-primary-DEFAULT text-white
      rounded-2xl rounded-tr-sm
      px-4 py-2.5 max-w-[80%] text-sm leading-relaxed

  Jede Assistent-Nachricht (flex justify-start items-end gap-2):
    Avatar 28px:
      w-7 h-7 rounded-full bg-primary-light
      flex items-center justify-center
      text-primary-DEFAULT text-xs font-bold flex-shrink-0
      Inhalt: "🤖"
    Bubble:
      bg-white border border-border-DEFAULT
      rounded-2xl rounded-tl-sm
      px-4 py-2.5 max-w-[80%] text-sm leading-relaxed
      shadow-[0_1px_4px_rgba(139,21,88,0.06)]

  Loading-Indikator (wenn loading=true):
    Gleiche Struktur wie Assistent-Nachricht
    Bubble-Inhalt: 3 Punkte (je w-2 h-2 rounded-full bg-primary-DEFAULT)
    Animiert: animate-bounce mit delay 0ms, 150ms, 300ms

  Schnellvorschlag-Chips (wenn messages.length <= 1):
    Direkt nach der Willkommensnachricht
    flex flex-wrap gap-2 ml-9 (Einzug für Avatar-Ausrichtung)
    Jeder Chip:
      bg-white border border-border-input text-primary-DEFAULT
      rounded-full px-3 py-1.5 text-xs font-semibold cursor-pointer
      hover:bg-primary-light hover:border-primary-DEFAULT transition-colors

  <div ref={bottomRef} />

## Eingabebereich
bg-white border-t border-border-DEFAULT px-4 py-3 flex items-end gap-2 flex-shrink-0

  Textarea:
    flex-1
    rounded-xl border-[1.5px] border-border-input bg-surface
    px-3 py-2 text-sm resize-none
    min-h-[40px] max-h-[120px] rows={1}
    focus:border-primary-DEFAULT focus:ring-2 focus:ring-primary-light outline-none
    placeholder="Frage stellen oder Ausgabe tippen, z.B. »Rewe 47,50«"
    onKeyDown: Enter ohne Shift → sendMessage(), Shift+Enter → Zeilenumbruch
    disabled wenn loading=true

  Senden-Button:
    w-10 h-10 rounded-xl flex-shrink-0
    bg-primary-DEFAULT text-white
    flex items-center justify-center
    hover:bg-primary-dark active:scale-95 transition-all
    disabled wenn input.trim() leer ODER loading=true
    disabled: opacity-40 cursor-not-allowed
    Icon: Pfeil nach oben SVG 18px

## Benötigter Props-Zugriff
Die AssistantPage benötigt Zugriff auf onOpenAddModal (bereits in App-Shell vorhanden).
Übergabe: <AssistantPage onOpenAddModal={() => setIsAddModalOpen(true)} />
Das Modal wird mit prefill-Daten geöffnet:
  setModalPrefill({ amount, description, date })
  setIsAddModalOpen(true)

## Ergebnis
Vollständige Chat-Seite mit KI-Assistent.
Navigation hat jetzt 5 Tabs.
Freitext-Ausgaben werden per Regex erkannt und direkt ins AddTransactionModal übergeben.
Allgemeine (sicherheitsunkritische) Fragen werden vom Assistenten beantwortet.
Kein anderer Code wurde verändert.
```
