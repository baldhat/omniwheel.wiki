### Batterie-Management-Board und Überhitzungsschutz der Motoren
Derzeit werden die Batterien zum Laden aus dem Roboter entnommen und an ein externes Ladegerät angeschlossen. Desweiteren wird während der Nutzung des Roboters nur die Batteriespannung beider Batterien zusammen abgelesen. Ein externes Batterie-Management-Board mit Ladefähigkeit, Zellenweise-Spannungsüberwachung beider Batterien und eigenem Mikroprozessor und ROS2-Node wäre eine hilfreiche Weiterentwicklung. Hier könnten darüber hinaus auch Temperatur von Motoren und Batterie überwacht werden, um Überhitzung zu vermeiden.

### Testing in ROS2 und PlatformIO
Weder für die ROS Nodes noch für den Code auf dem Teensy bestehen Tests. Es sollte sich mit den Testmöglichkeiten in ROS und PlatformIO auseinandergesetzt und, wo passend, Tests hinzugefügt werden.

### Intelligenterer Path Executor
Der Path Executor besitzt derzeit Probleme beim Erkennen des Erreichens von Wegpunkten, was zu ungewünschten Drehungen oder Endlosschleifen führen kann. Eine intelligentere Erkennung oder das Hinzufügen von Splines um die Wegpunkte könnte das Abfahren erleichtern.

### Simultaneous Localization and Mapping
Um autonomes Fahren des Roboters zu ermöglichen, muss er in der Lage sein sich in der Umgebung zu lokalisieren und gleichzeit eine Karte der Umgebung aufzubauen. Hierzu wurden bereits einige Ansätze ausprobiert, aber bisher ohne Erfolg. Mithilfe [dieses SLAM-Pakets](https://github.com/rsasaki0109/lidarslam_ros2) konnte zwar eine Punktewolke erzeugt werden, diese war allerdings fehlgeformt und auf den angebotenen Topics wurden keine Nachrichten gesendet. Für die Benutzung eines Karten-erstellenden SLAM Algorithmus wie [Cartographer](https://github.com/cartographer-project/cartographer) müssten die Lidar-Daten / Punktewolken zuerst in Laser-Scanner-Daten umgewandelt werden.