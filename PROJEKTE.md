# Alle Projekte auf einen Blick

Mein Zuhause mit Home Assistant und einem eigenen KI-Gehirn auf dem NAS. Stand: 30.12.2026.

**Ausführliche A-bis-Z-Übersicht (mit Erklärung, wofür und warum jeder Baustein gebaut wurde):**
- [SYSTEM_UEBERSICHT.pdf](https://github.com/Dness5304/ki-gehirn-nas/blob/main/SYSTEM_UEBERSICHT.pdf) (zum Lesen oder Herunterladen)
- [SYSTEM_UEBERSICHT.md](https://github.com/Dness5304/ki-gehirn-nas/blob/main/SYSTEM_UEBERSICHT.md) (direkt auf GitHub)

## Die fünf Repos

| Repo | Inhalt |
|---|---|
| [KI-Gehirn auf dem NAS](https://github.com/Dness5304/ki-gehirn-nas) | Aufbau mit Obsidian, Ollama und eigenem Chat, dazu Anleitungen und komplette System-Übersicht |
| [3D-Gehirn als Demo](https://github.com/Dness5304/gehirn-3d-demo) | Notizen als 3D-Netz zum Ausprobieren, mit erfundenen Daten. [Demo öffnen](https://dness5304.github.io/gehirn-3d-demo/) |
| [Home-Assistant-Automationen](https://github.com/Dness5304/home-assistant-automationen) | Automationen zum Kopieren und Anleitungen |
| [Fire TV Cube](https://github.com/Dness5304/fire-tv-cube-home-assistant) | Dashboard auf dem Fernseher |
| [Immich Foto-Upload](https://github.com/Dness5304/immich-foto-upload) | eigene Fotosammlung auf dem NAS |

## Läuft schon

**KI-Gehirn & Regeln**
- Notizen in Obsidian als einfache Textdateien (auch im Browser über Docker erreichbar)
- Pflicht-Startprotokoll (`gehirn-ki-start`), Grundgesetz mit 3-Stufen-Ampel (Grün / Gelb / Rot) und feste Aufgabenteilung zwischen Haupt-KIs und Fachbots
- Quellenpflicht mit Datum, 6-Monats-Prüffrist, Verlaufs-/Lektionen-Bereiche und `[Überholt]`-Markierung statt Löschen
- Eigenes Chat-Fenster mit vier Bereichen: Gehirn, Recht, Pflege und Privat
- Fragen per Mikrofon stellen (Whisper) und Antworten vorlesen lassen, beides lokal
- Suche nach Bedeutung (`markdown-vault-mcp`) und Antworten über lokale Modelle (Ollama)
- Recherche-Dienst mit fester Liste erlaubter öffentlicher Quellen (Gesetze, Hersteller-Dokus, Wikipedia); nächtliche Funde nur als ungeprüfter Entwurf
- Privat-Tresor im Chat, mit AES-256 verschlüsselt und per PIN geschützt
- Selbstwachsende 3D-Ansicht mit 10 festen Haupt-Galaxien, Unternetzen, farbigen Querverbindungs-Synapsen, Live-Signalen aus Home Assistant und automatischen Galaxie-Vorschlägen ab 5 ähnlichen Notizen (erst nach Freigabe)
- Hintergrunddienste: Bibliothekar (Register/Katalog bei Änderungen), Nachtpflege (03:20), Widerspruchs- & Intelligenz-Check (03:35), monatliche Ordnung, wöchentliche Verbesserungsvorschläge und lokales Technik-Git für neutrale Technikdateien
- Kurzer System-Steckbrief: wird jede Nacht automatisch gebaut und beim KI-Start immer mitgeliefert, damit die KIs in langen Chats nichts vergessen (seit 29.12.2026)

**Desktop-Eingangsordner & Dokumenten-Helfer (lokal per Syncthing)**
- **Scans KI:** automatische lokale Texterkennung (OCR), Einordnung nach Schlüsselwörtern und Ablage nach festem Namensschema; unklare Fälle melden sich am PC per Fenster „Scan prüfen“
- **Rechnungen KI:** lokaler Eingangsdienst prüft auf Rechnungsmerkmale und Dubletten (nur Hinweis, keine automatische Buchung)
- **Kontoauszüge KI:** lokaler Bank-PDF-Dienst und stündliche Finanzautomatik mit Banking4-Kategorienabgleich nach 5 festen Regeln
- **Rezepte KI:** passt Rezeptdateien alle 10 Minuten automatisch an die eigenen Küchengeräte an und legt sie in Mealie ab

**NAS & Betrieb**
- Umzug auf ein UGREEN DXP6800 Pro (RAID 1 + 6-TB-USB-Platte)
- Tailscale für den Fernzugriff (inkl. Exit-Node-Freigabe) und DuckDNS
- Tägliche Überwachung per System-Wächter ohne KI (06:15), Container-Watchdog und wöchentlicher Spook- & HA-Check (sonntags 06:00)
- Automatische Sicherung des Gehirns auf USB mit Rückspieltest und Prüfsummenvergleich (sonntags)
- Sichere Immich-Auto-Updates (mit DB-Backup) und wöchentliche Container-Updates am Sonntag
- Fotos mit Immich, Filme mit Plex, Rezepte mit Mealie
- Mail-Sortierer mit Rspamd, Redis und Phishing-Erkennung (mehrere Postfächer, löscht nichts ungewollt)
- Foto-Sortierer, der in Immich Alben nach Ort und Reise anlegt (Stufe 1 seit 28.12.2026)

**Haus**
- [Home Assistant mit Dashboard für Handy, Tablet und Fernseher](https://github.com/Dness5304/home-assistant-automationen/blob/main/anleitungen/dashboard.md)
- [Fire TV Cube öffnet das Dashboard beim Einschalten](https://github.com/Dness5304/fire-tv-cube-home-assistant)
- Tägliche HA-Sicherung und nächtliche Updates nur mit aktuellem Backup
- Kaffeemaschine startet passend zum ersten Termin
- Strom von Waschmaschine und Trockner lokal gemessen (LocalThings statt Hersteller-Cloud)
- [Videoklingel mit Push und Ansage](https://github.com/Dness5304/home-assistant-automationen/blob/main/anleitungen/klingel.md)
- Lokale Sprachsteuerung
- Luftreiniger ohne Cloud eingebunden
- Fernseher über das Netzwerk wecken
- Lichtstreifen, Drucker, Receiver und weitere Geräte
- Android Auto
- Meldung beim Wegfahren nennt die Geräte, die noch an sind, und schaltet per Knopf nur diese aus (seit 29.12.2026)

## In Bearbeitung

- [Urlaubsschalter](https://github.com/Dness5304/home-assistant-automationen/blob/main/anleitungen/urlaubsschalter.md): schaltet im Moment auch Dinge ab, die an bleiben sollen, und bleibt deshalb aus, bis er korrigiert ist
- Gesichtserkennung an der Videoklingel (Reolink + Frigate + Home Assistant + Alexa): Grundaufbau läuft schon (57 Personen / 455 Trainingsfotos aus Immich mit Frigate verknüpft, Home Assistant und Alexa nennen erkannte Personen wie „Max Mustermann steht vor der Tür“), Feinschliff und eine geplante Postboten-/Paketdienst-Erkennung über ein lokales Bildmodell kommen nach dem Urlaub. Die Anleitung zum Nachbauen auf GitHub ist dafür noch nicht vollständig.
- [Fahrtenbuch](https://github.com/Dness5304/home-assistant-automationen/blob/main/anleitungen/fahrtenbuch.md) (Praxistest & Backup-Timer offen)
- Foto-Sortierer: weitere Stufen nach der ersten
- Banking4-Feinabgleich der offenen Kategorien
- Rezepte-KI für die eigenen Küchengeräte weiter ausbauen
- DNS mit Werbefilter
- Fire TV von unnötigen Apps befreien
- Recherche, die sich selbst weiterführt
- Haus-Bereich im 3D-Gehirn

## Geplant

- Dokumentenablage mit Paperless-ngx (ab Januar 2027, Anbindung an die Gehirn-Suche vorbereitet)
- Lokaler Handy-KI-Helfer (Open WebUI + Bildmodell über Tailscale für unterwegs)
- Zweite Foto-Sicherung außer Haus
- Waschmaschine im Dashboard steuern
- Eigenes Sprachgerät und Wandtablet für Home Assistant
- Karte für den Standortverlauf
- Wiedervorlage bei Fristen und Fehler-Zähler (Regel-Vorschlag ab dem 3. gleichen Fehler) in der Gehirn-Pflege
- Lokale KI-Modelle vergleichen und Hardware-Ausbau prüfen (RAM vs. kleine GPU), um langfristig ohne Cloud-KI auszukommen

Fragen oder bessere Ideen? Gern als Issue.
