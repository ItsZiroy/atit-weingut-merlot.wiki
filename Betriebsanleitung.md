### Allgemeine Betriebsanleitung
* Auf der Startseite des Dashboards werden die wichtigsten Infos angezeigt, die jeweils eine Vorschau der wichtigsten anstehenden Ereignisse beinhalten oder besonders wichtige Aktivitäten hervorheben.
* Unten rechts können Sie die Sprache zwischen Deutsch, Englisch und Französisch auswählen.
* Durch Auswahl einer Anzeige gelangen Sie jeweils in die Detailansicht.
* Durch die Auswahl von "Zur Übersicht" gelangen Sie zu einer Anzeige von allen verfügbaren Kacheln. Von dort können die jeweiligen einzelnen Funktionalitäten aufgerufen. werden

_Im Folgenden wird nicht jede Kachel im Detail erläutert, sondern nur die vollständig modellierten Teile_

### Betriebsanleitung Überprüfung Gärungsprozess
* Die Vorschau im Dashboard zeigt die nächsten fälligen Überprüfungen an.
* Durch Auswahl dieser Kachel gelangen Sie zu einer Ansicht mit der jeweils nächsten Überprüfung für alle nicht fertige Chargen:

![image](https://user-images.githubusercontent.com/90916174/235296014-4b42bd7c-054c-4c2c-a05c-72b65c27f242.png)
* Hier können Sie eine anstehende Überprüfung auswählen, die Sie im Detail sehen bzw. durchführen möchten.

Folgendes können Sie beispielhaft in der Detailansicht sehen und anlegen:

![image](https://user-images.githubusercontent.com/90916174/235296033-33e7a54a-bde5-462d-a7ef-ea393c8c1121.png)
* Oben sehen Sie, welche Charge mit welchem Wein, in welchem Prozessschritt Sie betrachten
* Links werden alle Sollwerte für den aktuellen Gärungsprozessschritt angezeigt. Dies beinhaltet den Soll-Zucker Gehalt, die Soll-Temperatur, den Soll-Alkohol-Gehalt und die Soll-Hefen. 
* Daneben können jeweils die aktuellen Ist-Werte für den Zuckergehalt (in g/l), die Temperatur (in °C) und den Alkoholgehalt (in Vol-%) eingetragen werden. Sobald ein gültiger Wert eingegeben wird, wird die Abweichung vom Soll-Wert angezeigt.

![image](https://user-images.githubusercontent.com/90916174/235296067-ae439f72-54b8-4d24-8ccf-7de64461f8ba.png)
* Sofern die Abweichung durch die Hinzugabe von Zucker oder durch Anpassung der Temperatur behebbar ist, können Sie durch Klicken auf den Button "Übernehmen" genau die Abweichung als Anpassung des Zuckers (in g/l) bzw. der Temperatur (in °C) übernehmen.
* Außerdem ist es möglich, manuell eine Anpassung des Zuckers und der Temperatur einzutragen.

![image](https://user-images.githubusercontent.com/90916174/235296094-e5f9772b-19e4-4fa6-a268-28226b4cc4d9.png)
* Die neu hinzugegebene(n) Hefe(n) können durch die Auswahl der Hefe im Drop-Down Menü sowie Angabe der Menge einzeln hinzugefügt werden.

![image](https://user-images.githubusercontent.com/90916174/235296109-8f394fd6-fc3d-4255-93a5-3aee97bcb4d5.png)

![image](https://user-images.githubusercontent.com/90916174/235296120-bef31297-9df8-4302-b0bd-19cc57599793.png)
* Hinzugefügte Hefen können Sie in einer Liste sehen. Durch Anklicken einer bereits hinzugefügten Hefe, können Sie die Menge noch verändern oder durch Angabe der Menge 0 die Hefe wieder löschen.

![image](https://user-images.githubusercontent.com/90916174/235296131-afecfdf8-3d99-46c3-8c3f-8080f3e7850e.png)
* Der Schalter, ob zum nächsten Gärungsprozessschritt übergegangen wird, ist standardmäßig auf "ja" eingestellt. Sollten Sie nicht in den nächsten Gärungsprozessschritt übergehen wollen, können Sie den Schalter auf "nein" umlegen. Dadurch erscheint ein Feld, in dem Sie das Datum für eine erneute Überprüfung des momentanen Gärungsprozessschrittes festlegen können. Außerdem haben Sie nun die Möglichkeit, die Charge als irreversibel zu kennzeichnen und somit den aktuellen Gärungsprozess zu beenden.

![image](https://user-images.githubusercontent.com/90916174/235296150-84338638-f3bf-4ebf-b1f2-b2f4fc9fd6bb.png)

![image](https://user-images.githubusercontent.com/90916174/235296171-7b91dab6-5784-43ad-9582-24cdb19c3372.png)
* Der Button "Speichern" legt die von Ihnen eingetragene Überprüfung im System an und Sie gelangen zurück zur allgemeinen Übersicht. Sollten bestimmte Werte nicht gültig sein oder Fehler auftreten, bekommen Sie eine Fehlermeldung angezeigt:

![image](https://user-images.githubusercontent.com/90916174/235296371-ddc9e69c-6eb7-4c06-a0f8-08a6e82b6671.png)

![image](https://user-images.githubusercontent.com/90916174/235296404-a88a9b8e-a39c-4d4f-abf2-3512bd1dfef2.png)

_Dieser Teil ist nicht mehr implementiert, gehört aber als Idee noch mit zur Funktionalität der Kachel_
* Wenn Sie in der Überprüfung in den nächsten Gärungsprozessschritt übergegangen sind und keine Probleme beim Speichern aufgetreten sind, wird Ihnen angezeigt, welche Werte für den nächsten Gärungsprozessschritt gegebenenfalls geändert werden müssen. Zum Beispiel die Veränderung der Temperatur oder die Hinzugabe neuer Hefen.