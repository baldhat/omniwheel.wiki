In diesem Abschnitt sollen die verschiedenen Nodes, welche zusammen das Gehirn des Omni Wheel Roboters darstellen, vorgestellt und ihre Aufgaben kurz erklärt werden. In den nachfolgenden Abschnitten werden diese dann genauer dargestellt.

## Übersicht
Das folgende Diagramm, erstellt von [RQt](https://github.com/baldhat/omniwheel/wiki/Einf%C3%BChrung-in-ROS2-und-Installation#rqt), zeigt alle Nodes, Topics, Services und Actions. Nodes sind dargestellt durch Ovale; Topics, Services und Action Server durch Rechtecke. Das /tf Topic für Koordinatensystemtransformationen ist durch einen Quader dargestellt.

![rosgraph](https://user-images.githubusercontent.com/22983362/166661723-a7353446-b4bc-49aa-ad2a-66abd32cd34e.png)

### [Teensy Node](https://github.com/baldhat/omniwheel/wiki/Teensy-Node)
Die Teensy Node ist primär die Schnittstelle für die Kommunikation zwischen dem Teensy (über die serielle Schnittstelle) und dem ROS Graph (über das Netzwerk). Hier werden serielle Nachrichten in Messages für Topics umgewandelt (Seriell -> ROS) und Service Calls in serielle Nachrichten (ROS -> Seriell). Darüber hinaus berechnet die Teensy Node auch die Forward Kinematics und published diese.

### [Controller Publisher](https://github.com/baldhat/omniwheel/wiki/Controller-Publisher)
Der Controller Publisher läuft wie die Teensy Node auf dem RaspberryPi und ist dafür zuständig die Eingaben von einem über Bluetooth verbundenen PS4 (Dual Shock) Controllers in Messages auf dem Bewegungsbefehl-Topic (/controller_value) zu veröffentlichen.

### [Path Visualizer](https://github.com/baldhat/omniwheel/wiki/Path-Visualizer)
Der Path Visualizer ist eine custom Python-Lösung zur Visualisierung des Zustandes des Roboters. Hier werden Konfigurationswerte, Batteriespannung, Geschwindigkeit, Position und Motorenstatus angezeigt. Außerdem wird der zurückgelegte Weg graphisch dargestellt und es können Bewegungsbefehle sowohl über die Tastatur als auch durch klicken auf der Pfad-Darstellung abgegeben werden.

### [Path Executor](https://github.com/baldhat/omniwheel/wiki/Path-Executor)
Der Path Executor beinhaltet einen Action Server, welcher es ermöglicht Wegpunktmissionen für den Roboter anzunehmen und auszuführen.

### Frame Publisher, Robot State Publisher, Joint State Publisher
Der Frame Publisher ist ein manuell erstellter Publisher für Koordinatentransformationen, in diesem Fall für den /odom Frame. Der Robot State Publisher und Joint State Publisher sind fertige Packages, welche ebenfalls Koordinatentransformationen und Roboter-Beschreibungen (definiert im URDF-File, siehe [URDF](https://github.com/baldhat/omniwheel/wiki/Transformationen,-URDF-und-RViz2)) veröffentlichen können.

### [Lidar Node](https://github.com/baldhat/omniwheel/wiki/Lidar-Publisher)
Die Lidar Node stellt über das RealsenseSDK eine Verbindung mit dem L515 Solid State Lidar her und erstellt aus dessen Daten eine Punktewolke, welche sie auf dem /lidar/points-Topic published. Die Lidar Node muss ebenfalls auf dem RaspberryPi ausgeführt werden.


## Hinweise zur Ausführung
Die Teensy Node und der PSController (Controller Publisher) werden auf dem RaspberryPi beim Hochfahren automatisch gestartet. Die Lidar Node muss manuell ausgeführt werden, siehe hierzu den dazugehörigen Abschnitt.

Das Launch-File all.launch.py im launch-Ordner des omniwheel-Packages startet auf dem PC alle zur Visualisierung und Steuerung nötigen Nodes:
* Path Visualizer
* Path Executor
* Frame Publisher
* Robot State Publisher
* Joint State Publisher
* RViz2

Zum manuellen Starten einzelner Nodes, siehe jeweiligen Abschnitt.