Link zum Code: https://github.com/baldhat/omniwheel/blob/dev/omniwheel_ros/src/omniwheel/omniwheel/path_executor/path_executor.py

## Beschreibung
Der Path Executor stellt den Action Server für die Waypoint Actions zur Verfügung. Dafür erwartet er eine [Waypoints.action](https://github.com/baldhat/omniwheel/blob/dev/omniwheel_ros/src/omniwheel_interfaces/action/Waypoints.action)-Aktion. Ein eingehendes Goal besteht aus einem oder mehreren Ziel-Posen, welche einzeln auf direktem Weg angesteuert werden, bis sich der Roboter auf einen Grenzwert angenähert hat, woraufhin der nächste Wegpunkt angesteuert wird. Sobald ein Wegpunkt erreicht wurde wird diese Information als Feedback-Message an den Client gesendet und der nächste Wegpunkt als Ziel gesetzt. Die Action kann während der Ausführung über die entsprechende Schnittstelle abgebrochen werden und der Executor behandelt dies wie ein erfolgreiches Abschließen aller Wegpunkte und stoppt den Roboter. 

Die parallele Ausführung von Goals und das Subscriben/Publishen auf Topics stellt eine Schwierigkeit in einer einzelnen Node dar, weshalb für letztere Aufgaben eine WatchDog Node erstellt wurde, welche die vom Path Executor erstellten Controller-Value-Befehle published und die aktuelle Pose des Roboters aus den /odom-Messages liest und an den Path Executor weitergibt.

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

`ros2 run omniwheel path_exec

**Notwendige andere Nodes**:
* Teensy Node
* (Path Visualizer)

Auf dem RaspberryPi wird die Teensy Node beim Hochfahren automatisch gestartet, siehe [Systemd Services](https://github.com/baldhat/omniwheel/wiki/Systemd-Services).