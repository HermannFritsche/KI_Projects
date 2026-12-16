# Chat-Zusammenfassung: KI-Modelle auf VPS-Servern
**Datum:** 15.–16. Dezember 2026  
**Autor:** Hermann Fritsche  
**Kontext:** KI-Tutorial-Reihe – Prompt Engineering & Agenten

---

## 1. Ausgangssituation & Aufgabe

### Hochgeladene Datei
| Datei | Beschreibung |
|-------|-------------|
| `Tutorial_Vorlage.py` | Python-Skript zur PDF-Generierung mit ReportLab + Matplotlib. Definiert Layout, Stile, Box-Klassen (InfoBox, CompareBox), Tabellen, Plot-Funktionen und `build_doc()` als Einstiegspunkt. |

### Prompt (Original)
> *„Du bist Spezialist für KI-Modelle und die Implementierung auf eigenen Servern. Zeige mir, welche Modelle für eine VPS-Umgebung geeignet sind und wie man sie auf dem VPS implementiert."*

### Ergebnis
Vollständiges Tutorial-PDF (10 Kapitel, 4 Grafiken, Code-Blöcke, Tabellen):  
**`KI_Modelle_VPS_Tutorial.pdf`**

---

## 2. Tutorial-Inhalt (Kapitelübersicht)

| Kapitel | Titel | Kerninhalt |
|---------|-------|------------|
| 1 | VPS-Klassen und Modellauswahl | RAM-Matrix, Scatter-Plot, CPU vs. GPU Benchmark |
| 2 | Quantisierung verstehen | Q2_K bis F16, RAM vs. Qualitätskurve |
| 3 | Deployment-Stack | Schichtendiagramm OS → Nginx → App |
| 4 | Methode 1: Ollama | Installation, API, Python, Nginx+TLS |
| 5 | Methode 2: llama.cpp | Build, GGUF-Download, systemd-Dienst |
| 6 | Methode 3: vLLM | GPU-Produktion, HuggingFace, GPTQ |
| 7 | Modell-Übersicht | Phi-3, Gemma 2, Llama 3.x, Mistral, Qwen 2.5, DeepSeek |
| 8 | Sicherheit & Betrieb | UFW, Rate-Limiting, Monitoring, Troubleshooting |
| 9 | Praxis: n8n + Ollama | Docker-Compose Stack, lokale KI-Automatisierung |
| 10 | Schnellreferenz | Befehlstabelle, RAM-Cheatsheet |

---

## 3. Modell-Empfehlungen (Kern-Ergebnis)

### Nach VPS-Klasse

| VPS-Klasse | RAM | Empfohlene Modelle | Quantisierung |
|------------|-----|--------------------|---------------|
| Starter | 2–4 GB | Phi-3 Mini 3.8B, Gemma 2 2B, Llama 3.2 3B | Q4_K_M |
| Standard | 8 GB | Mistral 7B, Llama 3.1 8B, Qwen 2.5 7B | Q4_K_M / Q5_K_M |
| Performance | 16–24 GB | Llama 3 13B, Mistral 22B, Mixtral MoE | Q5_K_M |
| Dedicated | 48+ GB | Llama 3.1 70B, Qwen 2.5 72B | Q4_K_M |

### RAM-Faustformel
```
RAM (GB) ≈ Modell-Parameter (Mrd.) / 2   [bei Q4_K_M-Quantisierung]
```

### Quantisierungs-Empfehlung für VPS
| Stufe | RAM Mistral 7B | Qualität vs. F16 | Empfehlung |
|-------|---------------|------------------|------------|
| Q2_K | 2,7 GB | 55 % | Nur Notfall |
| Q4_K_M | 4,1 GB | 85 % | **Standard-Wahl VPS** |
| Q5_K_M | 4,8 GB | 91 % | Bei RAM-Reserve |
| Q8_0 | 7,2 GB | 98 % | Fast verlustfrei |
| F16 | 14,0 GB | 100 % | Nur GPU-Server |

---

## 4. Deployment-Methoden im Vergleich

| Kriterium | Ollama | llama.cpp | vLLM |
|-----------|--------|-----------|------|
| Zielgruppe | Einsteiger | Fortgeschrittene | Produktion (GPU) |
| Installation | 1 Befehl (`curl … | sh`) | Manueller Build | `pip install vllm` |
| Modell-Management | Automatisch (`ollama pull`) | Manuell (GGUF) | HuggingFace |
| API | OpenAI-kompatibel (Port 11434) | OpenAI-kompatibel (Port 8080) | OpenAI-kompatibel (Port 8000) |
| GPU-Support | Optional | Optional (`-DGGML_CUDA=ON`) | Pflicht (CUDA 11.8+) |
| CPU-only | Ja | Ja | Nein |
| Docker | Nicht nötig | Nicht nötig | Optional |

---

## 5. Wichtige Prompts & Befehle

### Ollama – Schnellstart
```bash
# Installation
curl -fsSL https://ollama.com/install.sh | sh

# Modell laden & starten
ollama run mistral          # Mistral 7B
ollama run phi3:mini        # Phi-3 Mini (Starter-VPS)
ollama run llama3.1:8b      # Llama 3.1 8B (empfohlen)

# API-Anfrage
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"mistral","messages":[{"role":"user","content":"Hallo!"}]}'
```

### Python-Integration (Ollama)
```python
import ollama
response = ollama.chat(
    model="mistral",
    messages=[
        {"role": "system", "content": "Du bist ein Assistent."},
        {"role": "user",   "content": "Deine Frage hier."}
    ]
)
print(response["message"]["content"])
```

### llama.cpp – Build & Start
```bash
git clone https://github.com/ggerganov/llama.cpp && cd llama.cpp
cmake -B build && cmake --build build --config Release -j$(nproc)

./build/bin/llama-server \
  --model /models/mistral-7b-q4.gguf \
  --host 0.0.0.0 --port 8080 --ctx-size 4096
```

### vLLM – GPU-Produktion
```bash
pip install vllm
python -m vllm.entrypoints.openai.api_server \
  --model mistralai/Mistral-7B-Instruct-v0.2 \
  --host 0.0.0.0 --port 8000
```

### n8n + Ollama (Docker Compose)
```yaml
services:
  ollama:
    image: ollama/ollama:latest
    ports: ["127.0.0.1:11434:11434"]
  n8n:
    image: n8nio/n8n:latest
    ports: ["127.0.0.1:5678:5678"]
    depends_on: [ollama]
```

---

## 6. Sicherheits-Checkliste

- [ ] UFW: nur Ports 22, 80, 443 offen; 11434/8080 intern
- [ ] Nginx Reverse Proxy mit Bearer-Token-Prüfung
- [ ] Let's-Encrypt-Zertifikat via Certbot
- [ ] Rate-Limiting: `limit_req_zone` in Nginx
- [ ] `chmod 700 /models/` – Modellverzeichnis absichern
- [ ] `OLLAMA_KEEP_ALIVE=5m` – Modell nach Inaktivität entladen
- [ ] Logging: PII aus Nginx-Logs entfernen

---

## 7. Erstellte Artefakte

| Artefakt | Typ | Beschreibung |
|----------|-----|-------------|
| `Tutorial_Vorlage.py` | Python (Vorlage) | Hochgeladen vom Nutzer; ReportLab+Matplotlib PDF-Framework |
| `vps_ki_tutorial.py` | Python (generiert) | Tutorial-Skript auf Basis der Vorlage |
| `KI_Modelle_VPS_Tutorial.pdf` | PDF (Output) | Fertiges Tutorial, 10 Kapitel, ~25 Seiten |

### Grafiken im PDF
1. **Abb. 1** – Scatter-Plot: RAM-Bedarf vs. Modellgröße nach VPS-Klasse
2. **Abb. 2** – Balkendiagramm: Inferenz-Geschwindigkeit CPU vs. GPU (Tokens/s)
3. **Abb. 3** – Kombinationsdiagramm: Quantisierungsstufen RAM vs. Qualität
4. **Abb. 4** – Stack-Diagramm: VPS-Schichten (OS → Nginx → App)

---

## 8. Nützliche Ressourcen

| Ressource | URL |
|-----------|-----|
| Ollama Dokumentation | https://ollama.com/docs |
| Modelle (GGUF) | https://huggingface.co/models?library=gguf |
| llama.cpp GitHub | https://github.com/ggerganov/llama.cpp |
| vLLM Dokumentation | https://docs.vllm.ai |
| HuggingFace CLI | `pip install huggingface_hub` |
| TheBloke (GGUF-Modelle) | https://huggingface.co/TheBloke |

---

## 9. Verwendete Technologien

```
PDF-Erstellung:  ReportLab 4.x, Matplotlib 3.x, Pillow
Inferenz-Tools:  Ollama, llama.cpp, vLLM
Modell-Formate:  GGUF (llama.cpp/Ollama), GPTQ/AWQ (vLLM)
Stack:           Ubuntu 22.04, Nginx, systemd, Docker Compose
Sprachen:        Python 3.x, Bash, YAML
```

---

*Erstellt mit Claude (Sonnet 4.6) · KI-Tutorial-Reihe · Dezember 2026*
