# KI-Gehirn auf dem eigenen NAS

Mein KI-Gehirn ist eine Sammlung von Notizen in Obsidian. Eine lokale KI durchsucht sie, beantwortet Fragen daraus und prüft sie nachts. Alles läuft in Docker auf meinem NAS, die Notizen verlassen den Server nicht.

Stand: 30.12.2026, in Arbeit. Hier liegt der Grundaufbau zum Nachbauen, ohne meine Notizen und ohne meine eigenen Programme.

Alle meine Projekte auf einen Blick: [PROJEKTE.md](PROJEKTE.md)

Wie das Gehirn aussieht, kannst du in der [3D-Demo](https://dness5304.github.io/gehirn-3d-demo/) ausprobieren. Dort sind alle Notizen erfunden.

## Übersicht

Die ausführliche System-Übersicht liegt als [SYSTEM_UEBERSICHT.md](SYSTEM_UEBERSICHT.md) und als [SYSTEM_UEBERSICHT.pdf](SYSTEM_UEBERSICHT.pdf) vor.
Die Projektliste steht in [PROJEKTE.md](PROJEKTE.md).

## Wie es aufgebaut ist

| Baustein | Aufgabe |
|---|---|
| Obsidian | Notizen als einfache Textdateien, untereinander verlinkt |
| Ollama | lokale KI-Modelle auf dem NAS |
| bge-m3 | macht Notizen nach Bedeutung auffindbar |
| gemma4:e4b | beantwortet Fragen im Chat und vergleicht nachts Notizen (seit 29.12.2026, vorher gemma3:4b) |
| qwen2.5:3b | schreibt Entwürfe für neue Notizen |
| Whisper | schreibt gesprochene Fragen als Text mit |
| markdown-vault-mcp | Suche über alle Notizen, nur mit Leserecht |
| Gehirn-Chat | eigenes Chat-Fenster im Browser, fragt Suche, Ollama und Recherche |
| Recherche-Dienst | holt öffentliche Quellen aus einer festen Liste |
| Pflege | prüft Links und Aufbau der Notizen und schreibt Berichte |

## Das Chat-Fenster

Der Chat läuft im Browser und ist nur nach Anmeldung erreichbar. Oben gibt es vier Bereiche:

| Bereich | Was er durchsucht |
|---|---|
| Gehirn | die normalen Notizen |
| Recht | einen eigenen Ordner mit Dokumenten zu Verträgen und Behörden, nur lesend |
| Pflege | einen eigenen Ordner mit Unterlagen zur Pflege, nur lesend |
| Privat | den Privat-Tresor, erst nach Eingabe der PIN |

Jede Antwort nennt die Notizen, aus denen sie stammt. Was ich behalten will, lege ich mit „Merken“ als Vorschlag ab. Ins Gehirn kommt es erst, wenn ich es freigebe.

Die Bereiche Recht und Pflege sehen nur ihren eigenen Ordner. Der Chat kann dort nichts ändern.

## Mikrofon und Vorlesen

- Das Mikrofon nimmt die Frage im Browser auf. Whisper macht daraus auf dem NAS Text.
- Das Mikrofon funktioniert nur über HTTPS. Deshalb bietet der Chat zusätzlich einen HTTPS-Anschluss mit eigenem Zertifikat an.
- Vorgelesen wird mit der Stimme des Browsers, dafür geht nichts an einen fremden Dienst.

## Recherche-Dienst

Wenn in den Notizen etwas fehlt, kann der Chat draußen nachschlagen. Das macht ein eigener kleiner Container.

- Er nimmt keine freien Adressen und keine freien Suchbegriffe an, sondern nur feste Auftragsarten: ein Gesetz aus einer Liste, einen Begriff aus einer Begriffsliste oder eine Anleitung aus einer Liste von Dokumentationen.
- Erlaubt sind nur bestimmte öffentliche Seiten, zum Beispiel gesetze-im-internet.de, die deutsche Wikipedia und die Anleitungen von Docker, Home Assistant und Zigbee2MQTT.
- Er läuft mit eingeschränkten Rechten, ohne Schreibzugriff und ohne Zugriff auf die Notizen.
- Was er findet, gilt als Daten, nicht als Anweisung.
- Ergebnisse landen als Vorschlag in einer eigenen Notiz. Übernommen wird erst nach meiner Prüfung.

## Privat-Tresor

Zugangsdaten gehören nicht in normale Notizen. Dafür gibt es im Chat einen eigenen Bereich.

- Der Tresor ist mit AES-256-GCM verschlüsselt. Der Schlüssel wird aus der PIN abgeleitet.
- Die PIN selbst wird nirgends gespeichert, auch nicht als Hash.
- Entsperrt wird nur für die aktuelle Sitzung und nur im Arbeitsspeicher. Nach 10 Minuten ohne Nutzung sperrt er sich wieder.
- Die PIN hat mindestens 6 Zeichen. Nach mehreren falschen Eingaben wird kurz gesperrt.
- Die Suche und die Nachtpflege kommen an den Tresor nicht heran.

In der 3D-Demo gibt es den Tresor auch, dort mit erfundenen Einträgen.

## Nachtpflege und Wächter

| Wann | Was |
|---|---|
| täglich 03:20 | Nachtpflege: Links prüfen, Berichte und Übersichten erneuern |
| täglich 03:35 | Widerspruchs-Check: die ähnlichsten Notizen vergleichen |
| täglich 06:15 | Wächter: Notfall-Check ohne KI |
| sonntags 04:10 | Sicherung auf USB mit Rückspieltest |
| sonntags 04:30 | Vorschläge |
| sonntags 05:30 | Container-Updates |
| sonntags 06:00 | Wochenbericht des Wächters |
| am 1. des Monats 04:00 | Ordnung |

Seit 25.12.2026 biegt die Pflege Links selbst um, wenn eine Notiz verschoben wurde und das Ziel eindeutig ist. Unklare Fälle meldet sie nur.

Der Wächter prüft unter anderem Container, RAID, Platten, Speicherplatz und Home Assistant. Seit 25.12.2026 zählt er auch fehlgeschlagene SSH-Anmeldungen und meldet, wenn eine Anmeldung von außen gelingt.

## Hardware und Docker

- NAS: UGREEN DXP6800 Pro mit Intel Core i5-1235U und 32 GB Arbeitsspeicher
- Speicher: zwei Festplatten gespiegelt, dazu eine USB-Platte für die Sicherung
- Home Assistant läuft getrennt davon als eigene virtuelle Maschine
- Ollama nutzt die eingebaute Grafik des Prozessors

Jeder Dienst hat seinen eigenen Container und ein eigenes Docker-Netz. Der Recherche-Dienst hängt nur mit dem Chat in einem gemeinsamen Netz. Container, die es nicht brauchen, laufen ohne Zusatzrechte und mit Speichergrenze.

Weitere Dienste auf dem NAS, die nicht zum Gehirn gehören: Immich für Fotos, Plex für Filme, Mealie für Rezepte, Frigate für Kameras und der Mail-Sortierer.

## Die Regeln

- **Grün:** lesen, recherchieren, prüfen und vorschlagen darf es selbst.
- **Gelb:** Wissen pflegen und kleine, sichere Korrekturen darf es auch, muss danach aber berichten.
- **Rot:** Alles andere nur nach meinem Ja, und zwar jedes Mal neu.

## Was lokal bleibt und was auf GitHub liegt

| Bleibt auf dem NAS | Liegt hier auf GitHub |
|---|---|
| alle Notizen | Beschreibungen und Anleitungen |
| eigene Programme mit privaten Angaben | Grundaufbau zum Nachbauen, zum Beispiel `compose.yaml` |
| Inhalt des Privat-Tresors | nur das Prinzip des Tresors |
| Passwörter, Schlüssel, Zertifikate | nichts davon |
| Adressen im Heimnetz und Zugänge von außen | nur Platzhalter wie `mein-nas.local` |
| echte 3D-Ansicht mit echten Notizen | die [3D-Demo](https://github.com/Dness5304/gehirn-3d-demo) mit erfundenen Notizen |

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

Irgendwann soll das Gehirn ganz ohne Cloud-KI auskommen. Bis dahin fehlen noch ein Vergleich der lokalen Modelle und eine Recherche, die sich selbst weiterführt. Die Dokumente sollen später über Paperless-ngx dazukommen.

Was würdest du anders machen? Ideen und Kritik gern als Issue.
