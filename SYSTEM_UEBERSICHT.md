# Vollständige System-Übersicht (A bis Z)

**Stand: 30.12.2026** (lebende Übersicht, wird laufend ergänzt).  
*(Hinweis: Alle Angaben sind anonymisiert. Persönliche Namen, Adressen, Zugangsdaten, interne Adressen und Kontodaten sind bewusst entfernt.)*

---

## 1. Grundidee: Warum dieses System?

Ich möchte mich langfristig von teuren KI-Abos lösen und so viel wie möglich lokal auf eigener Hardware im Heimnetz erledigen. Alle Notizen, Regeln, Fotos, Dokumente und Automationen sollen bei mir liegen, lesbar auch ohne eine bestimmte App oder Cloud-KI.

Der zentrale Grundpfeiler ist ein eigenes **KI-Gehirn** auf dem NAS: ein gemeinsames Wissensarchiv, das jede heutige und künftige KI zuerst lesen und nach getaner Arbeit wieder aktualisieren muss, damit nichts doppelt erklärt werden muss und Wissen nicht in alten Chats verloren geht.

---

## 2. Hardware & Grundaufbau

| Baustein | Wofür / Warum gebaut | Status |
|---|---|---|
| **UGREEN NASync DXP6800 Pro** | Zentraler Heimserver für Docker, Home Assistant, KI-Gehirn, Fotos und Medien. Intel Core i5-1235U (10 Kerne, 12 Threads, Intel Iris Xe), 32 GB DDR5 RAM (aufrüstbar bis 64 GB), 6 Einschübe (aktuell 2 × 2 TB im RAID 1), 2 × M.2 und 1 × PCIe x4 frei, 2 × 10-Gbit-LAN. | Läuft |
| **USB-Sicherungsplatte (6 TB)** | Lokales Ziel für automatische Sicherungen des Gehirns mit anschließendem Rückspieltest. | Läuft |
| **Home Assistant (VM auf dem NAS)** | Zentrale Steuerung für das gesamte Zuhause, getrennt vom Host-System (2 Kerne, 4 GB RAM, 45 aktive Automationen). | Läuft |
| **Tailscale (inkl. Exit-Node)** | Sicherer Zugriff von unterwegs ohne offene SSH-Ports. Seit 25.12.2026 zusätzlich als Exit-Node freigegeben, um im Ausland über den eigenen Anschluss zu surfen (Praxistest unterwegs steht noch aus). | Läuft (Exit-Node im Test) |
| **DuckDNS** | Feste Adresse von außen für gezielt freigegebene Dienste (Home Assistant, Immich, Plex, NAS-Oberfläche). | Läuft |

---

## 3. Das KI-Gehirn als Grundpfeiler

Das Gehirn besteht aus normalen Obsidian-Markdown-Dateien, aufgeteilt in feste Bereiche (`00_Regeln`, `01_Gedaechtnis`, `02_Aufgaben`, `03_Verlauf`, `04_Themen`). Jede Datei gehört mir und lässt sich in jedem Texteditor öffnen.

| Baustein | Wofür / Warum gebaut | Status |
|---|---|---|
| **Pflicht-Startprotokoll (`gehirn-ki-start`)** | Liefert jeder KI beim Start automatisch das Grundgesetz und alle neuen Einträge aus dem Gehirn-Log seit der letzten Lesemarke (`fetch` / `ack`), damit mehrere KIs auf demselben Stand bleiben. Seit 29.12.2026 liefert es zusätzlich einen kurzen System-Steckbrief mit, eine Zeile pro Baustein mit Stand, Zweck und Grund. | Läuft |
| **Grundgesetz & 3-Stufen-Ampel** | Klare Grenzen für alle KIs: **Grün** (lesen, prüfen, vorschlagen), **Gelb** (Wissen pflegen und kleine sichere Korrekturen mit kurzer Rückmeldung), **Rot** (nur mit ausdrücklichem Ja im Einzelfall: Nachrichten, Käufe, Löschen, Sicherheit/Router, Schlösser/Alarm, neue Konten, Bots, Plugins oder Installationen). | Läuft |
| **Schutz vor alten oder falschen Angaben** | Jede neue Information braucht Quelle und Datum. Es gilt eine 6-Monats-Prüffrist. Überholte Stände werden nicht heimlich gelöscht, sondern mit Datum als `[Überholt]` markiert (Verlauf von Anfang bis heute bleibt sichtbar). Gelesen wird immer nur die gültige Live-Fassung, nie Archiv oder Kopien. | Läuft |
| **Verlauf, Lektionen & Aufgaben** | Eigene Bereiche halten fest, wann etwas gebaut wurde, welche Fehler auftraten, wie sie gelöst wurden und welche Ideen noch offen sind. | Läuft |
| **Aufgabenteilung & Fachbots** | Mehrere KIs teilen sich die Arbeit nach Stärken (Architektur/Live-Integration vs. 3D/Grafik) und nutzen spezialisierte Fachbots (z. B. Laptop-Pflege, TV-/Stick-Aufräumen, Reisesuche, Nachrichten-Entwürfe, Video-Download) mit fester Übergabe-Regel. | Läuft |
| **Bibliothekar (`gehirn-bibliothekar`)** | Hintergrunddienst, der Register und Katalog automatisch aktualisiert, sobald sich Dateien im Gehirn ändern. | Läuft |
| **Technik-Git** | Lokale Versionsverwaltung für neutrale Technik- und Konfigurationsdateien (ohne Cloud, ohne private Daten). Läuft täglich vor und nach der Nachtpflege, ersetzt aber kein Backup. | Läuft |

---

## 4. Die selbstwachsende 3D-Ansicht

Die 3D-Ansicht stellt das gesamte Wissensarchiv im Browser als dreidimensionales Sternen- und Galaxien-Netz dar, weil normale Ordnerstrukturen bei vielen Querverbindungen schnell unübersichtlich werden.

| Baustein | Wofür / Warum gebaut | Status |
|---|---|---|
| **10 feste Haupt-Galaxien** | Feste Grundordnung: Start, Familie, Haus & Technik, Küche & Rezepte, Bots & KI, Regeln & Ordnung, Finanzen, Verlauf & Berichte, Archiv & Migration, Aufgaben & Planung. | Läuft |
| **Unternetze & farbige Synapsen** | Innerhalb der Galaxien wachsen Unternetze frei. Querverbindungen zwischen verschiedenen Galaxien werden als Synapsen mit Farbverlauf zwischen den beiden Themenfarben sichtbar. | Läuft |
| **Automatisches Wachstum (Vorschlags-Modus)** | Erkennt die monatliche Ordnungsprüfung 5 oder mehr zusammengehörige Notizen zu einem neuen Thema, schlägt sie automatisch eine neue Haupt-Galaxie vor. Angelegt wird sie erst nach meinem Ja, damit nichts doppelt entsteht. Ein Nein bleibt gemerkt. | Läuft |
| **Live-Ereignisse aus Home Assistant** | Bestimmte Ereignisse aus dem Haus (z. B. Klingeln oder ein Geräteausfall) lassen die passende Stelle im 3D-Netz kurz aufleuchten. Das Gehirn schaltet dabei bewusst nichts in Home Assistant. | Läuft |
| **Haus-Bereich im 3D-Gehirn** | Erweiterte Darstellung rund um das Zuhause direkt in der 3D-Ansicht. | In Bearbeitung |

---

## 5. Chat, Sprache, Suche & Privat-Tresor

| Baustein | Wofür / Warum gebaut | Status |
|---|---|---|
| **Gehirn-Chat (4 Bereiche)** | Chat-Fenster direkt in der 3D-Ansicht mit getrennten Bereichen: **Gehirn** (eigene Notizen), **Recht** (eigener Rechtsordner plus bei Bedarf `gesetze-im-internet.de`), **Pflege** (eigener Pflegeordner) und **Privat** (nur bei entsperrtem Tresor). | Läuft |
| **Lokale Modelle (Ollama)** | Beantwortet Fragen komplett lokal auf dem NAS (aktuell u. a. `gemma4:e4b` für Chat und Prüfungen, `qwen2.5:7b` für den Mail-Sortierer; für Bildaufgaben liegt `qwen2.5vl:7b` bereit). | Läuft |
| **Sprache rein & raus (Whisper + Browser)** | Fragen per Mikrofon werden lokal über Whisper zu Text verarbeitet; Antworten liest der Browser auf Wunsch direkt vor. | Läuft |
| **Semantische Suche (`markdown-vault-mcp`)** | Findet Notizen nicht nur nach exakten Wörtern, sondern nach Bedeutung. | Läuft |
| **Recherche-Dienst (`recherche-worker`)** | Darf bei Bedarf gezielt in einer festen Liste öffentlicher Quellen nachschlagen (z. B. offizielle Dokumentationen von Home Assistant, Ollama, Immich, Docker sowie Wikipedia). Andere Seiten sind gesperrt. Nächtliche Funde landen nur als `[Nicht geprüft]`-Entwurf. | Läuft (Ausbau in Arbeit) |
| **Privat-Tresor (AES-256 + PIN)** | Verschlüsselter Bereich im Chat für Passwörter, Tokens und Zugangsdaten (mit Dienst, Benutzername und Zweck). Normale Notizen und die normale Suche kommen dort nicht hinein. | Läuft |
| **Entwürfe statt Direkt-Speichern** | Antworten aus dem Chat werden nicht blind ins Archiv geschrieben, sondern als Entwurf abgelegt und erst nach Freigabe übernommen. | Läuft |

---

## 6. Nachtpflege, Sicherung & System-Wächter

Alle Wartungsjobs laufen automatisch per systemd-Timer auf dem NAS:

| Zeitplan | Dienst | Wofür / Warum gebaut | Status |
|---|---|---|---|
| **Laufend** | Container-Watchdog | Beobachtet Statuswechsel der Docker-Container und meldet Ausfälle. | Läuft |
| **Täglich 03:20** | Nachtpflege | Prüft Links, aktualisiert Plattenstatus und Dokumenten-Index, sichert Stände im Technik-Git, baut die 3D-Ansicht neu und schreibt den Nachtpflege-Bericht. Löscht niemals Dateien. | Läuft |
| **Täglich 03:35** | Gehirn-Intelligenz | Lokales Modell prüft Notizen auf Widersprüche, Entitäten und veraltete Angaben. | Läuft |
| **Täglich 06:15** | System-Wächter (Notfall-Check) | Schneller Check komplett ohne KI: prüft Home Assistant, alle Container, RAID, Festplatten, Regeldateien und fehlgeschlagene SSH-Logins. | Läuft |
| **Sonntags 04:10** | Gehirn-Sicherung + Rückspieltest | Sichert das Gehirn auf die USB-Platte (30 Stände), packt die Sicherung direkt probeweise wieder aus und vergleicht Prüfsummen Datei für Datei. | Läuft |
| **Sonntags 04:30** | Verbesserungsvorschläge | Lokales Modell sammelt wöchentlich Vorschläge in einer eigenen Datei, ohne Notizen anzufassen. | Läuft |
| **Sonntags 04:45** | Immich Auto-Update | Sichere Minor-/Patch-Updates für Immich inklusive vorherigem Datenbank-Backup. | Läuft |
| **Sonntags 05:30** | Container-Updates | Kontrollierte Updates der eigenen Docker-Stacks. | Läuft |
| **Sonntags 06:00** | Wöchentlicher Spook- & HA-Wächter | Nur lesender Wochencheck für Home Assistant, schreibt Bericht nach `HA_Systemcheck.md`. | Läuft |
| **Monatlich (1. d. M.)** | Gehirn-Ordnung | Monatliche Strukturprüfung per Ollama, inkl. Galaxie-Vorschlägen ab 5 ähnlichen Notizen. | Läuft |

---

## 7. Desktop-Eingangsordner, Scans, Finanzen & Rezepte

Auf dem PC gibt es vier synchronisierte Eingangsordner (per Syncthing mit dem NAS verbunden): **Scans KI**, **Rechnungen KI**, **Kontoauszüge KI** und **Rezepte KI**. Alles wird lokal auf dem NAS verarbeitet, keine Dokumentinhalte wandern in eine Cloud.

| Baustein | Wofür / Warum gebaut | Status |
|---|---|---|
| **Scan-Dienst (`scan-pruefen`, alle 2 Min.)** | Liest PDFs und Bilder lokal per Texterkennung (OCR), ordnet eindeutige Dokumente anhand von Schlüsselwörtern automatisch in feste Zielordner (Pflege, Recht, Dokumente) nach dem Schema `TT-MM-JJJJ_Firma_Thema` ein. Fotos mit viel Text bekommen zusätzlich ein durchsuchbares PDF. Die Desktop-Kopie wird 24 Stunden nach Ablage aufgeräumt; unklare Fälle bleiben liegen und melden sich am PC per Fenster „Scan prüfen“. | Läuft |
| **Dokumenten- & Rechnungs-Eingang (`structured-intake`, alle 3 Min.)** | Prüft die KI-Eingänge inklusive Unterordner auf Rechnungsmerkmale und Dubletten (erst nach zwei unveränderten Beobachtungen). Rechnungserkennung ist bewusst nur ein Hinweis, keine automatische Buchung. | Läuft |
| **Bank-PDF-Dienst & Finanzautomatik (`bank-pdf-intake`, `gehirn-finanz`, stündlich)** | Liest neue Kontoauszugs-PDFs lokal und gleicht Kategorien nach 5 festen Banking4-Regeln ab (u. a. Trennung von laufender Lebenshaltung und Überträgen/Kartenausgleich, Markierung unklarer Posten, keine steuerliche Wertung). | Läuft (Feinabgleich offen) |
| **Rezepte-KI (`rezepte-ki`, alle 10 Min.)** | Nimmt Rezeptdateien aus `Rezepte KI`, passt sie automatisch an die eigenen Küchengeräte an (z. B. Thermomix, Heißluftfritteusen) und legt sie direkt in Mealie ab. | Läuft (Ausbau in Arbeit) |

---

## 8. Weitere Dienste auf dem NAS

| Baustein | Wofür / Warum gebaut | Status |
|---|---|---|
| **Immich** | Eigene Fotosammlung als Ersatz für Cloud-Fotodienste, mit Gesichtserkennung über Intel OpenVINO (eingebaute Grafik). | Läuft |
| **Foto-Sortierer (`fotosortierer`)** | Legt in Immich seit 28.12.2026 automatisch Alben nach Ort und Reise an. Weitere Sortierstufen folgen. | Läuft (Stufe 1) |
| **Plex** | Medienserver für Filme und Serien (mit Lifetime-Pass), auch für den einfachen Zugriff aus der Familie von außen. | Läuft |
| **Mealie** | Eigene Rezeptverwaltung auf dem NAS, bewusst per Link lesbar für Kochbücher und Rezepte. | Läuft |
| **Mail-Sortierer (`mailsorter` + Rspamd + Redis)** | Sortiert stündlich mehrere Postfächer lokal, prüft zuerst auf Betrug/Phishing (getrennt von „Prüfen“) und löscht nichts ungewollt. | Läuft |
| **Obsidian im Browser** | Ermöglicht das Lesen und Bearbeiten des Wissensarchivs von jedem Gerät ohne lokale App-Installation. | Läuft |

---

## 9. Smart Home, Klingel & Alltag

| Baustein | Wofür / Warum gebaut | Status |
|---|---|---|
| **Dashboards (Handy, Tablet, TV)** | Drei eigene Home-Assistant-Dashboards, darunter eine TV-Ansicht über den Fire TV Cube, die beim Einschalten automatisch startet. | Läuft |
| **Videoklingel + Gesichtserkennung (Reolink + Frigate + Immich + Alexa)** | Kein Dauerstream (schont den Klingel-Akku). Ein Sync-Skript hat 57 Personen mit 455 Trainingsfotos aus Immich nach Frigate übertragen. Beim Klingeln prüft Home Assistant das Bild: ab 80 % Sicherheit wird der Name als Handy-Push, Fire-TV-Popup und Alexa-Ansage (Wohnzimmer & Bad) ausgegeben. | Grundaufbau läuft; Feinschliff & Postboten-Idee offen |
| **Strommessung Waschmaschine & Trockner (LocalThings)** | Lokale Strommessung ohne Hersteller-Cloud nach dem Ende der alten Cloud-Anbindung. | Läuft (Steuerung im Dashboard geplant) |
| **Kaffeemaschine (Siemens IQ9)** | Startet automatisch passend zum ersten Termin im Kalender (mit Zeitgrenze, damit sie abends nicht ungewollt anläuft). | Läuft |
| **Wohnzimmer, Licht & Geräte** | Samsung-TV lokal über Netzwerk wecken, Receiver, Wohnzimmer-Lichtstreifen (starten 15 Min. vor Sonnenuntergang und dimmen sanft hoch), Dyson-Luftreiniger lokal ohne Cloud, Drucker. | Läuft |
| **Lokale Sprachsteuerung & Android Auto** | Grundfunktionen lokal per Sprache sowie Anbindung von Home Assistant an Android Auto. Seit 29.12.2026 nennt die Meldung beim Wegfahren die Geräte, die noch an sind, und schaltet per Knopf nur diese aus. | Läuft |
| **Automationen- & HA-Sicherung** | Tägliche HA-Sicherung um 04:00 Uhr (3 Stände); nächtliche Updates laufen nur, wenn ein frisches Backup da ist. | Läuft |
| **Lokales Fahrtenbuch** | Zeichnet Fahrten lokal in Home Assistant auf, ohne sie in eine Cloud zu schreiben. | In Bearbeitung (Praxistest & Timer offen) |
| **Urlaubsschalter** | Soll bei Abwesenheit gezielt Verbraucher abschalten; schaltet aktuell noch Dinge ab, die an bleiben sollen, und bleibt bis zur Korrektur aus. | In Bearbeitung |
| **Smartes Türschloss (Nuki)** | Vorhanden, aber nach Ampel-Regel bewusst noch gesperrt und nicht automatisiert. | Gesperrt / offen |

---

## 10. Was noch nicht gut läuft (ehrlicher Stand)

- **Cloud-KIs noch nötig:** Beim Bauen neuer Funktionen und bei kniffligen Fragen kommen die kleinen lokalen Modelle noch nicht an große Cloud-KIs heran.
- **Tempo im lokalen Chat:** Ohne eigene Grafikkarte läuft alles auf Prozessor und eingebauter Grafik. Antworten dauern manchmal spürbar.
- **KI-Vergesslichkeit trotz Regeln:** Selbst mit Pflicht-Regeln antworten Cloud-KIs in langen Gesprächen noch zu oft aus ihrem Kurzzeitgedächtnis statt zuerst live ins Gehirn zu schauen. Seit 29.12.2026 bekommt deshalb jede KI beim Start einen kurzen System-Steckbrief mitgeliefert. Ob das reicht, beobachte ich noch.
- **Nachbau-Anleitungen auf GitHub:** Noch nicht alle Bausteine (z. B. die Klingel-Gesichtserkennung) haben schon eine fertige Schritt-für-Schritt-Anleitung.

---

## 11. Geplante Projekte & nächste Ideen

- **Postboten- & Paketdienst-Erkennung an der Klingel:** Wenn Frigate keine bekannte Person erkennt, prüft das lokale Bildmodell (`qwen2.5vl:7b`) das Klingelbild auf Paket oder Paketdienst-Kleidung und meldet es per Alexa.
- **Paperless-ngx:** Zentrale Dokumentenablage ab Januar 2027 (Anbindung an die Gehirn-Suche ist schon vorbereitet, noch aus).
- **Lokaler Handy-KI-Helfer (Open WebUI + `qwen2.5vl:7b` über Tailscale):** Unterwegs Schilder oder Kassenbons abfotografieren, übersetzen und Währungen umrechnen.
- **Zweite Foto-Sicherung außer Haus:** Zusätzliches Offsite-Backup für die Fotosammlung.
- **Festplatten-Tausch & Hardware-Ausbau:** Größere Platten je nach Preisentwicklung; später Prüfung, ob eine kleine Grafikkarte (PCIe) oder mehr RAM mehr für lokale Modelle bringt.
- **Weitere Smart-Home-Bausteine:** DNS mit Werbefilter, Fire TV von unnötigen Apps befreien, Waschmaschine im Dashboard, eigenes Sprachgerät, Karte für Standortverlauf, Wandtablet für Home Assistant.
- **Verbesserte Gehirn-Pflege:** Automatische Wiedervorlage bei Fristen, Fehler-Zähler (ab dem 3. gleichen Fehler Regel-Vorschlag).

---

## 12. GitHub-Repos & Demo

- **Haupt-Repo (KI-Gehirn & Anleitungen):** https://github.com/Dness5304/ki-gehirn-nas
- **Projekt-Übersicht:** https://github.com/Dness5304/ki-gehirn-nas/blob/main/PROJEKTE.md
- **3D-Gehirn-Demo (erfundene Daten):** https://dness5304.github.io/gehirn-3d-demo/
- **Home-Assistant-Automationen:** https://github.com/Dness5304/home-assistant-automationen
- **Fire TV Cube Dashboard:** https://github.com/Dness5304/fire-tv-cube-home-assistant
- **Immich Foto-Upload:** https://github.com/Dness5304/immich-foto-upload
