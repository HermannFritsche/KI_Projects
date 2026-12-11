# HaushaltsKasse – KI-4: Kassenbon-Scan UI
Phase: **UI** | Reihenfolge: Nach KI-3 | Mode: Plan → Build

```
Füge Kassenbon-Scan in das AddTransactionModal ein.
Verändere KEINE andere Logik, kein Schema, keine anderen Seiten.
Nur neue UI-Elemente und Scan-Logik im Modal.

## Neue Scan-Logik in AddTransactionModal.tsx

State ergänzen:
  const [scanLoading, setScanLoading] = useState(false)
  const [scanPreview, setScanPreview] = useState<string | null>(null)
  const [scanResult, setScanResult]   = useState<{
    total_amount: number | null
    date: string | null
    merchant_name: string | null
    category_suggestion: string | null
  } | null>(null)
  const fileInputRef = useRef<HTMLInputElement>(null)

Scan-Funktion:
  const handleReceiptScan = async (file: File) => {
    if (!file.type.startsWith('image/')) return

    // Vorschau anzeigen
    const reader = new FileReader()
    reader.onload = (e) => setScanPreview(e.target?.result as string)
    reader.readAsDataURL(file)

    // Bild zu Base64 konvertieren
    setScanLoading(true)
    setScanResult(null)
    const arrayBuffer = await file.arrayBuffer()
    const bytes = new Uint8Array(arrayBuffer)
    const base64 = btoa(String.fromCharCode(...bytes))

    try {
      const { data, error } = await supabase.functions.invoke('scan-receipt', {
        body: { image_base64: base64, mime_type: file.type }
      })

      if (error || !data) {
        alert('Bon konnte nicht gelesen werden. Bitte erneut versuchen.')
        return
      }

      setScanResult(data)

      // Felder automatisch befüllen wenn erkannt:
      if (data.total_amount !== null) {
        setAmount(data.total_amount.toFixed(2).replace('.', ','))
      }
      if (data.date !== null) {
        setDate(data.date)
      }
      if (data.merchant_name !== null) {
        setDescription(data.merchant_name)
      }
      if (data.category_suggestion) {
        // Kategorie-ID anhand des Namens finden und setzen
        const matched = categories.find(c => c.name === data.category_suggestion)
        if (matched) setCategoryId(matched.id)
      }
    } catch {
      alert('Scan fehlgeschlagen. Bitte versuche es erneut.')
    } finally {
      setScanLoading(false)
    }
  }

## Layout-Ergänzung im Modal

Füge ÜBER den bestehenden Feldern (als erstes Element nach dem Modal-Titel) ein:

<input
  ref={fileInputRef}
  type="file"
  accept="image/*"
  capture="environment"
  className="hidden"
  onChange={(e) => e.target.files?.[0] && handleReceiptScan(e.target.files[0])}
/>

Scan-Button-Leiste (flex gap-2 mb-5):

  Primärer Scan-Button:
    flex-1 flex items-center justify-center gap-2
    bg-primary-DEFAULT text-white rounded-xl py-2.5 font-bold text-sm
    hover:bg-primary-dark active:scale-95 transition-all
    onClick={() => fileInputRef.current?.click()}
    disabled wenn scanLoading
    Inhalt wenn NICHT loading:
      [Kamera-Icon SVG 18px] "Bon scannen"
    Inhalt wenn loading:
      [Spinner SVG animiert 18px] "Scanne..."

  Manuell-Button (wenn scanResult vorhanden):
    text-xs text-muted underline cursor-pointer
    onClick={() => { setScanResult(null); setScanPreview(null) }}
    Text: "manuell eingeben"

Wenn scanPreview vorhanden (Vorschau + Ergebnis-Bereich):

  Vorschau-Box (flex gap-3 mb-4 p-3 bg-primary-light rounded-xl border border-border-input):

    Bon-Thumbnail (flex-shrink-0):
      w-16 h-20 rounded-lg object-cover border border-border-input overflow-hidden
      <img src={scanPreview} alt="Kassenbon" className="w-full h-full object-cover" />

    Erkennungs-Ergebnis (flex-1):
      Wenn scanLoading:
        3 Platzhalter-Zeilen (bg-border-DEFAULT animate-pulse rounded h-3 mb-2)

      Wenn scanResult:
        Label (text-xs font-bold text-primary-DEFAULT mb-2): "KI hat erkannt:"
        Jedes erkannte Feld als Zeile (flex items-center gap-1.5 mb-1):
          Häkchen-Icon (w-3.5 h-3.5 text-success) wenn Feld nicht null
          Fragezeichen-Icon (w-3.5 h-3.5 text-muted) wenn Feld null
          Feldname + Wert (text-xs):
            "Betrag: X,XX €"   wenn total_amount nicht null, sonst "Betrag: nicht erkannt" (text-muted)
            "Datum: TT.MM.JJJJ" wenn date nicht null, sonst "Datum: nicht erkannt" (text-muted)
            "Händler: Name"    wenn merchant_name nicht null, sonst "Händler: nicht erkannt" (text-muted)
            "Kategorie: Name"  immer anzeigen (category_suggestion ist immer gesetzt)

        Hinweis-Text (text-xs text-muted mt-2 italic):
          "Bitte Felder prüfen und ggf. korrigieren."

Trennlinie (border-t border-border-DEFAULT my-4) nach Scan-Bereich

Darunter: die bestehenden Felder (Betrag, Beschreibung, Datum, Kategorie...)
diese sind jetzt bereits vorausgefüllt durch den Scan.

## Bestehende Felder – visuell hervorheben wenn durch Scan befüllt

Wenn ein Feld durch den Scan befüllt wurde (scanResult nicht null):
  Input erhält zusätzlich: border-success ring-1 ring-success ring-opacity-30
  Kleines Label daneben (text-xs text-success): "✓ automatisch erkannt"

## Ergebnis
"Bon scannen"-Button im Add-Modal.
Scan befüllt Betrag, Datum, Beschreibung und Kategorie automatisch.
Nutzer sieht Vorschau + KI-Ergebnis und kann alles manuell korrigieren.
Kein anderer Code wurde verändert.
```
