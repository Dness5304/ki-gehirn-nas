# KI-Gehirn auf dem eigenen NAS

Mein KI-Gehirn ist eine Sammlung von Notizen in Obsidian, die eine lokale KI durchsuchen und pflegen kann. Es läuft in Docker auf meinem NAS.

Stand: 24.12.2026, in Arbeit. Hier liegt der Grundaufbau zum Nachbauen, ohne meine Notizen und ohne meine eigenen Programme.

## Wie es aufgebaut ist

| Baustein | Aufgabe |
|---|---|
| Obsidian | Notizen als einfache Textdateien, untereinander verlinkt |
| Ollama | lokale KI-Modelle auf dem NAS |
| bge-m3 | macht Notizen nach Bedeutung auffindbar |
| gemma3:4b | beantwortet Fragen und vergleicht nachts Notizen |
| qwen2.5:3b | schreibt Entwürfe für neue Notizen |
| markdown-vault-mcp | Suche über alle Notizen, nur mit Leserecht |

## Was es heute macht

- Es beantwortet Fragen aus meinen Notizen und nennt die Quelle.
- Nachts prüft es, ob sich Notizen widersprechen. Dafür liest es die fünf Paare, die sich am ähnlichsten sind.
- Es bekommt Meldungen aus Home Assistant, schaltet dort aber nichts.
- Bei großen Aufgaben hilft im Moment noch Claude. Private Ordner sind dafür gesperrt.

## Die Regeln

- **Grün:** lesen, recherchieren, prüfen und vorschlagen darf es selbst.
- **Gelb:** Wissen pflegen und kleine, sichere Korrekturen darf es auch, muss danach aber berichten.
- **Rot:** Alles andere nur nach meinem Ja, und zwar jedes Mal neu.

## Nachbauen

1. [compose.yaml](compose.yaml) in einen eigenen Ordner auf dem NAS legen.
2. Die Gruppennummern unter `group_add` anpassen. `getent group video render` zeigt sie an.
3. `docker compose up -d` starten. Beim ersten Mal werden die Modelle geladen, das sind mehrere Gigabyte.
4. Mit `docker compose exec ollama ollama list` prüfen, ob alle drei Modelle da sind.

Die Datei nutzt die eingebaute Grafik des Prozessors über Vulkan. Ohne passende Grafik lässt du `devices`, `group_add` und die beiden Zeilen `OLLAMA_VULKAN` und `OLLAMA_IGPU_ENABLE` weg. Dann rechnet der Prozessor allein und braucht länger.

Ollama hat keine Anmeldung. Deshalb gibt die Datei keinen Anschluss nach außen frei. Andere Container erreichen es über das gemeinsame Docker-Netz.

## Anleitungen

- [Nachtpflege und Widerspruchs-Check](anleitungen/nachtpflege.md)
- [System-Wächter](anleitungen/system-waechter.md)
- [Sicherung auf USB mit Rückspieltest](anleitungen/usb-sicherung.md)
- [Mail-Sortierer](anleitungen/mail-sortierer.md)
- [Rezepte mit Mealie](anleitungen/mealie.md)

## Wo es hin soll

Irgendwann soll das Gehirn ganz ohne Claude, Grok und Gemini auskommen. Bis dahin fehlen noch ein Vergleich der lokalen Modelle und lokale Sprache im Alltag.

Was würdest du anders machen? Ideen und Kritik gern als Issue.