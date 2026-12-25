# Mail-Sortierer

Ein kleines Python-Programm in Docker sortiert jede Stunde neue Mails in Ordner. Gelöscht wird nie. Mein Programm liegt nicht hier, weil darin private Angaben stehen. Die Anleitung beschreibt, wie es gebaut ist.

## Die vier Container

| Dienst | Image | Aufgabe |
|---|---|---|
| init | `alpine:3.20` | setzt einmal die Ordnerrechte und beendet sich |
| redis | `redis:7-alpine` | Speicher für den Spamfilter, höchstens 96 MB |
| rspamd | `rspamd/rspamd` | bewertet Spam und Phishing, Oberfläche nur im Heimnetz |
| sorter | `python:3.12-alpine` | holt die Mails und sortiert, höchstens 96 MB |

## Die Reihenfolge beim Sortieren

1. Zuerst Phishing. Verdächtiges kommt in den Ordner „Betrug-Phishing“.
2. Dann feste Regeln nach Absender, Domain oder Name, je Postfach. Eine Regel wirkt nur, wenn sie auf aktiv steht.
3. Unbekanntes mit Verdacht kommt nach „Prüfen“.
4. Was übrig ist, bekommt ein lokales Modell (Ollama, `qwen2.5:7b`). Es wählt einen vorhandenen Ordner, vergibt ein Werbe-Label oder schlägt einen neuen Ordner vor, mit einer Grenze pro Tag. Ist es unsicher, passiert nichts.

Sortiert das Modell denselben Absender zweimal gleich, läuft er danach ohne Modell.

## Sicherheit

- Kein `\Deleted`, kein `EXPUNGE`. Bei Gmail werden nur Labels gesetzt, sonst wird nur verschoben.
- Höchstens ein Abruf pro Stunde, eine Verbindung je Postfach, die Postfächer nacheinander.
- Nach einem Anmeldefehler 6 Stunden Pause, dann 12, höchstens 24.
- Passwörter stehen in einer eigenen Datei und erscheinen in keinem Protokoll. Für Gmail nimmst du ein App-Passwort.
- Ein einzelnes schwaches Merkmal reicht nicht für Phishing. Geprüft werden unter anderem nachgemachte Marken-Domains, Treffer in Warnlisten und die DKIM-Signatur echter Absender.

Microsoft-Postfächer brauchen OAuth2 und dafür ein Azure-Konto mit Kreditkarte. Das habe ich ausgelassen.

## Gelernt

- Fehlgeschlagene Spamhaus-Abfragen haben falsche „Prüfen“-Markierungen erzeugt. Geholfen hat `dns_max_requests: 256` und Fehlschläge nicht zu zählen.
- Container-Images aktualisieren sich nicht von selbst. Plane das ein.
