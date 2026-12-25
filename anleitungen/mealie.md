# Rezepte mit Mealie

Mealie läuft als Container auf dem NAS und ist nur im Heimnetz erreichbar. Home Assistant meldet neue Versionen, installiert sie aber nicht.

## Feste Version

```yaml
services:
  mealie:
    image: ghcr.io/mealie-recipes/mealie:v3.32.0
    restart: unless-stopped
    ports:
      - "9925:9000"
    volumes:
      - ./data:/app/data
```

Trage keine `latest` ein. Dann entscheidest du, wann sich etwas ändert.

## Update

1. Container stoppen.
2. Den ganzen Ordner `data` kopieren und die Größe der Datenbank vergleichen.
3. Nur die Versionsnummer im Image ändern und neu starten.
4. Prüfen: `/api/app/about` zeigt die neue Version, die Startseite lädt.

Geht es schief: alte Versionsnummer eintragen und die kopierten Daten zurücklegen.
