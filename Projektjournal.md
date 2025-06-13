# Projektjournal – Business Trips App

## Woche 1 – Projektstart - 23.05.2025

Heute haben wir den Auftrag für das Modul 293 erhalten. Direkt im Anschluss haben wir uns am IPERKA-Modell orientiert und mit der Informationssammlung begonnen. Dabei haben wir gemeinsam Ideen gesammelt und überlegt, welche Funktionen unsere Business Trips App haben soll.

Anschliessend haben wir zusammen die wichtigsten Use Cases bestimmt und daraus unsere User Stories formuliert. Wir wollten eine App bauen, mit der Mitarbeiter ihre Geschäftsreisen verwalten können. Die App soll Meetings, Flüge und Spesen übersichtlich darstellen und bearbeiten lassen. 

Lysandro hat sich um die IPERKA-Dokumentation im GitHub-Wiki gekümmert. Selina hat in der Zwischenzeit das GitHub-Repository erstellt und den Initial Commit gemacht. Sie hat dabei sowohl das Frontend mit React als auch das Backend mit Java Spring Boot grundlegend vorbereitet.

#### Reflexion

Zu Beginn war das Verständnis des Projekts etwas schwierig, da es Verwirrungen bei den Aufträgen gab, ob es jetzt ein Projekt oder zwei sein sollten. Eines für 293 und eines für 431. Es stellte sich heraus, dass man auch beide zusammennehmen kann, was wir auch so umsetzen werden. Durch das gemeinsame Arbeiten und den offenen Austausch im Team konnten wir diese Anfangshürde gut bewältigen. Wir haben von Anfang an die Aufgaben klar aufgeteilt und eine stabile Planung ausgearbeitet, was hoffentlich zu unserem Erfolg beitragen wird.

--- 

## Woche 2 – Grundfunktionen und Erweiterungen – 06.06.2025

Diese Woche haben wir an zwei grossen Themen gearbeitet:

1. **Grundfunktionen**  
   Wir haben die CRUD-Funktionen umgesetzt, die benötigten Formulare erstellt und diese mit dem Backend verbunden.

2. **Erweiterungen**  
   Wir haben die Logik für die Spesen eingebaut, die Teilnehmerfunktionen hinzugefügt und die verschiedenen Entitäten sinnvoll miteinander verknüpft.

Alle geplanten Funktionen konnten wir erfolgreich umsetzen. Selina hat bereits am Wochenende weiter am Code gearbeitet. Lysandro hat die Planung im Wiki fertiggestellt. Heute haben wir unsere Arbeiten zusammengetragen und uns gegenseitig erklärt, wer was wie und wo umgesetzt hat.

Ein weiterer wichtiger Punkt war das Testen der API-Endpunkte mit Postman. Das war ein grosser Aufwand, da wir alle Requests händisch durchgehen mussten. Anschliessend haben wir die Tests in ein JSON-File exportiert, sodass sie in die Abgabe integriert werden können. Dieses File liegt nun in unserem Git-Repository.

Zusätzlich haben wir im Wiki eine eigene Seite erstellt, auf der wir die wichtigsten Funktionen dokumentiert und Screenshots eingefügt haben.

#### Reflexion

Zu Beginn hatten wir ein technisches Problem: Beim Klonen des Repositories konnte Lysandro wegen einer inkompatiblen Java-Version das Projekt nicht pullen. Nachdem wir das Problem gefunden hatten, konnten wir es aber lösen.

Es hat uns viel Spass gemacht zu sehen, wie das Projekt Schritt für Schritt vorankommt. Besonders motivierend war, dass wir dabei vieles aus dem Basislehrjahr anwenden konnten und auch ein wenig experimentieren konnten. Das hat uns ermutigt und motiviert, weiter an der App zu arbeiten.
Wir sind zufrieden mit dem Start und motiviert, die weiteren Schritte strukturiert anzugehen.



---
## Woche 3 – Präsentation und Debugging – 06.06.2025

Am heutigen Tag haben wir mit der Präsentation begonnen. Wir haben ein klares und einheitliches Design für alle Folien festgelegt und auch bereits mit dem Inhalt gestartet.

Im Projekt selbst haben wir mehrere kleinere Probleme gelöst. Eines davon betraf sogenannte "pending"-Tags, die wir zwar eingeführt hatten, aber nicht korrekt integriert waren. Diese mussten wir wieder entfernen, was etwas tricky war, da sie an vielen Stellen verwendet wurden.

Das grösste Problem war jedoch, dass das Datum bei den Trips nicht korrekt angezeigt wurde – besser gesagt, es wurde gar nicht angezeigt. Selina war ziemlich frustriert, da es bei den Expenses problemlos funktioniert hat, aber bei den Trips nicht. Das hat sie zusätzlich verwirrt. Nach langem Suchen und vielen `console.log`-Ausgaben hat sie herausgefunden, dass das Datum als Array zurückgegeben wurde. Daraufhin hat sie die gesamte Logik so umgeschrieben, dass ein Array als Response verarbeitet wird. Am Ende war sie sehr glücklich, dass sie das Problem lösen konnte.

Lysandro hatte Freude an der Gestaltung der PowerPoint und hat Selina beim Testen und Debuggen unterstützt. Er hat stets mitgeholfen, Bugs zu finden und Lösungsvorschläge einzubringen.

#### Reflexion

Heute wurde uns erneut bewusst, wie wichtig das Debugging ist. `console.log` war unser bester Freund – damit konnten wir das Problem eingrenzen und letztlich lösen. Es war sehr motivierend zu sehen, dass sich Geduld und genaues Hinsehen auszahlen.

Ausserdem hat uns die enge Zusammenarbeit als Team weitergebracht. Wir konnten uns gegenseitig unterstützen, Probleme gemeinsam analysieren und Lösungen schneller finden. Besonders beim Troubleshooting war es hilfreich, unterschiedliche Blickwinkel einzubringen.

Das Feintuning beim Styling und die Gestaltung der Präsentation hat uns gezeigt, wie viel Liebe zum Detail in ein Projekt fliesst, damit es am Ende professionell wirkt. Dabei haben wir gelernt, wie wichtig es ist, technische Umsetzung und visuelles Design im Gleichgewicht zu halten.

Auch das Dokumentieren fiel uns diese Woche leichter als zu Beginn. Wir haben gemerkt, dass es sich lohnt, die Schritte direkt zu notieren – so bleibt der Überblick erhalten und das Nachtragen wird einfacher. Insgesamt sind wir stolz auf den Fortschritt und fühlen uns immer sicherer im Umgang mit React, Java Spring Boot und Projektarbeit im Allgemeinen.

---
