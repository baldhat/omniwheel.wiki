### Chassis und Räder
Das Gestell und die Räder wurden von einem Vorgänger-Projekt übernommen. Es handelt sich um ein Zylinderförmiges Gestellt mit 35cm Durchmesser und einer Höhe von 9cm. Die Omni-Wheels sind in Abständen von 120° mit ihren Achsen radial angebracht. Diese Anordnung ermöglicht das holonomische Fahrverhalten des Roboters, mehr dazu im Abschnitt Forward Kinematics. Die Räder messen einen Radius von 5cm.


<p align="middle">
  <img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/robot.jpg" width="48%" />
  <img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/rad.jpg" width="48%" /> 
</p>

***

### Schrittmotoren und Treiber
Die Räder werden angetrieben von drei JK42HS34-0354 Schrittmotoren. Diese ermöglichen es dem Roboter ein Gesamtgewicht von 9kg zu erreichen. Die Schrittmotoren werden wiederum getrieben durch drei DRV8825 Stepper Motor Drivers. Die Treiber ermöglichen eine Micro-Stepping Auflösung von bis zu 32 Schritten und erlauben Motorspannungen von 8.2V bis 45V. Die Kommunikation mit dem Treiber erfolgt ohne aufwändiges Protokoll sondern über das Setzen von physischen Pins. Die Treiber wurden zusammen mit dem Teensy auf einer Platine verlötet, sind aber über Steckverbindungen austauschbar. Ein volles Verkabelungsdiagramm ist am Ende der Seite gegeben.

Datenblatt Schrittmotoren: https://ecksteinimg.de/Datasheet/Schrittmotor/JK42HS34-0354/JK42HS34-0354.pdf

Datenblatt Treiber: https://www.ti.com/lit/ds/symlink/drv8825.pdf

<p align="middle">
    <img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/stepper_motor.jpg" width="48%"> 
    <img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/stepper_driver_drv8825.jpg" width="48%"> 
</p>

***

### Raspberry Pi 4 2GB
Der Raspberry Pi 4 ist ein Singleboard Computer, welcher das Gehirn des Roboters darstellt. Die vorliegende 2GB RAM Variante besitzt inene 4-Kern-Prozessor und zwei USB3 sowie zwei USB2 Anschlüsse, über welche der Teensy Mikroprozessor und das L515 Lidar angeschlossen sind. Auf dem Pi laufen die ROS-Nodes welche direkt mit der Hardware des Roboters interagieren und deshalb nicht remote ausgeführt werden können. Als Betriebssystem wurde Ubuntu 20.04 focal ausgewählt, da dieses das ROS2 Ökosystem nativ unterstützt. Die Stromversorgung des Pi wird über die GPIO Pins und einen DC-DC Converter umgesetzt.

RaspberryPi 4 Product Brief: https://datasheets.raspberrypi.com/rpi4/raspberry-pi-4-product-brief.pdf

<img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/raspberrypi.jpg" width="500">

***

### DC-DC Spannungswandler
Der LM-2596 Step Down DC-DC Voltage Converter hat eine Input Spanne von 4-40V und eine Output-Spanne von 1.25-37V. Der Spannungswandler wird dafür genutzt den Raspberry Pi mit 5V zu versorgen. 

<img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/voltage_converter.jpg" width="500">

***

### Teensy 4.1
Der Teensy ist ein Microcontroller, welcher eingesetzt wird um die Motor-Treiber anzusprechen und Bewegungsbefehle in Motor-Befehle umzurechnen. Es handelt sich beim Teensy 4.1 um einene IMXRT1062 Prozessor mit 600MHz Clock Frequenz und 512KB RAM. Der Teensy wurde ausgewählt, da ein Arduino Uno nicht die nötige CPU Frequenz hat um die Schrittmotor-Treiber mit ausreichender Geschwindigkeit anzusprechen, da beim Micro-Stepping mit 32 Zwischenschritten Perioden im zweistelligen Mikrosekunden-Bereich notwendig sind.

Prozessor Datasheet: https://www.pjrc.com/teensy/IMXRT1060RM_rev2.pdf

Teensy Website: https://www.pjrc.com/store/teensy41.html

<img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/teensy41.jpg" width="500"> <img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/platine.jpg" width="500">

***

### LiPo Batterien
Zur Stromversorgung des Roboters werden zwei 3S Lipo Akkus verwendet, welche den Roboter mit 22-24.6V versorgen. 

<img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/batterie.jpg" width="500">

***

### PS4 Controller
Zur manuellen Steuerung des Roboters kann ein PS4 Controller verwendet werden, welcher über Bluetooth mit dem RaspberryPi verbunden wird und so Bewegungsbefehle senden kann.

<img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/controller.jpg" width="500">

***

### Intel Realsense L515
Die Intel Realsense Serie ist eine Reihe von Kameras und Lidaren für das Tiefensehen. Hier wird das Lidar L515 verwendet um eine 3D Punktewolke zu erstellen. Die Punktewolke kann später verwendet werden um SLAM-Algorithmen für Lokalisierung und Mapping zu testen. Das Lidar ist über die USB3 Schnitstelle am RaspberryPi angeschlossen. 
Das Lidar wurde aufgrund seines geringen Gewichts und der geringen Größe, als auch wegen seiner hohen Auflösungsfähigkeit ausgewählt.

Website: https://www.intelrealsense.com/lidar-camera-l515/

<img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/l515.jpg" width="500">

***

## Wiring Diagram
<img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/Schematic_Omniwheel_2022-04-27.svg">
<img src="https://github.com/baldhat/omniwheel/blob/dev/resources/images/omniwheel_system_overview.svg" width=800>