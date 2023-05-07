_Anmerkung: Diese Betriebsanleitung bezieht sich nicht auf unser gesamtes Projekt, von dem es in Figma ein MockUp gibt. Der Fokus liegt hier auf der Betriebsanleitung für den ausimplementierten Teil, welcher im Menü unter "7. Gärungsprozess => Lager" einzugliedern ist. Das vorhandene Menü an der Seite wird nur kurz erwähnt. Ausführliche Erläuterungen für das MockUp mit Bildern sind [hier](https://github.com/ItsZiroy/atit-weingut-merlot/wiki/Prototyp-Figma) zu finden._

## Übersicht
Dies ist die erste Ansicht, auf die Sie gelangen:
![Uebersicht](https://user-images.githubusercontent.com/90916174/236680699-32643359-b46e-4fa3-b84a-22080e4d4e14.png)
* Links sehen Sie ein Menü mit allen verfügbaren Funktionalitäten.
* Unten rechts können Sie die Sprache zwischen Deutsch, Englisch und Französisch wechseln.
* Rechts sehen Sie eine Übersicht mit allen anstehenden Überprüfungen.
* Sie können einzelne Überprüfungen anklicken, um diese durchzuführen und anzulegen. Der genaue Ablauf hiervon ist unten unter "Überprüfung durchführen und anlegen" erläutert.

## Erläuterung der einzelnen Menüpunkte
### 1. Vorbereitung des Bodens
* Hier können Sie eine geografische Übersicht über Ihre Anbauflächen sehen.
* Neben der jeweiligen Weinkategorie können Sie auch die Relation der ungenutzten Fläche betrachten.

### 2. Anpflanzen
* Hier können Sie die Wettervorhersage einsehen und die auf dessen Basis empfohlenen Handlungen, wie das Anpflanzen bestimmter neuer Reben.

### 3. Pflege der Reben
* Hier können Sie sich neben der Wettervorhersagen die Empfehlungen bezüglich Düngung, Bewässerung und Gefahren anschauen.

### 4. Ernte
* Hier wird übersichtlich dargestellt, wo sich welcher Ihrer Ernte-Roboter befindet.
* Außerdem ist erkennbar, wie voll Ihr Roboter geladen ist, wie voll er momentan beladen ist.
* Außerdem werden dringende Neuigkeiten separat angezeigt.

### 5. Pressen der Früchte
* Hier wird jeweils der Status der Maschinen angezeigt.

### 6. Weinrezeptur
* Hier können Sie sich bereits angelegte Weine im Detail anschauen und ein neues Rezept hinzufügen.

### 7. Gärungsprozess => Lager
* Hier können Sie sich bereits angelegte Gärungsprozesse im Detail anschauen und einen neuen Gärungsprozess hinzufügen.
* Neben häufigen Gärungsprozessen können Sie über die Suche oder Filter jeden bereits angelegten Gärungsprozess finden.
* Außerdem können Sie sich momentan im Gärungsprozess befindende Chargen einsehen und dafür Überprüfungen hinzufügen.

### 8. Abfüllen, Lagerung
* Hier haben Sie eine Übersicht über den aktuellen Bestand und Status Ihres Lagers, Ihre eingegangenen Bestellungen und Ihr Vorbestellungen.
* Außerdem können Sie den Status Ihrer Abfüllmaschinen einsehen.

## Überprüfung durchführen und anlegen
* Durch Auswahl einer anstehenden Überprüfung im Dashboard gelangen Sie zu folgender Ansicht:
* Folgendes können Sie beispielhaft in der Detailansicht sehen und anlegen:
![Ueberpruefung hinzufuegen](https://user-images.githubusercontent.com/90916174/236681393-3ea98bf0-795a-4cca-b644-91cb24525998.png)

* Rechts oben sehen Sie, welche Charge mit welchem Wein, in welchem Prozessschritt Sie betrachten
* Links werden alle Sollwerte für den aktuellen Gärungsprozessschritt angezeigt. Dies beinhaltet den Soll-Zucker Gehalt, die Soll-Temperatur, den Soll-Alkohol-Gehalt und die Soll-Hefen. 
* Daneben können jeweils die aktuellen Ist-Werte für den Zuckergehalt (in g/l), die Temperatur (in °C) und den Alkoholgehalt (in Vol-%) eingetragen werden. Sobald ein gültiger Wert eingegeben wird, wird die Abweichung vom Soll-Wert angezeigt.

![image](https://user-images.githubusercontent.com/90916174/235296067-ae439f72-54b8-4d24-8ccf-7de64461f8ba.png)
* Sofern die Abweichung durch die Hinzugabe von Zucker oder durch Anpassung der Temperatur behebbar ist, können Sie durch Klicken auf den Button "Übernehmen" genau die Abweichung als Anpassung des Zuckers (in g/l) bzw. der Temperatur (in °C) übernehmen.
* Außerdem ist es möglich, manuell eine Anpassung des Zuckers und der Temperatur einzutragen.

![image](https://user-images.githubusercontent.com/90916174/235296094-e5f9772b-19e4-4fa6-a268-28226b4cc4d9.png)
* Die neu hinzugegebene(n) Hefe(n) können durch die Auswahl der Hefe im Drop-Down Menü sowie Angabe der Menge einzeln hinzugefügt werden.

![image](https://user-images.githubusercontent.com/90916174/235296109-8f394fd6-fc3d-4255-93a5-3aee97bcb4d5.png)

![image](https://user-images.githubusercontent.com/90916174/235296120-bef31297-9df8-4302-b0bd-19cc57599793.png)
* Hinzugefügte Hefen können Sie in einer Liste sehen. Durch Anklicken einer bereits hinzugefügten Hefe, können Sie die Menge noch verändern.

![image](https://user-images.githubusercontent.com/90916174/235296131-afecfdf8-3d99-46c3-8c3f-8080f3e7850e.png)

* Per Rechtsklick auf eine Hefe können Sie diese durch Auswahl von "Delete" wieder löschen.

![image](https://user-images.githubusercontent.com/90916174/236681506-b5b5e7b2-3d63-4445-98f4-abf3e51e9071.png)

* Der Schalter, ob zum nächsten Gärungsprozessschritt übergegangen wird, ist standardmäßig auf "ja" eingestellt.
![image](https://user-images.githubusercontent.com/90916174/236681988-f52d2b21-bbf2-4351-a014-e96f1d996f73.png)

* Sollten Sie nicht in den nächsten Gärungsprozessschritt übergehen wollen, können Sie den Schalter auf "nein" umlegen. Dadurch erscheint ein Feld, in dem Sie das Datum für eine erneute Überprüfung des momentanen Gärungsprozessschrittes festlegen können.

![image](https://user-images.githubusercontent.com/90916174/235296150-84338638-f3bf-4ebf-b1f2-b2f4fc9fd6bb.png)
![image](https://user-images.githubusercontent.com/90916174/236681849-141e2655-acd1-4981-b712-f1691f20b6a6.png)

* Außerdem haben Sie nun die Möglichkeit, die Charge als irreversibel zu kennzeichnen und somit den aktuellen Gärungsprozess zu beenden.

![image](https://user-images.githubusercontent.com/90916174/236681916-7e9cde9a-2d21-4338-b31d-43404ffe1074.png)

* Der Button "Speichern" legt die von Ihnen eingetragene Überprüfung im System an und Sie gelangen zurück zur allgemeinen Übersicht. Sollten bestimmte Werte nicht gültig sein oder Fehler auftreten, bekommen Sie eine Fehlermeldung angezeigt:

![image](https://user-images.githubusercontent.com/90916174/235296371-ddc9e69c-6eb7-4c06-a0f8-08a6e82b6671.png)

![image](https://user-images.githubusercontent.com/90916174/235296404-a88a9b8e-a39c-4d4f-abf2-3512bd1dfef2.png)

_Dieser Teil ist nicht mehr implementiert, gehört aber als Idee noch mit zur Funktionalität der Kachel_
* Wenn Sie in der Überprüfung in den nächsten Gärungsprozessschritt übergegangen sind und keine Probleme beim Speichern aufgetreten sind, wird Ihnen angezeigt, welche Werte für den nächsten Gärungsprozessschritt gegebenenfalls geändert werden müssen. Zum Beispiel die Veränderung der Temperatur oder die Hinzugabe neuer Hefen.
