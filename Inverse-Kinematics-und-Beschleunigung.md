Der Code zu diesem Abschnitt befindet sich [hier](https://github.com/baldhat/omniwheel/blob/dev/teensy/src/main.cpp).

### Inverse Kinematics
Die Inverse Kinematik für den Omni Wheel Roboter beschreibt, wie ein Bewegungsbefehl, bestehend aus relativem Winkel der Translation, Bewegungsgeschwindigkeit und Rotationsgeschwindigkeit, in Geschwindigkeitsbefehle für die einzelnen Motoren umgerechnet werden kann. Die berechneten Geschwindigkeiten für die einzelnen Motoren können dann, wie im [vorangegangenen Abschnitt](https://github.com/baldhat/omniwheel/wiki/Motor-Treiber-Code) beschrieben, an die Treiber übermittelt werden. 

Als Grundlage für die Implementation der Inversen Kinematik wurde [dieses Paper](https://www.researchgate.net/profile/Fernando-Ribeiro-16/publication/228786543_Three_omni-directional_wheels_control_on_a_mobile_robot/links/0deec522f23a113c0a000000/Three-omni-directional-wheels-control-on-a-mobile-robot.pdf?origin=publication_detail) verwendet. Es zeigt sich, dass sich die Motorgeschwindigkeiten aus der Überlagerung der berechneten Geschwindigkeiten für Rotation und Translation ergeben. Die Rotation ist der einfachere Fall, da alle drei Räder radial angebracht sind. Hierzu muss die gewünschte Winkelgeschwindigkeit nur in die Geschwindigkeit der Räder umgerechnet werden:

<img src="https://render.githubusercontent.com/render/math?math=v_{Rad,ang}=\omega\cdot%20r">

Die Geschwindigkeit der Räder für die Translation lässt sich aus der Projektion des Translationsvektors auf die Bewegungsachsen der Räder berechnen. Die Geschwindigkeit eines Rades ergibt sich dann zu:

<img src="https://render.githubusercontent.com/render/math?math=v_{Rad,tra}=velocity\cdot%20\cos{(WheelDriveDirection_n%20-%20DesiredDirection)}">

<img src="https://user-images.githubusercontent.com/22983362/166415741-5d0db88d-0348-4a6a-949a-b08232e06493.png" width=800>

Die Grafik zeigt die Projektion des Translationsvektors mit Winkel alpha auf die Bewegungsaxen der einzelnen Motoren. Quelle: https://www.researchgate.net/profile/Fernando-Ribeiro-16/publication/228786543_Three_omni-directional_wheels_control_on_a_mobile_robot/links/0deec522f23a113c0a000000/Three-omni-directional-wheels-control-on-a-mobile-robot.pdf?origin=publication_detail

Um die maximale Geschwindigkeit der Motoren nicht zu überschreiten sind sowohl Translations- als auch Winkelgeschwindigkeits-Anteile der Räder begrenzt. Für die Drehung des Roboters stehen 30% der maximalen Drehgeschwindigkeit eines Rades zur Verfügung, zur Translation 70%. Die Geschwindigkeiten werden an die Steuerung im Intervall von 0 bis 1 übergeben. Möchte man also den Roboter mit voller Geschwindigkeit nach vorne fahren lassen, sendet man als Winkel 0, als Geschwindigkeit 1 und als Rotationsgeschwindigkeit 0. Dann fährt der Roboter mit 70% seiner maximalen Radgeshwindigkeit nach vorne. Möchte man währenddessen, dass sich der Roboter mit maximaler Geschwindigkeit nach links dreht, so sendet man zusätzlich eine 1 für die Rotationsgeschwindigkeit. 

So ergbit sich zusammenfassend für die Inverse Kinematik folgende Formel:

<img src="https://render.githubusercontent.com/render/math?math=(v_a,v_b,v_c)=v \cdot v_{max} \cdot 0.7 \cdot \begin{pmatrix} cos(30-\alpha) \\ cos(150-\alpha) \\ cos(270-\alpha) \end{pmatrix} %2b \omega \cdot 0.3 \cdot \omega_{max}"> [(1)](https://mdpi-res.com/d_attachment/sensors/sensors-16-01658/article_deploy/sensors-16-01658.pdf)

mit v zwischen 0 und 1, omega zwischen 0 und 1 und alpha zwischen 0° und 360°.

Der Code zu diesem Abschnitt befindet sich in der Funktion udpateTargets(Command command).

### Beschleunigung
Über die Inverse Kinematik können die Zielgeschwindigkeiten der Räder berechnet werden. Der Roboter muss nun zu diesen Geschwindigkeiten beschleunigen. Hierzu ist es hilfreich den Ablauf der Steuerung zu skizzieren:
Wenn ein neuer Bewegungsbefehl (Richtung, lineare Geschwindigkeit, Winkelgeschwindigkeit) eintrifft werden mithilfe der inversen Kinematik die Zielgeschwindigkeiten für die drei Räder berechnet. Anschließend wird dem Rad mit der größten Differenz zwischen derzeitiger Geschwindigkeit und Zielgeschwindigkeit die maximale Beschleunigung zugeordnet und den anderen Rädern anteilsmäßig nach ihren nötigen Geschwindigkeitsänderungen relativ zur größten Geschwindigkeitsänderung eine Beschleunigung zugeteilt. So wird sichergestellt, dass alle Räder gleichzeitig mit der Beschleunigung zur Zielgeschwindigkeit fertig werden, bzw. dass das Verhältnis der Radgeschwindigkeiten zueinander immer dem Verhältnis, das aus aus der Kinematik bestimmt wurde, entspricht.

Alle 50ms wird nun die tatsächliche Geschwindigkeit der Räder aktualisiert, basierend auf ihren jeweiligen Beschleunigungen. Sollte sich das Vorzeichen der Geschwindigkeit ändern, wird auch der Status des DIR-Pins angepasst. 

Der Code zu diesem Abschnitt befindet sich in den Funktionen updateTarget und updateVelocities.