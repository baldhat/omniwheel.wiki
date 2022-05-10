# Dokumentation: Praxisprojekt zur Programmierung eines Omni Wheel Roboters
## Übersicht Themenbereich
Ziel des Praxisprojektes war die Programmierung einer Motorsteuerung, welche es erlaubt die drei Motoren eines Omni Wheel Roboters so anzusprechen, dass der Roboter Translationen und Rotationen auf der Ebene unabhängig voneinander ausführen kann. Im Verlauf des Projektes wurde die Aufgabenstellung erweitert um die Erstellung eines ROS2 Graphen und die Anbindung der Steuerung an diesen. Dadurch kann der Roboter modularer gestaltet werden und es konnten Fähigkeiten wie Wegpunktfahrten und Sensordaten-Visualisierung hinzugefügt werden.

## Aufbau der Dokumentation
* [Hardware](https://github.com/baldhat/omniwheel/wiki/Hardware)
* [Verbindungsaufbau mit Raspberry Pi](https://github.com/baldhat/omniwheel/wiki/Verbindungsaufbau-Raspberry-Pi)
* [PlatformIO mit Teensy](https://github.com/baldhat/omniwheel/wiki/PlatformIO-mit-Teensy)
* [Motor-Treiber Code](https://github.com/baldhat/omniwheel/wiki/Motor-Treiber-Code)
* [Inverse Kinematics / Beschleunigung](https://github.com/baldhat/omniwheel/wiki/Inverse-Kinematics-und-Beschleunigung)
* [Kommunikationsprotokoll](https://github.com/baldhat/omniwheel/wiki/Kommunikationsprotokoll)
* [Forward Kinematics](https://github.com/baldhat/omniwheel/wiki/Forward-Kinematics)
* [Konfiguration](https://github.com/baldhat/omniwheel/wiki/Konfiguration)
* [Einführung in ROS2 und Installation](https://github.com/baldhat/omniwheel/wiki/Einf%C3%BChrung-in-ROS2-und-Installation)
* [ROS2 Komponenten Übersicht](https://github.com/baldhat/omniwheel/wiki/ROS2-Komponenten-%C3%9Cbersicht)
* [Teensy Node](https://github.com/baldhat/omniwheel/wiki/Teensy-Node)
* [Controller Publisher](https://github.com/baldhat/omniwheel/wiki/Controller-Publisher)
* [Systemd Services](https://github.com/baldhat/omniwheel/wiki/Systemd-Services)
* [Path Visualizer](https://github.com/baldhat/omniwheel/wiki/Path-Visualizer)
* [Path Executor](https://github.com/baldhat/omniwheel/wiki/Path-Executor)
* [Transformationen, URDF und RViz2](https://github.com/baldhat/omniwheel/wiki/Transformationen,-URDF-und-RViz2)
* [Intel Realsense und Lidar Node](https://github.com/baldhat/omniwheel/wiki/Intel-Realsense-und-Lidar-Node)
* [Custom ROS Interfaces](https://github.com/baldhat/omniwheel/wiki/Custom-Interfaces)
* [Mögliche Anknüpfpunkte](https://github.com/baldhat/omniwheel/wiki/M%C3%B6gliche-Ankn%C3%BCpfpunkte)
* [Links und Quellen](https://github.com/baldhat/omniwheel/wiki/Links-und-Quellen)
* [Powerpoint Präsentation](https://github.com/baldhat/omniwheel/blob/dev/resources/PPPr%C3%A4sentation.pptx)


## Technologien
Eine Liste der wichtigsten verwendeten Programmiersprachen und Frameworks:
* C++ für den Microcontroller Code und Teile des ROS2 Graphen
* Python für die meisten ROS2 Nodes
* ROS2
* PlatformIO für die Programmierung des Microcontrollers

## Codestruktur
Der Ordner 'teensy' enthält das PlatformIO Projekt mit dem Code für den Microcontroller.
Im Ordner 'omniwheel_ros' befinden sich die ROS2 Packages. Die Packages tf_transformations und realsense-ros wurden aus Github Repositories geklont.

Im Package omniwheel befinden sich der Controller Publisher, die Python Implementation des Lidar Publishers, der Waypoint Action Server, der Path Visualizer, der Frame Publisher und die Teensy Node.
Im Package omniwheel_interfaces befinden sich die dazugehörigen Interfaces für Messages, Services und Actions.
Das Package omniwheel_visualizations enthält eine rviz2-Konfigurationsdatei zur Anzeige der Pointcloud2 Messages und des Roboters, ein URDF Description File zur Beschreibung des Robotermodells, und ein Launch File welches die Robot Description und die nötigen Joint States veröffentlicht, sowie rviz2 mit der genannten Konfiguration startet.