# User Stories & Umsetzung – Business Trips App

## Übersicht

Im Rahmen unseres Projekts **Business Trips App** wurden die folgenden User Stories aus Sicht der Benutzer umgesetzt. Diese Seite dokumentiert die Anforderungen und zeigt, an welchen Stellen im Frontend (React) sie realisiert wurden.

---

## User Story 1: Geschäftsreisen erstellen und anzeigen

### User Story
> *Als Benutzer möchte ich Geschäftsreisen erstellen können, damit sie mir auf einer separaten Übersichtsseite angezeigt werden.*

### Umsetzung
- **Komponente:** `BusinessTripList.js`
  - Holt alle Business Trips mit einer `GET`-Anfrage von `/v1/trips`
  - Darstellung der Reisen in einer Liste oder Tabelle
- **Komponente:** `BusinessTripForm.js`
  - Formular zur Eingabe einer neuen Geschäftsreise
  - Daten werden per `POST` an das Backend gesendet
  - Nach erfolgreicher Erstellung: automatische Aktualisierung der Liste

### Technologien
- React (`useState`, `useEffect`)
- HTTP-Requests mit `fetch` oder `axios`
- Formularvalidierung (Pflichtfelder, Eingabetypen)

---

## User Story 2: Spesen erfassen und berechnen

### User Story
> *Als Benutzer möchte ich Spesen erfassen, damit diese automatisch berechnet und auf einer eigenen Seite dargestellt werden.*

### Umsetzung
- **Komponente:** `ExpenseForm.js`
  - Formular zur Eingabe von Spesen (Betrag, Beschreibung etc.)
  - `POST`-Request an das Backend
- **Komponente:** `ExpenseOverview.js`
  - Holt alle Spesen per `GET` und berechnet automatisch die Gesamtsumme
  - Darstellung als Liste oder Tabelle mit Totalbetrag

### Berechnung
- Summe der Spesen wird dynamisch mit JavaScript berechnet (z. B. mit `reduce()`)

---

## User Story 3: Anzahl Mitarbeitende pro Geschäftsreise

### User Story
> *Als Benutzer möchte ich für jede Geschäftsreise die Anzahl der teilnehmenden Mitarbeitenden sehen, damit ich weiss, wie viele Personen beteiligt sind.*

### Umsetzung
- **Komponente:** `BusinessTripDetails.js` oder Teil von `BusinessTripList.js`
- Anzahl Mitarbeitende wird angezeigt: `"Teilnehmende: X"`
- Daten über Teilnehmende stammen vom Backend (direkt mitgeliefert oder via Beziehung `trip.employees`)

### Backend-Integration
- Verknüpfung: BusinessTrip ↔ Employee (z. B. `employees.length`)
- Falls nötig: zusätzliche `GET`-Anfrage zur Mitarbeitendenliste

---

## Zusammenfassung

Alle User Stories wurden erfolgreich im React-Frontend umgesetzt und mit dem Spring Boot Backend verknüpft. Die Umsetzung erfolgt durch modulare Komponenten, die leicht wartbar und erweiterbar sind.

### Verwendete Komponenten:
- `BusinessTripList.js`
- `BusinessTripForm.js`
- `ExpenseForm.js`
- `ExpenseOverview.js`
- `BusinessTripDetails.js`

> Weitere technische Details und Quellcode sind im Repository ersichtlich.
