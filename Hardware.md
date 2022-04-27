### Chassis und Räder
Das Gestell und die Räder wurden von einem Vorgänger-Projekt übernommen. Es handelt sich um ein Zylinderförmiges Gestellt mit 35cm Durchmesser und einer Höhe von 9cm. Die Omni-Wheels sind in Abständen von 120° mit ihren Achsen radial angebracht. Diese Anordnung ermöglicht das holonomische Fahrverhalten des Roboters, mehr dazu im Abschnitt Forward Kinematics. Die Räder messen einen Radius von 5cm.

***

### Schrittmotoren und Treiber
Die Räder werden angetrieben von drei JK42HS34-0354 Schrittmotoren. Diese ermöglichen es dem Roboter ein Gesamtgewicht von 9kg zu erreichen. Die Schrittmotoren werden wiederum getrieben durch drei DRV8825 Stepper Motor Drivers. Die Treiber ermöglichen eine Micro-Stepping Auflösung von bis zu 32 Schritten und erlauben Motorspannungen von 8.2V bis 45V. Die Kommunikation mit dem Treiber erfolgt ohne aufwändiges Protokoll sondern über das Setzen von physischen Pins. Die Treiber wurden zusammen mit dem Teensy auf einer Platine verlötet, sind aber über Steckverbindungen austauschbar. Ein volles Verkabelungsdiagramm ist am Ende der Seite gegeben.

Datenblatt Schrittmotoren: https://ecksteinimg.de/Datasheet/Schrittmotor/JK42HS34-0354/JK42HS34-0354.pdf

Datenblatt Treiber: https://www.ti.com/lit/ds/symlink/drv8825.pdf
Schrittmotor | Schrittmotor Treiber
:-------------------------:|:-------------------------:
![Schrittmotor](https://github.com/baldhat/omniwheel/blob/dev/resources/images/stepper_motor.jpg) | ![Schrittmotor Treiber](https://github.com/baldhat/omniwheel/blob/dev/resources/images/stepper_driver_drv8825.jpg)


***

### Raspberry Pi 4 2GB
Der Raspberry Pi 4 ist ein Singleboard Computer, welcher das Gehirn des Roboters darstellt. Die vorliegende 2GB RAM Variante besitzt inene 4-Kern-Prozessor und zwei USB3 sowie zwei USB2 Anschlüsse, über welche der Teensy Mikroprozessor und das L515 Lidar angeschlossen sind. Auf dem Pi laufen die ROS-Nodes welche direkt mit der Hardware des Roboters interagieren und deshalb nicht remote ausgeführt werden können. Als Betriebssystem wurde Ubuntu 20.04 focal ausgewählt, da dieses das ROS2 Ökosystem nativ unterstützt. Die Stromversorgung des Pi wird über die GPIO Pins und einen DC-DC Converter umgesetzt.

RaspberryPi 4 Product Brief: https://datasheets.raspberrypi.com/rpi4/raspberry-pi-4-product-brief.pdf

![Raspberry Pi 4](https://github.com/baldhat/omniwheel/blob/dev/resources/images/raspberrypi.jpg)

### DC-DC Spannungswandler
Der LM-2596 Step Down DC-DC Voltage Converter hat eine Input Spanne von 4-40V und eine Output-Spanne von 1.25-37V.

### Teensy 4.1

### LiPo Batterien

### PS4 Controller

### Intel Realsense L515 und D455