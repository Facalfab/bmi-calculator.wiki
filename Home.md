# BMI Calculator – Übersicht

Willkommen zur Dokumentation des **BMI-Rechners** mit FastAPI und Next.js.

Dieses Projekt zeigt, wie man ein einfaches, aber modernes API-Projekt umsetzt, inklusive Fehlerhandling, Frontend-Integration und API-Dokumentation mit Postman.

---

## Inhaltsverzeichnis

- [Projektübersicht](#projektübersicht)
- [Setup & Installation](#setup--installation)
- [API-Endpunkt](#api-endpunkt)
- [Fehlerbehandlung](./API-Fehlerbehandlung)
- [Postman Collection](#postman-collection)
- [Frontend UI (in Arbeit)](#frontend-ui-in-arbeit)

---

## Projektübersicht

- **Backend**: FastAPI mit Pydantic-Validierung und CORS
- **Frontend**: Next.js mit Tailwind CSS
- **Test & Dokumentation**: Postman, GitHub Wiki

---

## Setup & Installation

### Backend starten
```bash
cd backend
uvicorn main:app --reload
```
→ Läuft auf http://localhost:8000
### Frontend starten
```bash
cd frontend/my-project
npm install
npm run dev
```
→ Läuft auf http://localhost:3000

##API-Endpunkt
* URL: POST /bmi
* Body (JSON):
```json
{
  "weight": 70,
  "height": 180
}
```
* Response:
```json
{
  "bmi": 21.6,
  "category": "Normalgewicht"
}
```

## Postman Collection
In der Seite [Fehlerbehandlung](https://github.com/Facalfab/bmi-calculator/wiki/Fehlerübersicht) findest du:

* Alle getesteten Fehlerfälle
* Screenshots aus Postman
* JSON-Beispiele & Statuscodes

