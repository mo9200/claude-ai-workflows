# Wie ein Skill aufgebaut ist

Ein Skill ist ein Ordner mit einer `SKILL.md` und optional Skripten, Vorlagen und Referenzen. Claude Code liest zuerst nur Name und Beschreibung und lädt den Rest erst, wenn die Aufgabe passt. So bleiben auch viele Skills günstig.

[← Übersicht](../README.md)

## Ordnerstruktur

```
mein-skill/
├── SKILL.md          # Wann greift er, was tut er, worauf achten
├── scripts/          # deterministische Schritte (Messen, Prüfen, Umwandeln)
├── references/       # Regeln, Beispiele, Checklisten – nur bei Bedarf geladen
└── templates/        # Vorlagen für Ausgaben (z. B. JSON-Schema)
```

## Vereinfachtes Beispiel

```markdown
---
name: hook-writer
description: Schreibt und bewertet Hooks für die ersten 2–3 Sekunden von
  Kurzvideos. Nutzen bei "Hook schreiben", "Einstieg", "Scroll-Stopper".
---

# Hook-Writer

## Eingabe
Thema und geprüfte Fakten (Claims-Log).

## Schritte
1. 10 Varianten schreiben, mindestens 5 verschiedene Hook-Typen.
2. Jede Variante mit der Punkteliste bewerten.
3. Die besten 3 mit Begründung vorschlagen.

## Punkteliste
- Frage oder Spannung ab Sekunde 0 sichtbar
- konkrete Zahl oder bekannter Name
- verständlich ohne Ton

## Bekannte Fehler
- Hooks, die etwas versprechen, das das Video nicht hält → immer gegen das Skript prüfen.
```

## Was einen guten Skill ausmacht

1. **Präzise Beschreibung** – entscheidet, ob er im richtigen Moment geladen wird.
2. **Klare Schritte mit Prüfkriterien** – nicht „mach es gut“, sondern woran man „gut“ erkennt.
3. **Abschnitt „Bekannte Fehler“** – jede Panne wird hier zur Regel.
4. **Skripte für alles Messbare** – Modelle urteilen, Skripte messen.
5. **Getestet an einer echten Aufgabe**, bevor er ins Team geht.
