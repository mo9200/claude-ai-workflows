# KI-Workflows mit Claude Code

**Wie ich mit Agenten, Skills und Prüfschritten wiederkehrende Arbeit automatisiere – von der Recherche bis zum fertigen Ergebnis.**

Dieses Repo ist ein Überblick über mein KI-Setup. Es zeigt den Aufbau, die Bausteine und die Regeln, nach denen alles läuft. Der eigentliche Code und die Projektdaten liegen privat. Hier steht, *was* passiert und *warum* es so gebaut ist.

![Claude Code](https://img.shields.io/badge/Claude_Code-Agent_Skills-D97757) ![Subagents](https://img.shields.io/badge/Subagents-Pr%C3%BCfrat-555) ![MCP](https://img.shields.io/badge/MCP-Connectors-555) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Remotion](https://img.shields.io/badge/Remotion-Video-555)

---

## Auf einen Blick

| | |
|---|---|
| **über 25 eigene Skills** | wiederverwendbare Anleitungen für Recherche, Text, Video, Audio, Compliance und Sicherheit |
| **über 15 Agenten mit festen Rollen** | Fakten, Skript, Bild, Recht, Viralität, Zuschauer-Sicht, Fachexperten |
| **1 durchgehende Pipeline** | Idee → Recherche → Skript → Stimme → Video → Prüfung → Posting-Paket |
| **2 Prüfrunden vor jeder Freigabe** | Text vor der Produktion, Bild nach dem Rendern |
| **Sicherheits-Gates** | Schlüssel-Sperre vor jedem Commit, Prüfung jeder fremden Erweiterung |

## Architektur

```mermaid
flowchart LR
    subgraph Wissen
        R[Regeln & Memory]
        S[Skills]
    end
    subgraph Ablauf
        I[Idee / Trend] --> F[Recherche<br/>mit Quellenlog]
        F --> SK[Skript & Hook]
        SK --> RT1{Prüfrat<br/>Text}
        RT1 -->|frei| P[Stimme, Bild,<br/>Rendering]
        RT1 -->|zurück| SK
        P --> RT2{Prüfrat<br/>Bild & Recht}
        RT2 -->|frei| PUB[Posting-Paket<br/>+ Kennzeichnung]
        RT2 -->|zurück| P
    end
    PUB --> A[Auswertung] --> I
    R -.-> Ablauf
    S -.-> Ablauf
```

## Die Bausteine

### 1. Skills statt Einmal-Prompts
Jede wiederkehrende Aufgabe wird einmal sauber als **Skill** aufgeschrieben: wann er greift, welche Schritte, welche Qualitätskriterien, welche Fehler schon passiert sind. Danach liefert er jedes Mal gleich gute Ergebnisse. → [Wie ein Skill aufgebaut ist](docs/skill-aufbau.md) · [Skill-Katalog](docs/skill-katalog.md)

### 2. Agenten mit festen Rollen
Statt ein Modell alles machen zu lassen, bekommt jede Prüf- und Fachaufgabe einen eigenen Agenten mit klarem Auftrag, eigenen Werkzeugen und eigenem Bericht. → [Prüfrat](docs/pruefrat.md)

### 3. Die Content Engine
Eine Pipeline, die aus einer Idee ein fertiges, geprüftes Kurzvideo mit Posting-Paket macht – mit Freigabe-Gates zwischen den Schritten. → [Content Engine](docs/content-engine.md)

### 4. Sicherheit & Governance
Keine Schlüssel im Repo, keine ungeprüften Erweiterungen, KI-Kennzeichnung nach EU AI Act, Herkunftsnachweis per C2PA. → [Sicherheit & Governance](docs/sicherheit-und-governance.md)

## Arbeitsprinzipien

1. **Belegen statt behaupten** – jede Zahl im Ergebnis hat eine Quelle im Claims-Log.
2. **Prüfen vor Freigeben** – nichts geht raus, ohne dass der Prüfrat es gesehen hat.
3. **Kleinstes passendes Modell** – günstige Modelle und Skripte für Routine, große Modelle nur, wo Urteil gefragt ist.
4. **Deterministisch, wo es geht** – Messungen (Lautheit, Layout, Timing) laufen als Skript, nicht als Prompt.
5. **Aus Fehlern lernen** – jede Panne wird als Regel im Skill oder Memory festgehalten.
6. **Nichts Fremdes ungeprüft** – jedes Plugin, jeder MCP-Server wird vorher auf Sicherheit, Kosten und Lizenz geprüft.

## Werkzeuge

`Claude Code` · `Agent Skills` · `Subagents` · `MCP-Connectors` · `Python` · `Node.js` · `Remotion` · `ffmpeg` · `ElevenLabs` · `Notion` · `C2PA`

---

*Mehr über mich und meine Projekte: [Profil & Lebenslauf](https://mo9200.github.io/aria-moniat/)*
