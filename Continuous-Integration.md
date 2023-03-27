Als CI Service wird https://www.travis-ci.com in Kombination mit einer individuell gehosteten [Sonarqube Community Instance](https://www.sonarsource.com/products/sonarqube/downloads/) für Sicherheitsprüfungen verwendet.

## Einrichten von Sonar
Man muss eine funktionierende Sonarqube-Instanz haben. Dazu kann man die [Dokumentation](https://docs.sonarqube.org/latest/setup-and-upgrade/overview/) auf der Webseite von Sonarqube nutzen.

Danach loggt man sich in die Instanz ein und folgt der Anleitung, um ein neues Projekt auf github zu erstellen:
<img width="1526" alt="Screenshot 2023-03-23 um 17 14 20" src="https://user-images.githubusercontent.com/44354000/227267729-3cea3827-3e79-487b-af12-3f49d6538bf0.png">

Anschließend wählt man "integrate with other CI":
<img width="1527" alt="Screenshot 2023-03-23 um 17 14 37" src="https://user-images.githubusercontent.com/44354000/227267866-fff0a07c-68b0-4ca0-baf2-4311cece3bb0.png">

Nun erzeugt man ein Token und kopiert die drei Werte aus dem Maven-Befehl wie unten beschrieben:


<img width="1533" alt="Screenshot 2023-03-23 um 17 15 47" src="https://user-images.githubusercontent.com/44354000/227268074-7ae4bda6-a84d-4335-afe1-3182ad0d768d.png">

## Einrichten von TravisCI
Vorraussetzung ist der Besitz eines Travis Account und die Verbindung seines GitHub accounts. Die [.travis.yml](https://github.com/ItsZiroy/atit-weingut-merlot/blob/main/.travis.yml) Datei übernimmt dann den Rest der Pipeline Erstellung.

Damit das travis ci korrekt ausgeführt werden kann, müssen auf der Travis-Website folgende ENV-Variablen eingerichtet werden:

`SONAR_HOST=` Url der Sonar Instance

`SONAR_PROJECT_KEY=` Project Key von oben erstelltem Projekt

`SONAR_LOGIN=` Der Login Key con oben erstelltem Projekt

Dazu geht man in die Einstellungen des Repositorys auf der Travis-Website und fügt die Variablen hinzu:
<img width="1528" alt="Screenshot 2023-03-23 um 17 20 25" src="https://user-images.githubusercontent.com/44354000/227268860-cd79547f-2518-49d2-b9cf-b7d41ff68ca9.png">
<img width="1226" alt="Screenshot 2023-03-23 um 17 20 59" src="https://user-images.githubusercontent.com/44354000/227268865-189dcb62-ce87-43f1-872d-9dd4533dc0dc.png">

