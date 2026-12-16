# Session-Zusammenfassung: OAuth 2.0 Tutorial
**Datum:** 15.–16. Dezember 2026  
**Autor:** Hermann Fritsche  
**Tool:** Claude (Sonnet 4.6) · KI-Tutorial-Reihe

---

## 1. Ziel der Session

Erstellung eines vollständigen, druckfertigen **OAuth 2.0 Tutorials als PDF** im
Formatierungsstil der `Tutorial_Vorlage.py` („Hinweise"-Layout):  
- schwarzer Fließtext, Schriftgröße 10 pt in Grafiken  
- Überschriften und Absätze auf einer Seite  
- Grafiken < A4-Breite  
- kein volles Deckblatt  

---

## 2. Verwendete Prompts (Chronologie)

| # | Prompt (sinngemäß) | Ergebnis |
|---|---|---|
| 1 | `@Tutorial_Vorlage.py Du bist Authentifizierungsspezialist. Erstelle ein detailliertes tutorial mit Beispiel über OAuth. Zeige mir die nötigen Einrichtungsschritte detailliert für managed und custom. nutze vorlage pdf` | Vollständiges OAuth-Tutorial-PDF (6 Kapitel, 426 KB) |
| 2 | `Prüfe und überarbeite Blockgrafiken` | Drei überarbeitete Grafiken (v2) + aktualisiertes PDF |
| 3 | `generiere pdf – Fasse den Chat, Prompts und Artefakte zum download zusammen. Erstelle strukturiertes md-file.` | Diese Datei + finales Download-Paket |

---

## 3. Erstellte Artefakte

### 3.1 Quelldateien (Python)

| Datei | Zweck | Zeilen |
|---|---|---|
| `Tutorial_Vorlage.py` | Vorlage (von Nutzer bereitgestellt) | 1017 |
| `oauth_tutorial.py` | Haupt-Tutorial-Skript (PDF-Generierung) | 998 |
| `plot_fixes.py` | Überarbeitete Plot-Funktionen (v2) | 289 |

### 3.2 Generierte Dateien

| Datei | Typ | Größe | Beschreibung |
|---|---|---|---|
| `OAuth_Tutorial.pdf` | PDF | 426 KB | Finales Tutorial (6 Kapitel) |
| `check_01_actors_v2.png` | PNG | 56 KB | Akteure-Diagramm (v2) |
| `check_02_pkce_flow_v2.png` | PNG | 144 KB | PKCE-Flow (v2) |
| `check_03_client_creds_v2.png` | PNG | 69 KB | Client Credentials (v2) |

---

## 4. Inhalt des PDF-Tutorials

### Kapitel 1 – Grundlagen OAuth 2.0
- Was ist OAuth 2.0? (RFC 6749)
- Gut/Schlecht-Vergleich: OAuth vs. klassische Passwort-Weitergabe
- **Abb. 1:** Die vier Akteure (Resource Owner, Client, Authorization Server, Resource Server)
- Token-Typen-Tabelle (Access, Refresh, ID Token)
- Abgrenzung OAuth vs. OpenID Connect (OIDC)

### Kapitel 2 – OAuth 2.0 Flows
- Übersichtstabelle: alle Grant Types mit Empfehlung
- **Abb. 2:** Authorization Code + PKCE – 8-schrittiges Sequenzdiagramm
- **Abb. 3:** Client Credentials Flow – Maschine-zu-Maschine

### Kapitel 3 – Managed OAuth (Google & GitHub)
- **Google:** 7 Einrichtungsschritte (Cloud Console), Endpunkt-Tabelle
- **Python-Beispiel:** FastAPI + Authlib (Authorization Code + PKCE)
- **GitHub:** 5 Einrichtungsschritte, Endpunkt-Tabelle
- **JavaScript/Node.js:** Passport.js + express-session

### Kapitel 4 – Custom OAuth (Keycloak)
- Docker Compose Setup (Keycloak 24 + PostgreSQL 16)
- Realm anlegen, Client konfigurieren, Testnutzer – je nummerierte Schritte
- Alle Keycloak-Endpunkte als Tabelle
- Python FastAPI-Client mit PKCE
- Client Credentials Flow für Microservices
- JWT-Validierung im Resource Server (FastAPI Dependency, python-jose)

### Kapitel 5 – Sicherheits-Best-Practices
- PKCE (manuelles Implementierungsbeispiel in Python)
- State-Parameter (CSRF-Schutz, Code-Beispiel)
- Token-Speicherung: Bewertungstabelle (★★★★★ HTTP-only Cookie bis ★☆☆☆☆ localStorage)
- Redirect URI Validierung (Gut/Schlecht-Vergleich)
- 10-Punkte-Sicherheits-Checkliste

### Kapitel 6 – Fehlerbehebung
- Tabelle: 8 häufige Fehlermeldungen + Ursache + Lösung
- `curl`-Debugging-Befehle (Token-Request, Introspection)

---

## 5. Technische Probleme & Lösungen

### 5.1 Syntaxfehler durch verschachtelte Triple-Quotes
**Problem:** Python-Codebeispiele mit `"""Docstrings"""` innerhalb eines
`code_block("""...""")`-Aufrufs schließen die äußere Triple-Quote vorzeitig.

**Lösung:** Betroffenen `code_block`-Aufruf auf `'''...'''`-Delimiter umgestellt;
Docstrings im Beispielcode durch `# Kommentare` ersetzt.

```python
# FALSCH – schließt den äußeren String vorzeitig:
story += code_block("""
def get_jwks():
    \"\"\"Docstring hier\"\"\"   # ← schließt den äußeren Block!
""")

# RICHTIG – andere Delimiter:
story += code_block('''
def get_jwks():
    """Docstring hier"""        # ← kein Konflikt
''')
```

### 5.2 Grafik-Probleme (v1 → v2)

| Problem | Ursache | Lösung |
|---|---|---|
| Akteure-Box links abgeschnitten | x=1.0, BW=2.4 → Rand bei x=−0.2 | x auf 1.6 verschoben |
| Unicode-Kreiszahlen ①③ nicht sichtbar | Font DejaVu Sans ohne diese Glyphen | Ersetzt durch Text-Labels mit `bbox`-Hintergrund |
| Nummernbadge als Ellipse | `plt.Circle` ignoriert ungleiche Achsenskalierung | Ersetzt durch `FancyBboxPatch`-Streifen |
| Pfeil-Koordinaten versetzt | Falsche y-Referenzpunkte | Exakt auf Box-Unter-/Oberkante ausgerichtet |

---

## 6. Wichtige Code-Muster

### Vorlage laden (exec-Pattern)
```python
_tpl_path = "/mnt/user-data/uploads/Tutorial_Vorlage.py"
with open(_tpl_path, encoding="utf-8") as _f:
    _src = _f.read()
exec(compile(_src.split("if __name__")[0], _tpl_path, "exec"), globals())
```

### Dynamische Box-Höhen (Renderer-Messung)
```python
fig_probe, ax_probe = plt.subplots(figsize=(fw, fw * 0.5))
fig_probe.canvas.draw()
renderer = fig_probe.canvas.get_renderer()

def text_height_du(text):
    t = ax_probe.text(0.5, 1.0, text, fontsize=10, va="bottom")
    fig_probe.canvas.draw()
    bb = t.get_window_extent(renderer=renderer)
    inv = ax_probe.transData.inverted()
    return abs(inv.transform((0, bb.y1))[1] - inv.transform((0, bb.y0))[1])
```

### Nummernstreifen ohne Ellipsen-Problem
```python
# Farbiger Streifen links statt plt.Circle():
num_patch = mpatches.FancyBboxPatch(
    (X0, y), NUM_W, bh,
    boxstyle="round,pad=0.04",
    facecolor=fc, edgecolor=fc, zorder=3)
ax.add_patch(num_patch)
ax.text(X0 + NUM_W / 2, y + bh / 2, num,
        ha="center", va="center", fontsize=11,
        fontweight="bold", color="white", zorder=4)
```

---

## 7. Eingesetzte Bibliotheken

| Bibliothek | Version | Verwendung |
|---|---|---|
| `reportlab` | ≥ 4.x | PDF-Generierung, Styles, Flowables |
| `matplotlib` | ≥ 3.8 | Diagramme und Grafiken |
| `Pillow (PIL)` | ≥ 10 | Pixel-Größen ermitteln (make_image) |
| `numpy` | ≥ 1.26 | Achsen-Arrays in Balkendiagrammen |

---

## 8. Verwendete Vorlage – Stil-Referenz

### Farben
| Variable | Hex | Verwendung |
|---|---|---|
| `C_DARK` | `#0f2240` | Titel, Kapitelüberschriften |
| `C_MID` | `#1d4ed8` | H3, HR-Linie, Tabellenkopf |
| `C_LIGHT` | `#dbeafe` | Info-Box Hintergrund |
| `C_YELLOW` | `#fef9c3` | Beispiel-Box |
| `C_TEXT` | `#000000` | Fließtext (Pflicht: schwarz) |

### Box-Typen
```python
info_box("Text")      # blau  – Hinweise
warn_box("Text")      # orange – Warnungen
beispiel_box("Text")  # gelb  – Beispiele
io_box("Text")        # hellblau – Ein/Ausgabe
compare(gut_t, gut_b, schlecht_t, schlecht_b)  # Gut/Schlecht
```

---

## 9. Reproduzierbarkeit

Alle Dateien sind vorhanden; das Tutorial lässt sich vollständig neu generieren:

```bash
# Abhängigkeiten installieren:
pip install reportlab matplotlib pillow numpy

# Tutorial-PDF erzeugen:
python oauth_tutorial.py
# → /mnt/user-data/outputs/OAuth_Tutorial.pdf
```

> **Hinweis:** `oauth_tutorial.py` erwartet `Tutorial_Vorlage.py` unter dem
> Pfad, der in `_tpl_path` angegeben ist. Bei Bedarf anpassen.

---

*Erstellt mit Claude (Sonnet 4.6) · KI-Tutorial-Reihe · Hermann Fritsche · Dezember 2026*
