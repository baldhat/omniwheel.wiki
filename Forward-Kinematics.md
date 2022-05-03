Die Kinematik wird auf dem RaspberryPi anhand der vom Teensy gesendeten Motorschritte berechnet. Der Code hierfür findet sich sowohl in der [Stand-Alone Python Implementierung](https://github.com/baldhat/omniwheel/blob/dev/python/pygameController.py) als auch in der ROS2 [Teensy Node](https://github.com/baldhat/omniwheel/blob/dev/omniwheel_ros/src/omniwheel/omniwheel/teensy_node.py).

### Kinematik
Das kinematische Modell berechnet aus der Drehung der drei Räder die Translation und Rotation des Roboters. Das Modell wurde aus [diesem Paper](https://mdpi-res.com/d_attachment/sensors/sensors-16-01658/article_deploy/sensors-16-01658.pdf) übernommen. In diesem Paper wurden Geschwindigkeiten genutzt, ich benutze allerdings in meiner Implementation die vom Teensy gesendeten Motorschritte. Da die Schritte immer im gleichen Zeitabstad (50ms) geschickt werden, handelt es sich bei ihnen implizit auch um Geschwindigkeiten (in der Einheit "Schritte pro 50ms"). Anhand der Anzahl der Schritte pro Motorumdrehung und der bekannten Umsetzung von Motor zur Rad, zusammen mit dem bekannten Durchmesser des Rades lässt sich somit die Geschwindigkeit der einzelnen Räder ausrechnen. Aus der Geschwindigkeit der Räder lassen sich nun Translationsgeschwindigkeit v, Richtung der Translation alpha und Winkelgeschiwndigkeit omega durch folgende Beziehungen berechnen:

<img src="https://render.githubusercontent.com/render/math?math=v = \sqrt{\left(\frac{v_a %2b v_b - 2v_c}{3}\right)^2 + \frac{\left(v_a - v_b\right)^2}{3}}"> <br>

<img src="https://render.githubusercontent.com/render/math?math=\alpha = 270 - \tan^{-1}\left(\frac{\sqrt{3}(v_a - v_b)}{v_a %2b v_b - 2v_c}\right)"> <br>

<img src="https://render.githubusercontent.com/render/math?math=\omega = \frac{v_a %2b v_b - 2v_c}{3R}">

Die Gleichung für alpha Unterscheidet sich von der im oben angegebenen Paper, da diese den Winkel von der x-Achse aus messen, wir aber von der y-Achse.
