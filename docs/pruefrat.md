# Prüfrat: Agenten mit festen Rollen

Bevor etwas veröffentlicht wird, prüft es ein **Rat aus spezialisierten Agenten**. Jeder Agent hat genau eine Aufgabe, nur die Werkzeuge, die er dafür braucht, und schreibt einen eigenen kurzen Bericht. Ein Skript berechnet daraus das Gesamturteil.

[← Übersicht](../README.md)

## Warum ein Rat statt eines großen Prompts?

- **Fokus:** Ein Agent, der nur Fakten prüft, findet mehr Fehler als ein Agent, der „alles mal anschaut“.
- **Unabhängigkeit:** Die Prüfer sehen nur das Prüfpaket, nicht die Entstehungsgeschichte – sie sind nicht vom eigenen Entwurf voreingenommen.
- **Nur lesen:** Prüfer dürfen nichts ändern. Sie melden, die Produktion korrigiert.
- **Kosten:** Zwei schlanke Prüfrunden statt vieler Einzelprüfungen; Messungen ohne KI laufen vorher als Skript.

## Ablauf

```mermaid
flowchart LR
    subgraph R1[Runde 1: vor der Stimme]
        T[Skript] --> RF[Fakten-Prüfer]
        T --> RS[Skript-Prüfer<br/>Hook, Story, Zuschauer, Viralität]
    end
    subgraph R2[Runde 2: nach dem Rendern]
        V[Video] --> M[Messungen per Skript<br/>Ton, Layout, Timing]
        M --> RB[Bild-Prüfer<br/>Bildfehler, Hook im Bild, Marke]
    end
    RF & RS --> U1{Urteil}
    RB --> U2{Urteil}
    U1 -->|frei| V
    U2 -->|frei| P[Posting-Paket]
```

## Die Rollen

| Rolle | Prüft |
|---|---|
| **Fakten** | jede Zahl, jeden Superlativ, jede Behauptung gegen Quellen |
| **Skript** | Hook, Dramaturgie, Verständlichkeit, Schluss |
| **Bild** | Bildfehler, Wirkung der ersten Sekunden, Cover, Kanal-Look |
| **Recht** | KI-Kennzeichnung, Musik- und Markenrechte, Persönlichkeitsrechte, Plattformregeln |
| **Zuschauer** | spielt typische Zuschauer durch: wo wird weitergewischt, was wird kommentiert |
| **Viralität** | bewertet mit einer festen Punkteliste |
| **Ton** | Lautheit, Pausen, Untertitel-Synchronität (mit Messwerten) |
| **Marke** | sieht und klingt es wie der Kanal, Variation zu den letzten Videos |
| **Kreativ** (beratend) | schlägt Verstärker und eine mutige Alternative vor, blockiert nie |
| **Chancen** (beratend) | sucht wöchentlich neue Themen, Formate und Kooperationen |
| **Vorsitz** | fasst alle Berichte zusammen, löst Widersprüche, schreibt eine Kurzfassung |

Dazu kommen **Fachexperten-Agenten** für bestimmte Themengebiete, die Inhalte auf fachliche Richtigkeit prüfen.

## Prinzip „Standard schlank, Tiefe auf Wunsch“

Im Normalfall laufen nur die gebündelten Prüfer (Fakten, Skript, Bild). Die Einzelrollen lassen sich für eine Tiefenprüfung gezielt dazuschalten – so bleibt der Standardlauf günstig und schnell.
