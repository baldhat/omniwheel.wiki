Link zum Code: https://github.com/baldhat/omniwheel/blob/dev/omniwheel_ros/src/omniwheel/omniwheel/path_executor/path_executor.py

## Beschreibung
Der Path Executor stellt den Action Server für die Waypoint Actions zur Verfügung. Dafür erwartet er eine [Waypoints.action](https://github.com/baldhat/omniwheel/blob/dev/omniwheel_ros/src/omniwheel_interfaces/action/Waypoints.action)-Aktion. Über das /odom-Topic verfolgt der Executor die Position des Roboters und sendet auf dem /controller_value-Topic Bewegungs-Befehle die den Roboter auf direkter Linie zum nächsten Wegpunkt schicken. Sobald ein Wegpunkt erreicht wurde wird diese Information als Feedback-Message an den Client gesendet und der nächste Wegpunkt als Ziel gesetzt. Die Action kann während der Ausführung über die entsprechende Schnittstelle abgebrochen werden und der Executor behandelt dies wie ein erfolgreiches Abschließen aller Wegpunkte und stoppt den Roboter. 

Ein Wegpunkt gilt als erreicht, wenn sich der Roboter in einem Mindestabstand befindet und keine größere Abweichung der Ausrichtung als eine Maximalabweichung besitzt. Dies kann zu Problemen führen, wenn der Roboter sich zu schnell bewegt und zwischen zwei Positionsupdates die Endposition inklusive Abweichungen überspringt. Dieses Problem sollte in Zukunft mit einer Interpolation behoben werden, siehe hierzu [Mögliche Anknüpfpunkte](https://github.com/baldhat/omniwheel/wiki/M%C3%B6gliche-Ankn%C3%BCpfpunkte).

## ROS Schnittstellen
Publisher auf Topic:
* /controller_value

Subscriber auf Topic:
* /odom

Client bei Service:
* /enable_motors

Server für Action:
* /waypoints

## Ausführung
Notwendige Packages kompilieren:

`colcon build --packages-select omniwheel omniwheel_interfaces`

Starten der Node:

`ros2 run omniwheel path_executor`

**Notwendige andere Nodes**:
* Teensy Node
* (Path Visualizer)

Auf dem RaspberryPi wird die Teensy Node beim Hochfahren automatisch gestartet, siehe [Systemd Services](https://github.com/baldhat/omniwheel/wiki/Systemd-Services).