# Übergabedokument Weingut Merlot

Um die Projektplanung übersichtlich zu halten, befinden sich alle
Informationen, die für dieses Projekt von Relevanz sind im GitHub. Zur
Projektplanung wurde die Issue-Funktion in Kombination mit einem Kanban
Board unter dem „Projects" Tab verwendet. Zur Dokumentation der Funktionalität und
sämtlicher Business-bezogenenen Überlegungen wurde die Wiki Funktionalität
verwendet. Im Folgenden werden noch einmal alle wichtigen Links
zusammengefasst:

GitHub: <https://github.com/ItsZiroy/atit-weingut-merlot>

Wiki: <https://github.com/ItsZiroy/atit-weingut-merlot/wiki>

Projekt Dashboard:
<https://github.com/users/ItsZiroy/projects/2/views/1>

Sonar CI Instanz: <https://sonar.teckdigital.de/> (Bei Bedarf Zugang
anfragen)

Prototyp:
<https://www.figma.com/proto/fMOZSy2RZOWdKI7jzyQRtZ/Weingut-Merlot?type=design&node-id=0-1&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=34%3A28>

Die JAR-Datei hängt dem GitHub Release an:

<https://github.com/ItsZiroy/atit-weingut-merlot/releases/tag/v1.0.0>

(Wichtig hierbei: Die Datenbankkonfiguration, die in der JAR hinterlegt
ist, ist spezifisch und in den release Notes hinterlegt. Alternativ kann das
Projekt auch aus der Launcher Klasse ausgeführt werden und eine custom
persistence.xml hinterlegt werden, wie im
[Installationsguide](https://github.com/ItsZiroy/atit-weingut-merlot)
beschrieben.

Ein paar Worte zur Code Strukturierung:

Im Modul **backend** befindet sich jeglicher Code, der direkt mit der
Datenbank spricht. Dabei wurde ein Abstraktionslayer mit den
**Services** gewählt, damit die unter liegende datenbankspezifische
Implementation gegebenenfalls ausgetauscht werden kann. Die tatsächliche Logik ist
in den **Managern** und der Utility Klasse **DB** implementiert.

Alle JPA Entitäten sind anhand des Datenmodells generiert worden.
Lediglich die Entitäten

-   Charge

-   Gärungsprozess

-   Gärungsprozessschritt

-   Hefe

-   Überprüfung

-   Wein

-   Weinart

-   Und alle Pivot Tabellen

wurden dabei bis jetzt manuell geändert und werden auch aktiv genutzt.
Daher sind diese tendenziell die interessanteren. Da die getter und
setter alle Standard sind, wurde hier explizit auf Unit Tests
verzichtet!

Im Modul **ui** wird das backend als Dependency angegeben und über die
Services auf die Datenbank zugegriffen. Die jar Datei wird in diesem
Projekt gebaut und die ausführbare Klasse ist die **Launcher** Klasse.
Für das UI wird JavaFX mit fxml verwendet.