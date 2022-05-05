ROS2 bietet bereits einige vorgefertigte Interfaces/Nachrichtentypen für übliche Nutzungsfälle. Für den Omni Wheel Roboter wurden diese um eigene Typen erweitert, welche sich im omniwheel_interfaces-Package befinden:

Actions:
* Waypoints.action: Wird vom Waypoint Action Server verwendet. Die Request besteht aus einer Liste von Posen, das Feedback aus der zuletzt erreichten Pose und das Result aus der Endpose.

Messages (für Topics):
* ControllerValue.msg: Direction, Velocity und Rotation (angular velocity) für die Steuerung des Roboters. Die Message wird vom /controller_value-Topic verwendet. Die drei Werte stellen direkt die drei Werte aus dem Kommunikationsprotokoll zwischen Teensy und Teensy Node dar.
* MotorState.msg: Beinhaltet eine einfache Boolean Variable "enabled" welche den derzeitigen Zustand der Motoren angibt.
* Pose.msg: Stellt die Pose des Roboters in zwei Dimensionen dar und wird als Simplifizierung der gegebenen Pose von ROS verwendet, welche in 3 Dimensionen angegeben wird. Wird innerhalb des SetPose.srv und Waypoitns.action-Interfaces genutzt. 

Services:
* DriveConfig.srv: Beinhaltet sowohl in Request als auch in der Response die drei Konfigurationswerte Maximale Rad Geschwindigkeit, Maximale Rad Beschleunigung und Anzahl Micro Steps. Wird vom /drive_config-Service verwendet.
* EnableMotors.srv: Enthält als Request und Response jeweils eine einfache Boolean, welche den zu setzenden bzw. tatsächlichen Status der Motoren enthält.
* SetPose.srv: Enthält als Request und Response jeweils eine Pose, welche die zu setzende bzw. tatsächliche Pose des Roboters enthält.

