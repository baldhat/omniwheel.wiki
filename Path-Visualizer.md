Link zum Code: https://github.com/baldhat/omniwheel/tree/dev/omniwheel_ros/src/omniwheel/omniwheel/path_visualizer

## Beschreibung
Der Path Visualizer dient der Visualisierung verschiedener Daten über den Roboter, aber auch der Möglichkeit Befehle an den Roboter zu senden. So werden hier beispielsweise Motor-Status, Position (textuell und graphisch), Batteriespannung, Konfigurationswerte und Geschwindigkeit des Roboters ausgegeben. Auf der anderen Seite kann sowohl über die Tastatur als auch über das Klicken auf der graphischen Oberfläche der Roboter gesteuert werden. Hinzu kommt das Anschalten des Lidars und das Zurücksetzen der Position des Roboters.

Der PathVisualizer dient vorranging zum Debuggen des übrigen Codes und ist nicht auf eine hervorragende User Experience ausgelegt.

## Komponenten
Zur Ordnung des Codes wurden mehrere Klassen erstellt:
* **PathVisualizer**: Die tatsächliche ROS Node, instantiiert die anderen Objekte und ruft in gleichbleibendem Abstand deren Funktionalitäten auf. Dies is der Einstiegspunkt des Programms.
* **Renderer**: Erzeugt die graphische Oberfläche und stellt die Daten des Roboters dar.
* **Robot**: Repräsentiert die Roboter-Daten und -Funktionalitäten gegenüber den anderen Klassen. 
* **EventHandler**: Verarbeitet durch den Nutzer ausgelöste Events wie Mausklicks, Tastaturanschläge und Cursor-Bewegungen und ruft die entsprechenden Handler in den verantwortlichen Objekten auf.

### Renderer
* Zeichnet die Liste der bisherigen Posen als Pfad 
* Zeichnet die Liste der geplanten Wegpunkte als Pfad
* Gibt Daten über den Roboter als Text aus
* Zeichnet eine Top-Down-View des Roboters 

![grafik](https://user-images.githubusercontent.com/22983362/166907326-c10d700e-33f0-44c1-95de-0c219229043f.png)
Die graphische Oberfläche: Zu sehen sind die derzeitigen Daten über den Roboter rechts, der bisher zurückgelegte Weg (blau) und der plante Weg (grün), sowie die derzeitige Position des Roboters.

### EventHandler
Verfügbare Funktionen:
* Mithilfe der **WASDQE** Tasten kann der Roboter manuell gesteuert werden, ähnlich wie mit dem Playstation Controller. Q und E führen zu einer Drehung, WASD zu einer Bewegung des Roboters. 
* Mithilfe der **Leertaste** können die Motoren aktiviert oder deaktiviert werden (Bereit <-> Fahrmodus).
* Die Taste **C** führt zu einem Zurücksetzen der Position des Roboters auf den Koordinatenursprung (0, 0).
* Mithilfe des **Mausrades **kann die Visualisierung des zurückgelegten und geplanten Pfades vergrößert und verkleinert werden, durch Gedrückthalten des Mausrades und **Bewegen der Maus** kann der Bildausschnitt verschoben werden.
* Die Taste **0** (Zahl null) setzt die Kamera und den Zoom zurück.
* Durch **Klicken** auf der Pfadvisualisierung wird ein neuer Wegpunkt hinzugefügt. Wird **Shift** gedrückt gehalten können auf diese Weise mehrere Wegpunkte hinzugefügt werden, welche beim Loslassen von Shift abgeschickt werden.
* Eine laufende Wegpunktmission kann mit **Escape** gestoppt werden.
* Die **L**-Taste aktiviert oder deaktiviert das Lidar.

### Robot
Das Robot-Objekt speichert die den Roboter betreffenden Daten und updated sie, indem er auf die entsprechenden Topics subscribed. Außerdem bietet es die Schnittstelle zu den verschiedenen Services wie /enable_lidar, /drive_config und dem Waypoint Action Server ([Path Executor](https://github.com/baldhat/omniwheel/wiki/Path-Executor)).

## ROS Schnittstellen
Subscriber auf Topics:
* /odom (Listen to the current pose of the robot)
* /motor_state (Listen to the current enabled-state of the motors)
* /battery_state (Listen to the current battery level)
Client bei Services:
* /enable_motors (enable or disable the motors of the robot)
* /set_pose (set the pose of the robot [position and orientation])
* /drive_config (Set and retrieve acceleration, velocity and micro step values)
* /enable_lidar (enable or disable the lidar)
Client bei Action Server:
* /waypoints

## Ausführung
Notwendige Packages kompilieren:

`colcon build --packages-select omniwheel omniwheel_interfaces`

Starten der Node:

`ros2 run omniwheel path_vis`

**Notwendige andere Nodes**:
Um die volle Funktionalität nutzen zu können werden folgende weitere Nodes im Graph benötigt:
* Teensy Node
* Path Executor
* (Lidar Node)
