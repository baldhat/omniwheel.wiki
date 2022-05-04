## Aufgaben

### Verbindung mit dem Teensy
Zu Beginn des Programmes wird versucht eine Verbindung mit der seriellen Schnittstelle des Teensies herzustellen. Gelingt dies nicht, bricht das Programm ab, da die Verbindung zur Aufgabenerfüllung notwendig ist. Bei seriellen Verbindungen wird die Verbindungsgeschwindigkeit üblicherweise beim Aufbau der Verbindung als Baudrate angegeben. Dies ist auch hier der Fall, allerdings ignoriert der Teensy die Baudrate und verwendet standardmäßig die durch die USB Verbindung maximal zulässige Geschwindigkeit.

### Veröffentlichung der Roboter Pose
Die Node empfängt alle 50ms über die serielle Schnittstelle ein Update zu den in den letzten 50ms zurückgelegten Schritten der drei Motoren, genauer gesagt die zurückgelegten Micro Steps. Aus diesen berechnet sie, wie im Abschnitt zu den Forward Kinematics gezeigt, die Änderung der Pose. Die aktuelle Pose wird geupdated und alle 50ms in Form einer [Odometry-Message](http://docs.ros.org/en/noetic/api/nav_msgs/html/msg/Odometry.html) auf dem /odom-Topic veröffentlicht. 

### Veröffentlichung der Batteriespannung

### Veröffentlichung des Motor-Status

### Weitergabe der Bewegungsbefehle an den Teensy

### Weitergabe von Motor-Status Befehlen an den Teensy

### Auslesen und Einstellen von Konfigurationswerten für den Teensy

### Zurücksetzen der Roboter Pose

## Verbindungen

## Ausführung
Notwendige Packages kompilieren:

`colcon build --packages-select omniwheel omniwheel_interfaces`

Starten der Node:

`ros2 run omniwheel teensy_node`

Auf dem RaspberryPi wird die Teensy Node beim Hochfahren automatisch gestartet, siehe [Systemd Services](https://github.com/baldhat/omniwheel/wiki/Systemd-Services).