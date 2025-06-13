# IPERKA-Dokumentation

## I – Informieren

Unser Auftrag ist es, eine Web-Applikation zu entwickeln, mit der Geschäftsreisen geplant und verwaltet werden können. Die Anwendung trägt den Namen **BusinessTrips App** und wird im Rahmen eines schulischen Projekts im Modul 431 (Projektmethodik) umgesetzt.

### Ziel der Applikation

Die App richtet sich an **Mitarbeitende**, die Geschäftsreisen planen oder daran teilnehmen. Sie soll folgende Funktionen ermöglichen:

- Reisen erfassen und auf einer separaten Seite anzeigen  
- Spesen eingeben, die automatisch berechnet und separat dargestellt werden  
- Für jede Reise soll die Anzahl der teilnehmenden Mitarbeitenden ersichtlich sein

### Rahmenbedingungen

- **Projektdauer:** 6 Wochen  
- **Teamarbeit:** 2 Personen  
- **Projektart:** Schulprojekt mit Bewertung nach IPERKA  
- **Abgabe:** Dokumentation und Präsentation

### Verwendete Technologien

- **Frontend:** React, Vite, CSS  
- **Backend:** Java Spring Boot, REST API  
- **Testing & Tools:** Postman, GitHub, GitHub Pages, GitHub Projects  
- **Design:** draw.io / Figma für Wireframes und UI-Planung

---

## P – Planen

### Projektziel

Das Ziel ist die Umsetzung einer funktionsfähigen Web-Applikation zur Verwaltung von Geschäftsreisen. Die App ermöglicht das **Planen, Buchen und Verwalten von Trips**, das **Erfassen von Spesen** sowie das **Anzeigen von Teilnehmern**. Zusätzlich werden **gebuchte Reisen und Spesen separat dargestellt**.

### User-Stories

1. **Als Benutzer** möchte ich Geschäftsreisen erstellen können, damit sie mir auf einer separaten Übersichtsseite angezeigt werden.  
2. **Als Benutzer** möchte ich Spesen erfassen, damit diese automatisch berechnet und auf einer eigenen Seite dargestellt werden.  
3. **Als Benutzer** möchte ich für jede Geschäftsreise die Anzahl der teilnehmenden Mitarbeitenden sehen, damit ich weiss, wie viele Personen beteiligt sind.

### Wichtige Funktionen (Features)

- Geschäftsreisen buchen (CRUD)  
- Spesen erfassen und anzeigen  
- Teilnehmeranzahl pro Trip anzeigen  
- Übersicht der gebuchten Trips  
- Separate Ansicht für Spesenverwaltung

### Team und Aufgabenverteilung

| Aufgabe                        | Lysandro        | Selina                  |
|-------------------------------|-----------------|--------------------------|
| Projektstart & Planung        | ✅ gemeinsam     | ✅ gemeinsam             |
| Frontend                      | 🔲 Grundstruktur | 🟩 Styling & Komponenten |
| Backend                       | 🟨 API, Datenmodell | 🔲 Unterstützung bei Logik |
| Use-Cases und User-Stories    | ✅ gemeinsam     | ✅ gemeinsam             |
| GitHub Setup + Wiki           | ✅ gemeinsam     | ✅ gemeinsam             |
| Tests (Postman, UI)           | ✅              | ✅                      |
| Dokumentation und Präsentation| ✅ gemeinsam     | ✅ gemeinsam             |

---
### Zeitplan (6 Wochen)

| Woche | Ziel                   | Aufgaben                                                                 |
|-------|------------------------|--------------------------------------------------------------------------|
| 1     | Projektstart und Planung | Use-Cases und User-Stories schreiben, Frontend- und Backend-Setup, Wireframes |
| 2     | Grundfunktionen        | CRUD-Funktionen umsetzen, Formulare erstellen und verbinden              |
| 3     | Erweiterungen          | Spesen-Logik, Teilnehmerfunktionen, Verknüpfungen                        |
| 3     | Styling und Doku starten | Design verfeinern (Buttons, Layout), Dokumentation und Präsentation beginnen |
| 4     | Testphase              | REST-Tests mit Postman, UI testen, kleine Korrekturen                    |
| 5 + 6     | Fachgespräch und Präsentation  | Projektabschluss, Live-Demo, Lernjournal, Vorstellung, Fachgespräch                    |

---

## E – Entscheiden

Im Projekt **«BusinessTrips App»** haben wir uns bewusst für bestimmte Funktionen, Technologien und eine klare Zusammenarbeit entschieden.

### Umzusetzende Hauptfunktionen

1. Geschäftsreisen erstellen  
2. Spesen verwalten  
3. Alle Informationen übersichtlich anzeigen  

Diese Funktionen bilden den Kern unserer App und decken die wichtigsten Use-Cases für Mitarbeitende ab.

### Technologieentscheidungen

Wir arbeiten mit **React (Frontend)** und **Spring Boot (Backend)**.  
Einerseits, weil wir mit diesen Technologien bereits erste Erfahrungen gemacht haben, andererseits, weil sie sich gut für Web-Projekte mit Formularen, APIs und Datenverarbeitung eignen und weil unser Lehrer sie als Vorgabe gesetzt hat.

### Rollenverteilung

Die Aufgabenverteilung erfolgte auf Basis unserer Stärken, aber auch mit dem Ziel, dass beide dazulernen. Wir haben gemeinsam besprochen, wer welchen Teil übernimmt:  
**Lysandro** arbeitet verstärkt im Backend und an der Dokumentation, **Selina** kümmert sich mehr um das Frontend und das Design. Trotzdem arbeiten wir an vielen Teilen gemeinsam.

### Arbeitsweise

Wir besprechen regelmässig:
- Was haben wir gemacht?  
- Was steht als Nächstes an?  
- Wo gibt es Probleme und wie können wir sie lösen?  

Diese Form der offenen Kommunikation hilft uns, strukturiert und effizient zu arbeiten.

### Wichtige Grundsätze

Bei der Umsetzung legen wir besonderen Wert auf:
- Einen klaren und verständlichen Aufbau  
- Eine einfache Bedienung für die User  
- Und darauf, dass das Projekt nicht zu überfordernd für uns wird, sondern auch machbar bleibt

---

## R – Realisieren

In der Umsetzungsphase setzen wir unser Projekt Schritt für Schritt technisch um. Dabei achten wir besonders auf Übersichtlichkeit im Code, saubere Trennung von Frontend und Backend und eine benutzerfreundliche Oberfläche.

### Verwendete Tools

- VS Code & WebStorm (Frontend-Entwicklung)  
- IntelliJ (Backend mit Spring Boot)  
- GitHub (Versionsverwaltung, zentrales Repository)  
- Postman (zum Testen der REST-API)  
- Figma (für Design & Wireframes)

### Projektstruktur und Repos

Unser gesamtes Projekt liegt aktuell in **einem Repository**, das aber sauber in zwei Ordner aufgeteilt ist:  
- `/biztrips-before-vite` für das Frontend  
- `/backend` für das Backend  

Dadurch bleibt die Struktur übersichtlich, auch wenn alles im selben Repo ist.

### Bisher umgesetzte Teile

- Das Frontend wurde mit React + Vite aufgesetzt  
- Routing und Seitenstruktur wurden erstellt  
- Ein erstes Grundlayout für die Kartenansicht ist sichtbar und funktional  
- Einfaches Design zur besseren Navigation ist vorhanden

### Skizzen

Unsere Skizzen wurden mit **Figma** erstellt. Sie helfen uns, das UI-Konzept im Voraus zu planen und alle Komponenten strukturiert aufzubauen.

> [Skizzen](https://github.com/SelinaMogicato/Business_Trip_SeLy/wiki/02%E2%80%90Skizze)

### Testdaten

Aktuell verwenden wir die mitgelieferten Projektdaten, haben aber noch keine eigenen erstellt. Diese werden durch eigene Testdaten ersetzt, sobald unser Datenmodell vollständig steht.

---

## K – Kontrollieren

Damit unsere App wie geplant funktioniert, kontrollieren wir regelmäßig den aktuellen Stand und testen die wichtigsten Funktionen.

### API-Tests

Wir verwenden **Postman**, um alle CRUD-Endpunkte im Backend zu testen.

### UI-Tests im Browser

Auch die Benutzeroberfläche wird laufend im Browser überprüft.

### Checklisten und Fortschrittskontrolle

Wir orientieren uns an einer **Checkliste**, in der wir festhalten:
- Was bereits funktioniert  
- Wo es noch Probleme gibt  
- Was noch umgesetzt werden muss  

### Gegenseitige Kontrolle (Code-Review)

Wir prüfen den Code regelmässig gegenseitig, um Fehler frühzeitig zu erkennen und voneinander zu lernen.

### Was tun bei Problemen?

1. Wir besprechen es gemeinsam  
2. Recherchieren über Google oder ChatGPT  
3. Falls nötig, holen wir Hilfe bei unserer Lehrperson

---

## A – Auswerten

Die abschliessende Auswertung unseres Projekts **«BusinessTrips App»** erfolgt gemeinsam mit unserer Lehrperson nach der Abgabe.

Dabei werden wir reflektieren:
- Was besonders gut funktioniert hat  
- Wo es Herausforderungen gab  
- Was wir daraus gelernt haben  
- Und was wir beim nächsten Projekt anders machen würden

