# System-Wächter

Ein Skript, das nur liest und sich meldet, wenn etwas kaputtgeht.

## Jeden Morgen um 06:15

Der Notfall-Check dauert unter einer Sekunde und braucht keine KI:

- Antwortet die Home-Assistant-API mit HTTP 200?
- Laufen alle Container, ist keiner `unhealthy`?
- Ist das RAID vollständig (`[2/2] [UU]`)?
- Melden die Platten über SMART Fehler? Wichtig sind `Reallocated_Sector_Ct`, `Current_Pending_Sector` und `Offline_Uncorrectable`.
- Speicherplatz: Warnung ab 85 Prozent, kritisch ab 92 Prozent.

Ist alles in Ordnung, bleibt er still. Beim ersten Fehler gibt es eine Push-Nachricht und eine bleibende Meldung in Home Assistant.

## Sonntags um 06:00

Ein Wochenbericht, den ein lokales Modell über Ollama zusammenfasst.
