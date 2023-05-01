## 22.03.2023
Allgemeines Brainstorming über innovative Geschäftsideen im Umfeld Weingut.
Entscheidung, einen landwirtschaflichen Planer zu erstellen, der ein Lagersystem integriert. Dieses Lagersystem soll in Java implementiert werden.

Entscheidung, folgende Tools zu nutzen:
* GitHub Projects für das Projektmanagement
* GitHub als Entwicklungsplattform
* Figma für Prototyping
* [dbdiagram.io](https://dbdiagram.io/home) für die Datenmodell-Modellierung
* Java Maven als Build-Werkzeug

Offene Punkte:
* Wie werden wir das UI entwickeln? Native JavaSwing/FX oder Aufsetzen eines Webservers and Erstellung des Frontends für den Browser?
* Was ist der Umfang der Entwicklung?
* Sollen wir eine Benutzeroberfläche prototypisieren, wie wir sie uns vorstellen, und eine, die in der gegebenen Lösung (Java FX/Webbrowser) tatsächlich implementiert werden kann? (java fx/ webbrowser)

## 24.03.2023
* Anlegen von Konten für SonarQube und Erklärung der allgemeinen Nutzung der Tools
* Besprechung des detaillierten Prozesses der Weinherstellung und Diskussion darüber, welche Teile wir im Rahmen unseres Projekts digitalisieren möchten
* Aufteilung unserer Gruppe in zwei Teams, eines für erste UI-Design-Ideen (Dennis & Maxi) und eines für die Erstellung unseres Datenmodells (Yannik & Laura)

Gespräch mit Patrick:
* Java FX ist ausreichend
* Sprache darf Deutsch sein
* Schnittstelle reicht als theoretisches Konstrukt

## 27.03.2023
* Vorstellung der ersten MockUp-Ideen
* Vorstellung des ersten Entwurfes des Datenmodells
* Implementierungsvorschlag vom Umfang "Wein anlegen können und mit seinem Gärungsprozess und Überprüfungen einpflegen können" wurde angenommen
* Besprechung der Anforderungen der für den Implementierungsvorschlag benötigten Reihenfolge der Schritte im System sowie (logische) Anforderungen an das UI
* Überlegung, ein Use-Case-Diagramm/ -Dokument zur formellen Verschriftlichung unserer mündlichen Annahmen?
* Grober Überblick über zeitlichen Rahmen und damit verbundener Aufgaben (z.B. Abschlusspräsentation)

## 07.04.2023
* Vorstellung des bisher umgesetzten Datenmodells
* Einführung in JavaFX und den Scene Builder
* Versuch, die Datenbank bei allen zum Laufen zu bringen -> muss nochmal genauer betrachtet werden

## 14.04.2023
* Testen der Installationsanleitung, indem die übrigen Teammitglieder das Projekt bei sich aufsetzen
* Erklärung des SceneBuilders und der Integration in IntelliJ

### Review:
Ideen:
* Sensorik bei Weinreben mit Mocken
* Meldungen bei Abweichungen rausschicken
* Traubensaft möglich?

Datamodel:
* gestrichelte Linie vs. durchgezogene Linie --> alle durchgezogen?
* Welche Prozesse drum herum? Auch nicht technisch? --> Fluss-/Prozessdiagramm, User-Interaction-Diagram(, Ablaufdiagramm, Prozessbeschreibungsdiagramm) --> was fehlt noch wird ersichtlich ([Beispiel](https://en.wikipedia.org/wiki/Use_case_diagram))
* Was ist im Fall von unvorhergesehenen Ereignissen? Abbruch?

Implementierung:
* sehr großer Umfang? Zu viel? ggf. nur stichprobenartige Kontrolle
* Überprüfung ist spannender, nicht nur Anlegen
* ggf. Datenbank vorausfüllen, erst ab Überprüfungen ansetzen

Unsere Fragen:
* DB Queries können nur mit DB getestet werden; Integrationstest notwendig; "maven erklären, dass erst in verify (nach Integrationtest) getestet werden soll" --> keine andere Datenbank verwenden;
* Überprüfung der Abstrahierung von "JPA-Sprache"?
* Manuelle Tests sind auch akzeptabel
* set-Methoden sollen getestet werden, z.B. Threads mit Sperren berücksichtigen
* get-Methoden müssen nicht unbedingt getestet werden, Anmerkungen bei Übergabedokument mit Begründung!

## 18.04.2023
* Absprachen, welche Inspirationen wir aus dem Review umsetzen wollen
* Aufgabenaufteilung von Diagrammen (Flussdiagramm für den Gärungsprozess und Use-Case-Diagram für die gesamte Idee)
* Gemeinsamer Beginn des UIs des zu implementierenden Teils (Anstehende Überprüfungen für Chargen) und Implementierung der dafür benötigten Logik

## 01.05.2023
* Vorstellung des aktuellen Standes des MockUps
* Vorstellung des nahezu fertigen ausimplementierten Teils
* Absprachen, was wer wie noch machen soll