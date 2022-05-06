## Transformationen und TF2
Transformationen in ROS2 erlauben es für jede Komponente eines Roboters ein lokales Koordinatensystem und ein Transformation zu einem übergeordneten Koordinatensystem zu definieren. Dadurch können beispielsweise Sensoren ihre Daten in einem lokalen Koordinatensystem veröffentlichen und TF2 rechnet diese automatisch in das Koordinatensytem des Roboters oder in ein globales Koordinatensystem um. Dies kann Visualisierungs- und Kinematikaufgaben erleichtern.

Die Koordinatensysteme (Frames genannt) sind immer in einer Baumstruktur aufgebaut. Jeder Frame kann nur genau einen Eltern-Frame haben, aber beliebig viele Kinder. Eine häufige Anordung der Frames im Robotikkontext ist im folgenden Diagramm gegeben:

![grafik](https://user-images.githubusercontent.com/22983362/167081769-c454998d-ee3c-4917-b144-83a0d5cf576c.png)

Diese ist im [REP-105 Standard](https://www.ros.org/reps/rep-0105.html) definiert und wird häufig um die Sensoren-Frames (wie beispielsweise Lidar-Link) erweitert.

<img src="https://user-images.githubusercontent.com/22983362/167077399-4532182f-f2d7-4f49-8a69-4a70d6d9d950.png" align="right" width=400>

Der `Earth`-Frame bezieht sich auf das globale Koordinatensystem der Erde und wird meist nur bei Outdoor-Robotern verwendet. Der `Map`-Frame ist das Koordinatensystem der Karte und statisch zum Earth-Frame. Die Transformation vom `map`-Frame zum `odom`-Frame gibt die Abweichung der lokalisierten Position des Roboters (durch beispielsweise SLAM) von der durch Odometrie bestimmten Position an. Die Transformation von `odom` zu `base_link` zeigt dann die Position des Roboters in der Karte an. 

Das Diagramm rechts zeigt die verschiedenen Frames und ihre Beziehungen in diesem Projekt. Da es sich um einen Indoor-Roboter handelt und noch keine Lokalisierung (außerhalb von Odometrie) stattfindet, gibt es auch keine `Earth`- und `map`-Frames. Die Transformation vom Odometrie-Frame zum `base_link` gibt also die durch Odometrie geschätzt Position des Roboters an. Von dort gibt es zwei statische Transformationen nach `lidar_link` (Der Frame in welchem das Lidar seine Punktewolke veröffentlicht) und nach `base_footprint` (Der Projektion des Roboter-Schwerpunktes auf die Ebene). Das Diagramm wurde mithilfe des [View Frame Tools](https://docs.ros.org/en/foxy/Tutorials/Tf2/Introduction-To-Tf2.html#tf2-tools) erstellt.

ROS2 bietet sowohl die Möglichkeit Transformationen mit einer eigenen Node zu publishen, als auch fertige Nodes, welche statische und veränderliche Transformationen veröffentlichen können. Die [Frame Publisher Node](https://github.com/baldhat/omniwheel/blob/dev/omniwheel_ros/src/omniwheel/omniwheel/frame_publisher.py) ist ersteres. Hier werden Nachrichten aus dem /odom-Topic gelesen und in eine Transformation von `odom` nach `base_link` umgewandelt. Die beiden anderen Transformationen werden vom Joint State Publisher, einem mitgelieferte ROS Package, aus dem URDF-File (Siehe unten) gelesen und gepublished.

### Ausführung Frame Publisher
Der Frame Publisher liegt im omniwheel Package und benötigt zur Ausführung folgende Packages:

`colcon build --packages-select omniwheel omniwheel_interfaces tf_transformations`

Der Frame Publisher wird automatisch über das Launch File all.launch.py (omniwheel Package) und workstation_launch.py (omniwheel Package) gestartet. Alternativ kann er manuell gestartet werden:

`ros2 run omniwheel frame_publisher`

## URDF



## RViz2

<img src="https://user-images.githubusercontent.com/22983362/167080205-b1fadf49-e311-42de-889a-f050db61049a.png" width="49%" align="left">
<img src="https://user-images.githubusercontent.com/22983362/167087234-1d465909-c8a1-43a8-86d7-706015f2e9d8.png" width="49%" align="right">

