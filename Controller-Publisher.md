Link zum Code: https://github.com/baldhat/omniwheel/blob/dev/omniwheel_ros/src/omniwheel/omniwheel/controller/ps_controller.py

## Beschreibung
Der Controller Publisher stellt eine Verbindung mit dem Bluetooth PS4 Controller her und liest dessen Events aus. Die Joystick-Positionen und einige Button-Events werden dann verwendet um Bewegungsbefehle und Motor-Status-Befehle zu erstellen und in den ROS Graph zu veröffentlichen, wo sie von der Teensy Node ausgeführt werden. Die Kommunikation mit dem Controller wird mithilfe der [Python-evdev](https://python-evdev.readthedocs.io/en/latest/) Bibliothek realisiert. Das veröffentlichen der Bewegungsbefehle geschieht über einen Timer, um sicherzustellen, dass keine Pausen entstehen, welche das Soft Stop Feature der Teensy Node triggern würden. Damit der Publisher nicht durchgängig leere Bewegungsbefehle sendet, wird überprüft ob bereits ein "All-Zero-Befehl" gesendet wurde. Dies ermöglicht, dass mehrere Publisher auf /controller_value gleichzeitig online sein können, ohne sich gegenseitig durch Stillstands-Befehle zu blockieren.

Die Node versucht sich mithilfe von evdev über das Gerät /dev/input/event3 mit dem Bluetooth Controller zu verbinden. Sollte dies zu einem Fehler führen oder sollte das Drücken von Knöpfen nicht erkannt werden, kann dies durch das Ändern des Eingabe-Gerätes gelöst werden. In der Konsole kann sich mit dem befehl `ls /dev/input` eine Liste der verfügbaren Geräte angezeigt lassen werden. Überlicherweise ist der Controller unter dem Pfad /dev/input/event2 oder /dev/input/event3 verfügbar.

### Tastenbelegung
Die **x-Achse** des linken Joysticks stellt die Links-Rechts-Bewegung des Roboters dar. 

Die **y-Achse** des linken Joysticks stellt die Vorwärts-Rückwärts-Bewegung dar.

Beim rechten Joystick wird nur die **x-Achse** verwendet, welche eine Drehung des Roboters um sich selbst auslöst.

**X-Button**: Wechsel in den Fahrmodus.

**Quadrat-Button**: Beenden des Fahrmodus.

### Controller LEDs
Um auch ohne eine graphische Oberfläche einen Überblick über den aktuellen Motor-Status zu bekommen werden die LEDs des Dual Shock Controllers genutzt. Diese zeigen eine erfolgreiche Verbindung mit der Controller Node durch kurzes flashen der Farbe Türkis an, und spiegeln anschließend durch Rot (Bereit) oder Grün (Fahrmodus) den Motor-Status wider.

Umgesetzt wurde dies durch das Schreiben auf System-Pseudo-Files im Linux Filesystem. Damit hierbei keine Berechtigungsprobleme auftreten, müssen die udev-Regeln aus dem [udev-Ordner](https://github.com/baldhat/omniwheel/tree/dev/omniwheel_ros/src/omniwheel/udev) in das udev-Regel-Verzeichnis des Systems (/etc/udev/rules.d) kopiert werden. Anschließend sollte man sich neu einloggen, damit die Änderungen übernommen werden.

### Verbindung des Controllers mit dem RaspberryPi
Die Verbindung des PS4 Controllers mit dem RaspberryPi wurde über das Command Line Tool `bluetoothctl` hergestellt. Sobald die Verbindung einmal hergestellt und die Geräte gekoppelt wurden, wird die Verbindung bei allen weiteren Einsätzen automatisch hergestellt.

Bluetoothctl: https://linuxcommandlibrary.com/man/bluetoothctl

## ROS Schnitstellen:
Subscriber auf Topics:
* motor_state

Publisher auf Topics:
* controller_value

Client für Services:
* enable_motors

## Ausführung
Notwendige Packages kompilieren:

`colcon build --packages-select omniwheel omniwheel_interfaces`

Starten der Node:

`ros2 run omniwheel pscontroller`

**Notwendige andere Nodes**:
Damit die Fahrbefehle ausgeführt werden und der Motor-Status abgefragt werden kann, ist die Teensy Node notwendig.

Auf dem RaspberryPi wird der Controller Publisher beim Hochfahren automatisch gestartet, siehe [Systemd Services](https://github.com/baldhat/omniwheel/wiki/Systemd-Services).