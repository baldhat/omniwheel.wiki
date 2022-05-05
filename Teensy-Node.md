Link zum Code: https://github.com/baldhat/omniwheel/blob/dev/omniwheel_ros/src/omniwheel/omniwheel/teensy_node.py

## Funktionen

### Verbindung mit dem Teensy
Zu Beginn des Programmes wird versucht eine Verbindung mit der seriellen Schnittstelle des Teensies herzustellen. Gelingt dies nicht, bricht das Programm ab, da die Verbindung zur Aufgabenerfüllung notwendig ist. Bei seriellen Verbindungen wird die Verbindungsgeschwindigkeit üblicherweise beim Aufbau der Verbindung als Baudrate angegeben. Dies ist auch hier der Fall, allerdings ignoriert der Teensy die Baudrate und verwendet standardmäßig die durch die USB Verbindung maximal zulässige Geschwindigkeit.

Desweiteren werden zu Beginn die Konfigurationswerte vom Teensy geladen und in der Teensy Node gespeichert.

### Veröffentlichung der Roboter Pose
Die Node empfängt alle 50ms über die serielle Schnittstelle ein Update zu den in den letzten 50ms zurückgelegten Schritten der drei Motoren, genauer gesagt die zurückgelegten Micro Steps. Aus diesen berechnet sie, wie im Abschnitt zu den Forward Kinematics gezeigt, die Änderung der Pose. Die aktuelle Pose wird geupdated und alle 50ms in Form einer [Odometry-Message](http://docs.ros.org/en/noetic/api/nav_msgs/html/msg/Odometry.html) auf dem /odom-Topic veröffentlicht. 

### Veröffentlichung der Batteriespannung
Alle fünf Sekunden schickt die Teensy Node eine Abfrage der Batteriespannung ('b'-Befehl) an den Teensy und veröffentlicht den Wert in einer [BatteryState](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/BatteryState.html)-Message auf dem /battery_state-Topic. Die Auslagerung dieser Aufgabe auf ein externes Battery-Management-Board, zusammen mit anderen Batterie-bezogenen Aufgaben, wäre eine empfehlenswerte Weiterentwicklung.

### Verwaltung des Motor-Status
Die Teensy Node bietet einen Service zum Aktivieren und Deaktivieren der Motoren des Roboters an. Aktivieren bedeutet, dass der Teensy in den Fahrmodus wechselt und mit dem Senden von durchgeführten Micro Steps über die serielle Schnittstelle beginnt. Da auch andere Nodes als die den Service Aufrufende am Motorstatus interessiert sind, wird dieser ebenfalls auf dem /motor_state-Topic veröffentlicht, wann immer er sich ändert. Dies ermöglicht beispielsweise die korrekte Anzeige des Zustands im Path Visualizer oder die farbliche Darstellung am PS Controller.

### Bewegungsbefehle und Soft Stop
Die Teensy Node ist zuständig für die Weiterleitung von Fahrbefehlen auf dem /controller_value-Topic an den Teensy. Dies geschieht nur, wenn der Teensy im Fahrmodus ist, anderenfalls werden die Fahrbefehle ignoriert. Zusätzlich erwartet die Teensy Node alle 100ms einen neuen Fahrbefehl. Wird in dieser Zeit kein neuer Fahrbefehl empfangen, sender die Node einen Stopp-Befehl (Alle Geschwindigkeiten auf 0) an den Teensy, um zu verhindern, dass dieser beliebig lange in die letzte Richtung weiterfährt.

### Auslesen und Einstellen von Konfigurationswerten für den Teensy
Zur Abfrage und Änderung der Konfigurationswerte (Maximale Rad Geschwindigkeit, Maximale Rad Beschleunigung, Micro Steps) des Teensies bietet die Teensy Node den /drive_config-Service an. Wird für ein Feld ein invalider Wert übergeben (Wert <= 0 oder keine valide Micro Step Zahl), so wird dieser Wert nicht übernommen, sondern einfach der derzeitige Wert zurückgegeben. Dies verhindert gleichzeitig das Setzen von falschen Werten und erlaubt das Abfragen der derzeitigen Werte.

### Zurücksetzen der Roboter Pose
Die Pose des Roboters wird zu Beginn im Ursprung mit Ausrichtung entlang der positiven x-Achse angenommen. Die derzeitige Pose des Roboters kann aber jederzeit über den /set_pose-Service geändert werden. Da der /odom-Frame ebenfalls aus den Daten des /odom-Topics erstellt wird, wird dieser dadurch auch geändert.

## ROS Schnitstellen:
Subscriber auf Topics:
* controller_value

Publisher auf Topics:
* odom
* motor_state
* battery_state

Server für Services:
* enable_motors
* drive_config
* set_pose

## Ausführung
Notwendige Packages kompilieren:

`colcon build --packages-select omniwheel omniwheel_interfaces`

Starten der Node:

`ros2 run omniwheel teensy_node`

**Notwendige andere Nodes**:
Keine, aber zum Fahren wird ein Publisher auf dem /controller_value-Topic benötigt.

Auf dem RaspberryPi wird die Teensy Node beim Hochfahren automatisch gestartet, siehe [Systemd Services](https://github.com/baldhat/omniwheel/wiki/Systemd-Services).