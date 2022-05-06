### PlatformIO
Zur Programmierung des Teensy 4.1 Microcontrollers wurde PlatformIO verwendet.
PlatformIO ist ein Multi-Platform Buildsystem und Library Manager und wird auf allen gängigen Betriebssystemen unterstützt. Hier wird PlatformIO genutzt, um auf dem Laptop in gewohntem Environment zu Coden und dann über das Netzwerk den an dem RaspberryPi angeschlossenen Teensy zu programmieren. Dafür muss sowohl auf dem PC als auch auf dem RaspberryPi mindestens PlatformIO Core installiert sein. Auf dem PC kann auch die PlatformIO IDE installiert werden, diese beinhaltet dann schon den PlatformIO Core.
https://docs.platformio.org/en/latest//core/index.html

### Installation
Zur Installation reicht es aus den Schritten auf der offiziellen PlatformIO Website (https://docs.platformio.org/en/latest//core/installation.html) zu folgen. PlatformIO Core muss sowohl auf dem Computer auf dem entwickelt werden soll als auch auf dem RaspberryPi installiert sein. Desweiteren muss der RaspberryPi über einen Internetzugang verfügen, eine Verbindung über das lokale Netzwerk reicht nicht aus.
Anschließend wird der RaspberryPi als Remote Agent registriert:

`pio remote agent start`

Hierfür kann es nötig sein sich zuerst zu authentifizieren:

`pio account login`

Anschließend kann auf dem Entwicklungs-PC mit dem Befehl

`pio remote device list`

eine Übersicht über die angeschlossenen Geräte abgerufen werden.

### Build und Deployment
Befindet man sich innerhalb eines PlatformIO Projekts (Das Projekt nennt sich hier teensy), gekennzeichnet durch den .pio Ordner und die platform.ini Konfirugations-Datei, kann man den Code kompilieren und auf den Teensy, angeschlossen am RaspberryPi, hochladen:

`pio remote run --target upload`

Die Serielle Schnitstelle des Teensy lässt sich ebenfalls mithilfe von PlatformIO remote öffnen:

`pio remote -a omniwheel device monitor -b 115200 --echo -f colorize -f send_on_enter`

Aufschlüsselung des Commands:
* -b 115200: Baudrate
* --echo: Eingaben nach dem Senden ausgeben. die Eingaben würden sonst verschwinden.
* -f colorize: Unterschiedliche Farben für Eingaben und Ausgaben
* -f send_on_enter: Eingaben erst senden, wenn die Eingabetaste gedrückt wurde

### Konfiguration
Damit PlatformIO den Code richtig kompilieren kann muss es die Zielplattform kennen. Diese wird im [platformio.ini](https://github.com/baldhat/omniwheel/blob/dev/teensy/platformio.ini) File spezifiziert. Hier wurde teensy als Platform und teensy41 als board angegeben. Somit kann PlatformIO automatisch die nötigen Treiber und Bibiliotheken herunterladen. 

Bei Problemen während des Kompilierens kann es helfen auf dem Remote-Computer (RaspberryPi) zu kompilieren:

`pio remote run --target upload --force-remote`

### Offizielle Dokumentation und Links:

PlatformIO Remote Command: https://docs.platformio.org/en/latest/plus/pio-remote.html

PlatformIO Quick Start: https://docs.platformio.org/en/latest/core/quickstart.html