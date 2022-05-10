## Intel Realsense
Intel bietet mit der Realsense Reihe eine kostengünstige Möglichkeit für 3D Bildverarbeitung. In der Reihe gibt es sowohl das Lidar L515 sowie eine Auswahl an Stereokameras (D4xx). Das Lidar L515 wird inzwischen zwar nicht mehr fortgeführt, ist aber immer noch erhältlich und eignet sich sehr gut für die Verwendung in Innenräumen. Aufgrund der höheren Messgenauigkeit wurde sich für dieses Projekt für das L515 Lidar entschieden. 

### RealsenseSDK
Das RealsenseSDK bietet direkte und einfach verwendbare Schnittstellen zum Lidar und Verarbeitungspipelines für effizientes Filtern und konvertieren der Kameradaten für Python und C++. Das SDK kann auf [Windows](https://github.com/IntelRealSense/librealsense/releases/tag/v2.50.0) und [Ubuntu](https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md) installiert werden. Neben der API bietet das SDK auch fertige Anwendungen wie den Realsense Viewer, welcher Kamera/Lidar-Daten anzeigen kann und die verschiedenen Einstellungen graphisch konfigurierbar macht. Auf dem RaspberryPi wurde das SDK aus dem Source Code kompiliert und die nötigen udev-Regeln wurden bereits hinzugefügt.

## Lidar Node
Mithilfe des RealsenseSDK wurde eine Node erstellt, welche die Lidar Daten in eine Punktewolke umwandelt und auf dem /lidar/points-Topic veröffentlicht. Diese wurde sowohl in [Python](https://github.com/baldhat/omniwheel/blob/dev/omniwheel_ros/src/omniwheel/omniwheel/lidar/lidar_node.py)als auch in [C++](https://github.com/baldhat/omniwheel/blob/dev/omniwheel_ros/src/omniwheel_lidar/src/lidar_node.cpp) implementiert. Dies Ausführung auf dem RaspberryPi funktioniert zwar, hat aber eine sehr geringe Updaterate (zwischen 1 und 12 Frames pro Sekunde) und eine hohe Latenz. Allerdings ist die genaue Lokalisierung des Bottlenecks aufgrund des Zeitmangels nicht gelungen. Auch die Verwendung des von Intel gelieferten [ROS Publishers](https://github.com/IntelRealSense/realsense-ros) führte zu schwer erklärbaren Problemen (Ablehnung der Daten durch RViz2 mit Fehlerangabe "Unknown"). Deshalb wird die C++ Implementierung der Lidar Node empfohlen. 

Die Lidar Node in C++ bietet einen Service /enable_lidar an, welcher die Veröffentlichung der Punktewolke an- und ausschaltet. 

Durch das Feld 'frame_id' im Header der [PointCloud2-Messages ](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/PointCloud2.html)wird mitgeteilt, in welchem Frame die Daten aufgenommen wurden.

Realsense Viewer:

![grafik](https://user-images.githubusercontent.com/22983362/167110838-f0e9e5cd-86e5-430e-b5a1-acc31afd416a.png)

Punktewolke in Rviz2 gepublished durch die Lidar Node:

![grafik](https://user-images.githubusercontent.com/22983362/167111009-4e950506-8b8a-4a1a-b2e7-96178ffcfa74.png)


### Ausführung:
C++ Lidar Node:

`colcon build --packages-select omniwheel_lidar`

`ro2 run omniwheel_lidar lidar_node`

Python Lidar Node:

`colcon build --packages-select omniwheel omniwheel_interfaces`

`ros2 run omniwheel lidar_publisher`

### Links:
Librealsense Github: https://github.com/IntelRealSense/librealsense/tree/development#quick-start
Realsense Produktserie:https://www.intel.com/content/www/us/en/architecture-and-technology/realsense-overview.html
Realsense ROS: https://github.com/IntelRealSense/realsense-ros