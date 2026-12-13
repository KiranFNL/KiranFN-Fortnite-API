# KiranFN Fortnite API

Die **KiranFN API** ist eine zentrale Fortnite-API, die verschiedene Spieldaten über eine einheitliche Schnittstelle bereitstellt. Sie bietet Zugriff auf AES-Schlüssel und PAK-Informationen sowie Fortnite-Cosmetics, Emergency-Mitteilungen, aktuelle News und CDN-Bild-URLs.

## API-Basis-URL

```text
https://kiranfn-api.pages.dev/api/v1
```

## Endpunkte

### 1. AES

```http
GET /aes
```

Liefert Fortnite-AES-Daten, darunter den Main Key und dynamische Schlüssel für `.pak`-Dateien.

Die dynamischen Schlüssel enthalten:

- `pakname` – Name der `.pak`-Datei
- `aesKey` – AES-Schlüssel
- `pakGuid` – GUID der PAK-Datei

### 2. Cosmetics

```http
GET /cosmetics
```

Stellt Fortnite-Cosmetics-Daten bereit.

### 3. Emergency

```http
GET /emergency
```

Stellt Fortnite-Emergency-Daten bereit.

### 4. News

```http
GET /news
```

Stellt aktuelle Fortnite-News bereit.

### 5. CDN Image URLs

```http
GET /url
```

Liefert eine zusammengeführte Liste der gefundenen Fortnite-CDN-Bild-URLs.

## Übersicht

| Endpunkt     | Funktion               |
| ------------ | ---------------------- |
| `/aes`       | AES- und PAK-Daten     |
| `/cosmetics` | Fortnite-Cosmetics     |
| `/emergency` | Emergency-Mitteilungen |
| `/news`      | Fortnite-News          |
| `/url`       | Fortnite-CDN-Bild-URLs |

## Verwendung

Alle Endpunkte verwenden dieselbe API-Basis-URL:

```text
https://kiranfn-api.pages.dev/api/v1
```

Die gewünschten Daten können durch einen HTTP-GET-Aufruf des jeweiligen Endpunkts abgerufen werden.

**Projekt:** KiranFN API
**Kategorie:** Fortnite API
