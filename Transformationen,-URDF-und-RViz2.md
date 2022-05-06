## Transformationen und TF2
Transformationen in ROS2 erlauben es für jede Komponente eines Roboters ein lokales Koordinatensystem und ein Transformation zu einem übergeordneten Koordinatensystem zu definieren. Dadurch können beispielsweise Sensoren ihre Daten in einem lokalen Koordinatensystem veröffentlichen und TF2 rechnet diese automatisch in das Koordinatensytem des Roboters oder in ein globales Koordinatensystem um. Dies kann Visualisierungs- und Kinematikaufgaben erleichtern.

Die Koordinatensysteme (Frames genannt) sind immer in einer Baumstruktur aufgebaut. Jeder Frame kann nur genau einen Eltern-Frame haben, aber beliebig viele Kinder. Eine häufige Anordung der Frames im Robotikkontext ist im folgenden Diagramm gegeben:

![grafik](https://user-images.githubusercontent.com/22983362/167081769-c454998d-ee3c-4917-b144-83a0d5cf576c.png)

Diese ist im [REP-105 Standard](https://www.ros.org/reps/rep-0105.html) definiert und wird häufig um die Sensoren-Frames (wie beispielsweise Lidar-Link) erweitert.

<img src="https://user-images.githubusercontent.com/22983362/167077399-4532182f-f2d7-4f49-8a69-4a70d6d9d950.png" align="right" width=400>

Der `Earth`-Frame bezieht sich auf das globale Koordinatensystem der Erde und wird meist nur bei Outdoor-Robotern verwendet. Der `Map`-Frame ist das Koordinatensystem der Karte und statisch zum Earth-Frame. Die Transformation vom `map`-Frame zum `odom`-Frame gibt die Abweichung der lokalisierten Position des Roboters (durch beispielsweise SLAM) von der durch Odometrie bestimmten Position an. Die Transformation von `odom` zu `base_link` zeigt dann die Position des Roboters in der Karte an. 



## RViz2

![grafik](https://user-images.githubusercontent.com/22983362/167080205-b1fadf49-e311-42de-889a-f050db61049a.png)
