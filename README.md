# KiranFN Fortnite API

Die **KiranFN API** ist eine zentrale Fortnite-API, die verschiedene Spieldaten über eine einheitliche Schnittstelle bereitstellt. Sie bietet Zugriff auf AES-Schlüssel und PAK-Informationen sowie Fortnite-Cosmetics, Emergency-Mitteilungen und aktuelle News.

Alle Daten sind über separate Endpunkte abrufbar. Dadurch können Entwickler die gewünschten Informationen einfach in eigene Anwendungen, Discord-Bots oder andere Projekte integrieren.

Die API ist auf Railway gehostet und verwendet eine gemeinsame Basis-URL für alle verfügbaren Endpunkte.

**API-Basis-URL**

```text
https://kiranfn-api.up.railway.app/api/v1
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

Stellt Fortnite-Cosmetics-Daten bereit. Damit können Anwendungen Informationen zu verschiedenen kosmetischen Gegenständen abrufen.

### 3. Emergency

```http
GET /emergency
```

Stellt Fortnite-Emergency-Daten bereit, beispielsweise Informationen zu wichtigen Mitteilungen und Spielereignissen.

### 4. News

```http
GET /news
```

Stellt Fortnite-News-Daten bereit, damit Anwendungen aktuelle Informationen und Neuigkeiten aus Fortnite abrufen können.

---

## Übersicht

| Endpunkt     | Funktion               |
| ------------ | ---------------------- |
| `/aes`       | AES- und PAK-Daten     |
| `/cosmetics` | Fortnite-Cosmetics     |
| `/emergency` | Emergency-Mitteilungen |
| `/news`      | Fortnite-News          |

## Verwendung

Alle Endpunkte verwenden dieselbe API-Basis-URL:

```text
https://kiranfn-api.up.railway.app/api/v1
```

Die gewünschten Daten können durch einen HTTP-GET-Aufruf des jeweiligen Endpunkts abgerufen werden.

**Projekt:** KiranFN API
**Kategorie:** Fortnite API
