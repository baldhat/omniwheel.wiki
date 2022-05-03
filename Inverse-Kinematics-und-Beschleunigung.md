Der Code zu diesem Abschnitt befindet sich [hier](https://github.com/baldhat/omniwheel/blob/dev/teensy/src/main.cpp).

### Inverse Kinematics
Die Inverse Kinematik für den Omni Wheel Roboter beschreibt, wie ein Bewegungsbefehl, bestehend aus relativem Winkel der Translation, Bewegungsgeschwindigkeit und Rotationsgeschwindigkeit, in Geschwindigkeitsbefehle für die einzelnen Motoren umgerechnet werden kann. Die berechneten Geschwindigkeiten für die einzelnen Motoren können dann, wie im [vorangegangenen Abschnitt](https://github.com/baldhat/omniwheel/wiki/Motor-Treiber-Code) beschrieben, an die Treiber übermittelt werden. 

Als Grundlage für die Implementation der Inversen Kinematik wurde [dieses Paper](https://www.researchgate.net/profile/Fernando-Ribeiro-16/publication/228786543_Three_omni-directional_wheels_control_on_a_mobile_robot/links/0deec522f23a113c0a000000/Three-omni-directional-wheels-control-on-a-mobile-robot.pdf?origin=publication_detail) verwendet. Es zeigt sich, dass sich die Motorgeschwindigkeiten aus der Überlagerung der berechneten Geschwindigkeiten für Rotation und Translation ergeben. Die Rotation ist der einfachere Fall, da alle drei Räder radial angebracht sind. Hierzu muss die gewünschte Winkelgeschwindigkeit nur in die Geschwindigkeit der Räder umgerechnet werden:

![f1]

Die Geschwindigkeit der Räder für die Translation lässt sich aus der Projektion des Translationsvektors auf die Bewegungsachsen der Räder berechnen. Die Geschwindigkeit eines Rades ergibt sich dann zu:

![f2]

<img src="https://user-images.githubusercontent.com/22983362/166415741-5d0db88d-0348-4a6a-949a-b08232e06493.png" width=800>

Die Grafik zeigt die Projektion des Translationsvektors mit Winkel alpha auf die Bewegungsaxen der einzelnen Motoren. Quelle: https://www.researchgate.net/profile/Fernando-Ribeiro-16/publication/228786543_Three_omni-directional_wheels_control_on_a_mobile_robot/links/0deec522f23a113c0a000000/Three-omni-directional-wheels-control-on-a-mobile-robot.pdf?origin=publication_detail


Der Code zu diesem Abschnitt befindet sich in der Funktion udpateTargets(Command command).

### Beschleunigung
Über die Inverse Kinematik können die Zielgeschwindigkeiten der Räder berechnet werden. Der Roboter muss nun zu diesen Geschwindigkeiten beschleunigen. Hierzu ist es hilfreich den Ablauf der Steuerung zu skizzieren:
Wenn ein neuer Bewegungsbefehl (Richtung, lineare Geschwindigkeit, Winkelgeschwindigkeit) eintrifft werden mithilfe der inversen Kinematik die Zielgeschwindigkeiten für die drei Räder berechnet. Anschließend wird dem Rad mit der größten Differenz zwischen derzeitiger Geschwindigkeit und Zielgeschwindigkeit die maximale Beschleunigung zugeordnet und den anderen Rädern anteilsmäßig nach ihren nötigen Geschwindigkeitsänderungen relativ zur größten Geschwindigkeitsänderung eine Beschleunigung zugeteilt. So wird sichergestellt, dass alle Räder gleichzeitig mit der Beschleunigung zur Zielgeschwindigkeit fertig werden, bzw. dass das Verhältnis der Radgeschwindigkeiten zueinander immer dem Verhältnis bestimmt aus der Kinematik entspricht.

Alle 50ms wird nun die derzeitige Geschwindigkeit der Räder aktualisiert, basierend auf ihren jeweiligen Beschleunigungen. Sollte sich das Vorzeichen der Geschwindigkeit ändern, wird auch der Status des DIR-Pins angepasst. Sollte die 

Der Code zu diesem Abschnitt befindet sich in den Funktionen updateTarget und updateVelocities.


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=v_{Rad,ang}=\omega\cdot%20r
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=v_{Rad,tra}=velocity\cdot%20\cos{(WheelDriveDirection_n%20-%20DesiredDirection)}
