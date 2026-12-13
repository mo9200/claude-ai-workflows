# Sicherheit & Governance

Ein KI-Setup mit vielen Werkzeugen und Verbindungen ist nur so gut wie seine Leitplanken. Diese hier sind fest eingebaut, nicht optional.

[← Übersicht](../README.md)

## 1. Keine Schlüssel im Repo

Vor jedem Commit läuft ein **Pre-Commit-Hook** mit einem Secret-Scanner. Findet er etwas, das wie ein API-Schlüssel, Token oder Passwort aussieht, wird der Commit blockiert. Bewusste Ausnahmen stehen in einer Allowlist. Mediendateien und Projektdaten sind per `.gitignore` ausgeschlossen.

## 2. Jede Erweiterung wird vorher geprüft

Bevor ein fremder Skill, ein Plugin, ein MCP-Server oder ein GitHub-Tool eingebaut wird, läuft ein eigener **Prüf-Skill**. Er erstellt einen Bericht mit Ampel zu:

| Bereich | Fragen |
|---|---|
| **Herkunft** | Wer steht dahinter? Wie aktiv gepflegt? Nachahmer-Pakete? |
| **Kosten** | Verbraucht der Code fremde Abos, Tokens oder API-Guthaben? |
| **Daten** | Welche Schlüssel liest er, wohin schickt er Daten, gibt es Telemetrie? |
| **System** | Offene Ports, Hooks, Auto-Updates? |
| **Lizenz** | Darf man App, Modelle und Ausgaben kommerziell nutzen? |
| **Prompt-Injection** | Enthält er versteckte Anweisungen an das Modell? |

Ergänzend gibt es einen **Such-Skill**, der neue Skills nur lesend sucht, Kandidaten bewertet und nichts selbst installiert.

## 3. KI-Kennzeichnung und Rechte

Jede Veröffentlichung durchläuft eine Compliance-Prüfung:
- Kennzeichnung KI-generierter Inhalte nach **EU AI Act Art. 50** und den Regeln von TikTok, Instagram und YouTube
- Musik- und Markenrechte, Fan-Richtlinien von Publishern
- Persönlichkeitsrechte, Quellenbelege für jede Behauptung
- Kennzeichnung synthetischer Stimmen; Stimmen werden **nachempfunden, nicht geklont**

## 4. Herkunftsnachweis

Jedes Video bekommt ein sichtbares Wasserzeichen und wird mit **Content Credentials (C2PA)** signiert. Der Master wird mit Nachweisen archiviert – so lässt sich bei Kopien belegen, wer das Original gemacht hat.

## 5. Regelwerke als Skill

Auch fachliche Regeln lassen sich so prüfbar machen. Beispiel: ein Skill, der Marketing-Inhalte auf Umwelt- und Nachhaltigkeitsaussagen nach der **EmpCo-Richtlinie (EU) 2024/825** prüft und einen Bericht mit konkreten Fundstellen erstellt.

## 6. Kosten im Griff

- Kleinstes passendes Modell je Aufgabe
- Deterministische Prüfungen als Skript statt als Prompt
- Prüfrunden gebündelt statt viele Einzelaufrufe
