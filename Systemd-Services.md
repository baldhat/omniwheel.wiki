## Systemd
Systemd ist eine Linux Software Suite, welche Service Konfigurationen über verschiedene Linux Distrubtionen hinweg vereinheitlicht. Systemd erlaubt die Beschreibung und Konfiguration von Services allein durch Textdateien. Eine Servicedatei endet immer auf die Endung .service und und befindet sich meist im Directory /etc/systemd/system/. Jede Servicedatei muss eine [Service] Section beinhalten, in welcher Ausführungstyp, Befehl zur Ausführung und Neustart-Verhalten angegeben werden können.

Sowohl die Teensy Node (teensy_ndoe) als auch der Controller Publisher (pscontroller) werden auf dem RaspberryPi über jeweils ein Systemd Konfigurationsfile gestartet. Da diese Files nicht im Code enthalten sind, hier die beiden Dateien:

`teensy_node.service:`
```
[Unit]
Description=Starts the ROS2 node connecting the teensy on the omniwheel to the ROS graph

[Service]
Type=simple
Restart=always
RestartSec=10
User=ubuntu
ExecStart=/bin/bash -c '\
        source /opt/ros/foxy/setup.bash; \
        source /home/ubuntu/omniwheel/omniwheel_ros/install/setup.bash; \
        ros2 run omniwheel teensy_node'

[Install]
WantedBy=multi-user.target
```

`pscontroller.service:`
```
[Unit]
Description=ROS2 Node publishing the controller value of a PS4 Controller

[Service]
Type=simple
Restart=on-failure
RestartSec=10
User=ubuntu
ExecStart=/bin/bash -c '\
        source /opt/ros/foxy/setup.bash; \
        source /home/ubuntu/omniwheel/omniwheel_ros/install/setup.bash; \
        ros2 run omniwheel pscontroller'

[Install]
WantedBy=multi-user.target
```

### Hinweise
Durch den Schlüssel `Restart=on-failure` wird sichergestellt, dass sich die beiden Nodes bei Abstürzen selbst neustarten. Dies geschieht nach 10 Sekunden (`RestartSec=10`). Zum Starten der Nodes wird eine neue bash-Shell gestartet, in welcher die ROS Umgebung und das Omni Wheel Projekt gesourced werden. Anschließend können die jeweiligen Nodes gestartet werden.

### Befehle
Um das automatische Starten eines Services beim Hochfahren zu aktivieren oder deaktiveren:

`sudo systemctl enable/disable <name>.service`

Manuelles Starten oder Stoppen eines Services:

`sudo systemctl start/stop <name>.service`

Um die Logs eines Services anzuzeigen:

`sudo journalctl -u <name>.service -e`

Die Flagge `-u` erlaubt die Auswahl der Logs eines bestimmten Services, die Flagge `-e` spezifiziert, dass direkt zum Ende des Logs gesprungen werden soll.


### Links:
Systemd Manpage: https://man7.org/linux/man-pages/man1/systemd.1.html