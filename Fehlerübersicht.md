# Fehlerübersicht – BMI Calculator API

Diese Seite dokumentiert typische Fehlerfälle der `POST /bmi`-Route und zeigt passende Beispielanfragen sowie Rückmeldungen.

---

## Übersicht der Fehlerfälle

| Fehlerfall               | Statuscode | Beispiel-Request                     |
|--------------------------|------------|--------------------------------------|
| Gewicht fehlt            | 422        | `{ "height": 180 }`                  |
| Höhe ist 0               | 400        | `{ "weight": 78.6, "height": 0 }`    |
| Höhe ist negativ         | 400        | `{ "weight": 70, "height": -180 }`   |
| Ungültiger Datentyp      | 422        | `{ "weight": "abc", "height": 180 }` |
| Komplett leer            | 422        | `{}`                                 |

---

## Beispiel: Fehler "Höhe = 0"

**Request:**
```json
{
  "weight": 78.6,
  "height": 0
}
```

### Response

```json
{
  "detail": "Height must be greater than 0."
}
```

## Wie Fehler erkannt werden

- FastAPI nutzt automatisch Pydantic zur Validierung → Fehlercode 422
- Logik-Fehler (z. B. Höhe = 0) werden im Backend aktiv geprüft → Fehlercode 400

<img width="899" alt="Bildschirmfoto 2025-07-03 um 15 44 28" src="https://github.com/user-attachments/assets/8b178f38-43ff-4a86-b23d-e1ec96f2e679" />

### Fehler: Höhe = 0
**Request-Body:**
```json
{
  "weight": 78.6,
  "height": 0
}
```
Statuscode: 422 Unprocessable Entity
Grund: Das Feld height wurde mit dem Wert 0 übergeben. Da in der Pydantic-Datenklasse height als gt=0 (größer als 0) definiert ist, validiert FastAPI diesen Wert automatisch und gibt einen 422-Fehler zurück – noch bevor die API-Logik ausgeführt wird.

<img width="899" alt="Bildschirmfoto 2025-07-03 um 15 49 17" src="https://github.com/user-attachments/assets/a33a8860-57e6-491d-ab49-5ee29cb06b36" />

### Fehler: Gewicht fehlt
**Request-Body:**
```json
{
  "height": 180
}
```
Statuscode: 422 Unprocessable Entity
Grund: Das Feld weight ist erforderlich, wurde aber nicht übergeben.
FastAPI/Pydantic erkennt automatisch, dass weight fehlt, und gibt einen entsprechenden Validierungsfehler zurück.

### Weitere dokumentierte Fehlerfälle (ohne Screenshot)

Nachfolgend sind weitere typische Eingabefehler aufgelistet, die von der API korrekt behandelt werden. Alle führen zu einem `422 Unprocessable Entity`, da FastAPI/Pydantic die Validierung übernimmt, bevor die eigentliche Logik der Anwendung ausgeführt wird.

---
**Fehler: Höhe fehlt**
```json
{
  "weight": 70
}
```
**Fehler: Gewicht negativ**
```json
{
  "weight": -70,
  "height": 180
}
```
**Fehler: Ungültiger Datentyp**
```json
{
  "weight": "abc",
  "height": 180
}
```
**Fehler: Komplett leerer Body**
```json
{}
```
