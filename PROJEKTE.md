# Alle Projekte auf einen Blick

Mein Zuhause mit Home Assistant und einem eigenen KI-Gehirn auf dem NAS. Stand: 29.12.2026.

## Die fünf Repos

| Repo | Inhalt |
|---|---|
| [KI-Gehirn auf dem NAS](https://github.com/Dness5304/ki-gehirn-nas) | Aufbau mit Obsidian, Ollama und eigenem Chat, dazu Anleitungen |
| [3D-Gehirn als Demo](https://github.com/Dness5304/gehirn-3d-demo) | Notizen als 3D-Netz zum Ausprobieren, mit erfundenen Daten. [Demo öffnen](https://dness5304.github.io/gehirn-3d-demo/) |
| [Home-Assistant-Automationen](https://github.com/Dness5304/home-assistant-automationen) | Automationen zum Kopieren und Anleitungen |
| [Fire TV Cube](https://github.com/Dness5304/fire-tv-cube-home-assistant) | Dashboard auf dem Fernseher |
| [Immich Foto-Upload](https://github.com/Dness5304/immich-foto-upload) | eigene Fotosammlung auf dem NAS |

## Läuft schon

**KI-Gehirn**
- Notizen in Obsidian, als einfache Textdateien
- Eigenes Chat-Fenster mit vier Bereichen: Gehirn, Recht, Pflege und Privat
- Fragen per Mikrofon stellen und Antworten vorlesen lassen, beides im Browser
- Suche nach Bedeutung, Spracherkennung und Antworten über lokale Modelle
- Recherche-Dienst, der nur festgelegte öffentliche Quellen abruft, zum Beispiel Gesetze und Anleitungen der Hersteller
- Privat-Tresor im Chat, mit PIN geschützt und verschlüsselt
- Nachtpflege mit Widerspruchs-Check
- 3D-Ansicht der Notizen

**NAS**
- Umzug auf ein neues NAS
- Container mit Updates am Sonntag
- Überwachung mit System-Wächter
- Sicherung auf USB mit Rückspieltest
- Fotos mit Immich, Filme mit Plex, Rezepte mit Mealie
- Mail-Sortierer mit lokalem Modell
- Foto-Sortierer, der in Immich Alben nach Ort und Reise anlegt (seit 28.12.2026)

**Haus**
- [Home Assistant mit Dashboard für Handy, Tablet und Fernseher](https://github.com/Dness5304/home-assistant-automationen/blob/main/anleitungen/dashboard.md)
- [Fire TV Cube öffnet das Dashboard beim Einschalten](https://github.com/Dness5304/fire-tv-cube-home-assistant)
- Updates nachts, nur mit aktuellem Backup
- Kaffeemaschine startet passend zum ersten Termin
- Strom von Waschmaschine und Trockner lokal gemessen, ohne Hersteller-Cloud
- [Videoklingel mit Push und Ansage](https://github.com/Dness5304/home-assistant-automationen/blob/main/anleitungen/klingel.md)
- Lokale Sprachsteuerung
- Luftreiniger ohne Cloud eingebunden
- Fernseher über das Netzwerk wecken
- Lichtstreifen, Drucker, Receiver und weitere Geräte
- Android Auto

## In Bearbeitung

- [Urlaubsschalter](https://github.com/Dness5304/home-assistant-automationen/blob/main/anleitungen/urlaubsschalter.md): schaltet im Moment auch Dinge ab, die an bleiben sollen, und bleibt deshalb aus, bis er korrigiert ist
- Gesichtserkennung an der Videoklingel (Reolink + Frigate + Home Assistant + Alexa): Grundaufbau läuft schon (Trainingsfotos aus Immich mit Frigate verknüpft, Home Assistant und Alexa nennen erkannte Personen wie „Max Mustermann steht vor der Tür“), Feinschliff und eine geplante Postboten-/Paketdienst-Erkennung über ein lokales Bildmodell kommen nach dem Urlaub – die Anleitung zum Nachbauen auf GitHub ist dafür noch nicht vollständig
- [Fahrtenbuch](https://github.com/Dness5304/home-assistant-automationen/blob/main/anleitungen/fahrtenbuch.md)
- Foto-Sortierer: weitere Stufen nach der ersten
- DNS mit Werbefilter
- Fire TV von unnötigen Apps befreien
- Rezepte für die eigenen Küchengeräte
- Recherche, die sich selbst weiterführt
- Haus-Bereich im 3D-Gehirn

## Geplant

- Waschmaschine im Dashboard
- Sprachgerät
- Karte für den Standortverlauf
- Dokumentenablage mit Paperless-ngx
- Lokale KI-Modelle vergleichen, um ganz ohne Cloud-KI auszukommen

Fragen oder bessere Ideen? Gern als Issue.
