# Content Engine

Eine Pipeline aus Skills, die aus einer Idee ein fertiges, geprüftes Kurzvideo (9:16) mit Posting-Paket macht. Ein Orchestrator-Skill ruft die einzelnen Schritte in fester Reihenfolge auf; zwischen den Schritten liegen Freigabe-Gates.

[← Übersicht](../README.md)

## Ablauf

```mermaid
flowchart TD
    A[Nische & Idee<br/>bewerten] --> B[Fakten-Recherche<br/>Claims-Log mit Quellen]
    B --> C[Hook-Varianten<br/>schreiben & scoren]
    C --> D[Skript als JSON<br/>Szenen, Zeiten, Bildschirmtext]
    D --> G1{Gate 1<br/>Skript-Rat}
    G1 --> E[Stimme & Untertitel<br/>wortgenaues Timing]
    E --> F[Rendern<br/>Vektor-Animation / Video]
    F --> G2{Gate 2<br/>Bild-Rat + Messungen}
    G2 --> H[Compliance &<br/>Originalitäts-Check]
    H --> I[Wasserzeichen &<br/>Herkunftsnachweis]
    I --> J[Posting-Paket<br/>je Plattform]
    J --> K[Auswertung<br/>Hook-Rate, Abbrüche]
    K -.lernt.-> C
```

## Die Schritte

| Schritt | Was passiert | Ergebnis |
|---|---|---|
| **Ideenfindung** | Themen nach Reichweite, Abgrenzung, Aufwand und Anlass bewerten; täglicher Trend-Check aus freien Quellen | priorisierte Ideenliste |
| **Recherche** | Jede Aussage wird mit Quelle belegt und in einem Claims-Log festgehalten | `claims.json` |
| **Hook** | 10 Varianten nach erprobten Hook-Typen, mit Punkteliste bewertet | bester Einstieg für die ersten 2–3 Sekunden |
| **Skript** | Szenen mit Zeiten, Sprechertext, Bildschirmtext und Animationsangaben | `script.json` |
| **Stimme & Audio** | KI-Stimme, wortgenaue Untertitel, Musik, Lautheits-Mix | Audiospur + Untertitel |
| **Rendern** | Video aus Skript und Markenvorgaben (Remotion bzw. Python/ffmpeg) | MP4 |
| **Prüfung** | Prüfrat für Text und Bild, dazu skriptbasierte Messungen | Urteil: frei / zurück |
| **Compliance** | KI-Kennzeichnung, Musik- und Markenrechte, Quellenbelege, Plattformregeln | Checkliste |
| **Schutz** | Sichtbares Wasserzeichen, Content Credentials (C2PA), Archiv mit Nachweisen | signierter Master |
| **Veröffentlichung** | Titel, Caption, Hashtags, Kennzeichnung, Zeitplan je Plattform | Posting-Paket |
| **Auswertung** | Hook-Rate, Durchschauquote, Abbruchstellen → neue Tests | aktualisierte Regeln |

## Markenstil als Datei

Farben, Typografie, Bewegungssprache, Signature-Elemente und wiederkehrende Formate stehen in einer `brand.json`. Jedes Video wird gegen diese Datei gebaut und geprüft – so bleibt der Look über viele Videos gleich und ist schwer zu kopieren.

## Formate, die darauf laufen

Auf derselben Pipeline laufen mehrere eigene Formate, jeweils als eigener Skill mit eigenem Look:

- **Statistik-Shorts** – Daten werden im Bild „gemalt“, jede Zahl ist belegt
- **Erzählte Geschichten** – Figuren erzählen in Ich-Form mit eigener, im Charakter passender KI-Stimme
- **Erklär-Duo** – zwei Comic-Figuren erklären Alltagsfragen im Dialog
- **Absurde Duelle** – eine absurde Frage wird todernst wie eine echte Analyse durchgerechnet
- **Cartoon-Stories** – 2D-Figuren in einer 3D-Welt
- **Clip-Studio** – schneidet aus langen Aufnahmen automatisch vertikale Clips mit Untertiteln

## Was daran besonders ist

- **Text wird vor der Stimme geprüft.** Fehler im Skript kosten dann nichts – nach der Vertonung schon.
- **Messen statt schätzen.** Lautheit, Untertitel-Synchronität und Layout werden per Skript gemessen, nicht vom Modell „angeschaut“.
- **Die Pipeline lernt.** Was in der Auswertung schlecht abschneidet, wird zur Regel im passenden Skill.
