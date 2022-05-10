# ROS2
Das Robot Operating System 2 basiert auf dem Publish/Subscribe Prinzip und bietet eine Möglichkeit die unterschiedlichen Komponenten eines Roboters auf einfache Art und Weise miteinander zu verbinden. Die Komponenten werden durch sogenannte Nodes dargestellt, welche sich gegenseitige im Netzwerk finden und miteinander kommunizieren können. Die Nodes bilden zusammen den ROS Graph und sind nur lose gekoppelt. So können die Nodes beispielsweise in unterschiedlichen Programmiersprachen erstellt werden (C++ und Python werden nativ unterstützt, weitere sogenannte Client Libraries werden von der Community zur Verfügung gestellt). Zur Kommunikation können die Nodes auf "Topics" Nachrichten veröffentlichen und auf diese horchen.

**Die offiziellen ROS2 Tutorials sind sehr zu empfehlen und sollten vor der Arbeit mit dem vorliegenden Code durchgearbeitet werden. (Link siehe Seitenende)**

ROS2 Concepts: https://docs.ros.org/en/foxy/Concepts.html

## Kommunikationsmöglichkeiten
### Topics:
Topics stellen eine n:m-Kommunikation zwischen Nodes dar und werden meist zum Austausch von Daten zwischen zwei oder mehr Nodes genutzt. Beispiele für Topics sind Beispielsweise /pose, auf welchem die Pose eines Roboters veröffentlicht werden könnte, /points, auf welchem 3D Punktewolken veröffentlicht werden könnten, oder /cmd_vel, wo Bewegungsbefehle gepublished werden könnten. Jede Topic versendet nur Nachrichten eines festgelegten Typs.

Nützliche Befehle:
* `ros2 topic list` Zeigt alle im Graph verfügbaren Topics an.
* `ros2 topic echo <topic_name>` Gibt die im Topic gesendeten Messages aus.
* `ros2 topic info <topic_name>` Zeigt Informationen wie Nachrichtentyp und Publisher/Subscriber-Count an. 

### Services:
Services basieren auf einem Call-And-Response-Modell und liefern somit nur Daten, wenn sie nach ihnen gefragt werden. Im Gegensatz zu Topi cs wird ein Service auch immer nur von einer einzigen Node zur Verfügung gestellt, es können aber beliebig viele Client-Nodes darauf zugreifen. Services können sowohl zum Abfragen von Daten als auch zur Auslösung von Aktionen genutzt werden. Wie bei den Topics sind die Nachrichten zwischen Client und Service typisiert.

Nützliche Befehle:
* `ros2 service type <service_name>` Zeigt den Nachrichtentyp dieses Services an.
* `ros2 service list` Gibt alle im Graphen verfügbaren Services aus.
* `ros2 service call <service_name> <type> [<request_in_yaml_format>]` Ruft einen Service mit der angegebenen Request auf und gibt das Result zurück.

### Actions:
Aktionen bestehen aus drei Teilen: Ein Goal, Feedback und ein Result. Aktionen stellen einen Aufgabenbefehl dar, der längere Zeit zum Ausführen benötigt, Feedback während des Ausführung liefert und zwischenzeitlich abgebrochen werden kann. Ein Action Client sendet ein Goal an den Action Server, welcher das Goal akzeptierten oder ablehnen kann. Wird das Goal angenommen beginnt der Server mit der Ausführung und sendet kontinuierlich Feedback an den Client. Nach Abschluss sendet der Server ein Ergebnis (Result) zurück und die Aktion ist beendet.

Nützliche Befehle:
* `ros2 action list` Zeigt Liste aller im Graph verfügbaren Actions an
* `ros2 action info <action_name>` Gibt Action-Typ, Client- und Server-Count aus.

### Interfaces:
Interfaces stellen den Typ einer Nachricht dar. So definieren sie bei Topics den Message-Typen, bei Services Anfrage- und Antwort-Typen und bei Actions sowohl Goal-, als auch Feedback- und Result-Typen.

Nützliche Befehle:
* `ros2 interface show <interface_name>` Zeigt die Elemente einer Nachricht dieses Typs an.
* `ros2 action send_goal <action_name> <action_type> <values>` Ruft ein Goal auf und gibt Feedback und Result aus.

## Installation
ROS2 muss mit der selben Distribution (hier Foxy) sowohl auf dem PC als auch auf dem RaspberryPi installiert sein. Der PC wird dazu verwendet aufwändigere Programme und Berechnungen auszuführen, während der RaspberryPi Sensordaten sammelt und die Kommunikation mit dem Teensy durchführt.

Auf dem RaspberryPi ist die Installation sehr einfach über Debian Packages möglich: https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html. ROS2 Foxy ist auf dem RaspberryPi bereits installiert, und wird bei der Anmeldung mit dem Nutzer ubuntu auch automatisch gesourced.

Auf einem Ubuntu PC oder einer virtuellen Ubuntu Maschine ist die Installation wie oben möglich. Auf Windows gibt es mit `choco` ebenfalls eine relativ einfache Installationsmöglichkeit: https://ms-iot.github.io/ROSOnWindows/GettingStarted/SetupRos2.html. 

Nach der ROS2 Installation müssen noch Abhängigkeiten installiert werden. Fehlt beispielsweise das transforms3d oder pygame package, so muss dieses mithilfe von pip in den site-packages Ordner des verwendeten Python Environments installiert werden. Beispielsweise für Windows:

`c:\opt\ros\foxy\x64\python.exe -m pip install pygame transforms3d`

## RQt
[RQt](https://docs.ros.org/en/foxy/Concepts/About-RQt.html), kurz für ROS Qt, aufbauend auf dem GUI Framework Qt, bietet durch Plugins viele Möglichkeiten zur Visualisierung und Steuerung des ROS Graph und der ROS Nodes. So kann beispielsweise eine graphische Übersicht über die verschiedenen Nodes, Topics und Services erstellt, Services angesprochen und auf Topics gelauscht und gepublished werden.

RQt ist in der Standardinstallation von ROS2 enthalten und kann über die Konsole gestartet werden:

`rqt`

Einmal gestartet können über den Reiter 'Plugins' Views ausgewählt und hinzugefügt werden.

RQt kann sehr gut verwendet werden um Nodes zu debuggen. Treten beispielsweise in der Kommunikation zwischen zwei Nodes Probleme auf, so können die Nodes mithilfe von RQt einzeln angesprochen werden oder auf das betroffene Topic gelauscht werden, um Fehlerquellen zu eliminieren.

## Links
* Offizielle ROS2 Tutorials: https://docs.ros.org/en/foxy/Tutorials.html
* Weitere Installationsmöglichkeiten: https://docs.ros.org/en/foxy/Installation.html
* How-to Guides: https://docs.ros.org/en/foxy/How-To-Guides.html