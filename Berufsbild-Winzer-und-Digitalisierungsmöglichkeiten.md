### Berufsbild Winzer

WinzerInnen haben vielfältige Aufgaben in ihrem Berufsalltag zu erledigen, da sie für den gesamten Produktionsprozess des Weines verantwortlich sind. Dabei gibt es unserer Meinung nach verschiedenste Punkte, bei denen Digitalisierung die Arbeit deutlich vereinfachen oder unterstützend wirken kann. 

Einerseits kümmern sich WinzerInnen um den Anbau, wozu neben der Bearbeitung des Bodens auch das Pflanzen sowie Beschneiden der Weinstöcke sowie auch die Unkraut- und Schädlingsbekämpfung gehören. Hierbei sehen wir durch die automatisierte Auswertung von Wetter- und Bodendaten eine Chance, den Prozess rund um den Anbau durch ein übersichtliches Tool zur Darstellung der aktuellen Lage der Weinberge sowie Handlungsempfehlungen für optimale Zeitpunkte zu optimieren. Handlungsempfehlungen können zum Beispiel das Pflanzen oder Ernten bestimmter Weinsorten sowie auch die optimalen Zeitpunkte zum Düngen oder zur Schädlingsbekämpfung beinhalten. 

Ein weiterer Aufgabenbereich ist die Ernte per Hand oder Maschine und dem anschließenden Pressen der Früchte. Der Gärungsprozess muss streng überwacht werden, um die Qualität zu garantieren und gegebenenfalls zu verbessern. Neben einer automatisierten Ernte durch Roboter kann auch die Überwachung des Gärungsprozesses optimiert werden. Hierzu stellen wir uns ein Dashboard vor, welches anzeigt, bei welchem Wein wann die nächste Überprüfung ansteht. Die Überprüfung soll dann übersichtlich eingegeben werden können und das Tool unterstützt bei der Entscheidung, ob der nächste Gärungsprozessschritt eingeleitet werden soll. Manche der zu überprüfenden Parameter können auch durch Sensoren automatisiert ausgelesen werden.

Nachdem der Wein fertig ist, muss dieser abgefüllt, beschriftet und gelagert werden. Außerdem gehören der Verkauf sowie die Kundeninteraktion mit zum Berufsbild. Hier sehen wir durch ein integriertes Warehouse System einen großen Vorteil für weniger manuelle Arbeit. 

Es gibt also verschiedenste Möglichkeiten, um einem Weingut durch Digitalisierung bessere Prozessabläufe zu ermöglichen.

Quelle: [Berufsbild](https://planet-beruf.de/fileadmin/assets/PDF/BKB/294.pdf) 

### Vereinfachte Darstellung des Prozesses als Grundannahme für unser Projekt:
1. Verwaltung der Weinart (Neu erstellen, bearbeiten oder Vorhandene zuweisen): (Inhaltsstoffe, Weinrebe, Süßegrad, Alkoholgehalt, Gärungsprozess)
2. Gärungsprozess (& einzelne Prozessschritte) erstellen, bearbeiten oder zuweisen (Lagerung (Temperatur, Länge, Holzsorte), Zielzuckergehalt, 
   Alkoholgehalt, Temperatur, Hefesorte(n)) 
3. Vorbereitung des Bodens (Wie viel Boden haben wir? Welcher Wein kann wo angepflanzt werden? Wie viel durch alte Reben belegt?) 
4. Anpflanzen (Welche Frucht angepflanzt) 
5. Pflege der Reben (Bewässerung, Dünger, Schädlingsbekämpfung) => Verbindung mit Wetterdaten eg. Regen, Dürre, Sonnenstunden 
6. Ernte (Schnittstelle für Roboter, Wann? Optimierung) 
7. Pressen der Früchte 
8. Abfüllen, Lagerung  
9. Chargen erstellen --> Verkauf

### Abgrenzung von Idee, MockUps und Implementierung
Da es uns im Rahmen des Projektes nicht möglich sein wird, alle oben erwähnten Ideen umzusetzen, erläutern wir hier den Umfang unseres Projektes.

#### MockUps
* Dashboard mit verschiedenen Handlungsempfehlungen und Erinnerungen
* Beispielhafter Screen zum Anlegen von bestimmten Entitäten
* Detaillierter Screen für das Anzeigen und Anlegen einer Überprüfung

#### Datamodel
* Darstellung aller benötigten Entitäten rund um den Gärungsprozess, mit Details während des Gärungsprozesses
* Nur Andeutung weiterer Möglichkeiten, um das Datamodel zu erweitern oder andere Systeme zu integrieren

#### Implementierung
* Dashboard-Ausschnitt, der die nächsten fälligen Überprüfungen je Charge anzeigt
* Auswahlmöglichkeit der angezeigten fälligen Überprüfungen
* Anzeige der Überprüfung (Soll-Werte) und Möglichkeit der Eingabe aller Ist-Werte und eventuelle Anpassungen
* Möglichkeit, die neue Überprüfung im System anzulegen

#### Weitere Ideen
* Integration von Wetter- und Bodendaten in Form von Wettervorhersagen und Sensoren auf den Agrarflächen, um die besten Zeitpunkte für Ernte, Bewässerung etc. zu empfehlen
* Integriertes Warehouse System, um die fertig hergestellten Weine zu verwalten (beinhaltet Lagerung und Verkaufsabwicklung)
* Schnittstelle mit Hotel und/oder Eiscafé, indem sie den fertig produzierten Wein zum einen kaufen oder auch noch nicht produzierten Wein vorbestellen bzw. vormerken können