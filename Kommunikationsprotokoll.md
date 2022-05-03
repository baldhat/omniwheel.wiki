### Serielle Schnitstelle
Zur Kommunikation mit dem Teensy wird die serielle Schnittstelle über USB verwendet. Eine Eigenheit des Teensys besteht darin, dass bei der Verwendung der seriellen Schnittstelle über USB als Baudrate immer die maximale Geschwindigkeit der USB Verbindung genutzt wird, unabhängig davon, welche Baudrate im Code angegeben wird. Im Code werden 4 Megabit angegeben, aber dies spiegelt nicht die tatsächliche Geschwindigkeit wieder.

### Kommunikationsprotokoll
Zur Kommunikation wurde ein simples textbasiertes Kommunikationsprotokoll entworfen. Dieses besteht aus Befehlen und Daten. Jeder Befehl kann zwischen 0 und 3 Parameter besitzen und die Bedeutung der Parameter ist von Befehl zu Befehl verschieden. Zwischen dem Befehl und den Parametern und zwischen den einzelnen Parametern wird zur Trennung ein Semikolon verwendet. Daten bestehen entweder aus einfachen Zahlen oder aus mehreren Zahlen getrennt durch Semikolons.

Jeder Befehl wird von geschweiften Klammern umgeben, um Beginn und Ende eines Befehls klar zu kennzeichnen. Daten die aus mehreren Zahlen bestehen müssen ebenfalls von geschweiften Klammern umgeben werden.

Der erste Teil eines Befehls ist ein einzelner Buchstabe, der eine Aktion oder Anfrage beschreibt. Die folgende Tabelle gibt eine Übersicht über die verfügbaren Befehle, deren Parameter und die zurückgegebenen Daten:

| Befehlszeichen  | Verfügbar in Zustand| Parameter 1 | Parameter 2 | Parameter 3 | Rückgabedaten | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| S  | Bereit | Geschwindigkeit in m/s als float | - | - | - | Einstellen der maximalen Geschwindigkeit eines Rades |
| s | Bereit | - | - | - | Geschwindigkeit in m/s als float | Abfragen der maximalen Geschiwndigkeit eines Rades |
| A  | Bereit | Max. Beschleunigung in m/s^2 als float | - | - | - | Einstellen der maximalen Beschleunigung eines Rades |
| a | Bereit | - | - | - | Max. Beschleunigung in m/s^2 als float | Abfragen der maximalen Beschleunigung eines Rades |
| M  | Bereit | Micro steps, Integer | - | - | - | Einstellen der Micro steps der Schrittmotortreiber |
| m | Bereit | - | - | - | Micro steps, Integer | Abfragen der Micro steps der Schrittmotortreiber |
| I  | Bereit | - | - | - | - | Aktivieren des Fahrmodus |
| E | Fahrmodus | - | - | - | - | Deaktivieren des Fahrmodus |
| I  | Bereit | Richtung, relativ zum Roboter, float, radians| Geschiwndigkeit, float, [0..1] | Winkelgeschwindigkeit, float, [0..1] | - | Gibt einen (neuen) Fahrbefehl |
| b | Bereit/Fahrmodus | - | - | - | Batteriespannung in Volt, float | Abfrage der Batteriespannung |

Zusätzlich zu diesen Befehlen meldet der Teensy alle 50ms über die serielle Schnittstelle die durchgeführten Schritte für jeden Motor in der Form
{stepsMotor1;stepsMotor2;stepsMotor3}. Die Schritte besitzen Vorzeichen, um die Drehrichtung des Motors zu kennzeichnen. Die Schritte werden verwendet um die [Vorwärtskinematik ](https://github.com/baldhat/omniwheel/wiki/Forward-Kinematics)des Roboters zu berechnen.

### Zustände
In der Tabelle sind zwei verschiedene Zustände angegeben, die bestimmen wann ein Befehl zulässig ist. Der Roboter ist im eingeschalteten Zustand stets in einem der beiden Zustände "Bereit" oder "Fahrmodus". Im Fahrmodus sind die Motoren eingeschaltet und der Roboter sendet seine durchgeführten Schritte. Im Zustand "Bereit" sind die Motoren ausgeschalten und es können Standardwerte geändert und ausgelesen werden. Das Auslesen der Batteriespannung ist in beiden Modi möglich.

Das Verhalten, dass der Roboter alle 100ms einen neuen Fahrbefehl erwartet oder ansonsten stoppt wird nicht im Teensy umgesetzt, sondern auf der Ebene der ROS2 Node. Siehe hierzu [Teensy Node](https://github.com/baldhat/omniwheel/wiki/Teensy-Node).

### Parser
Um Befehle zu parsen liest der Teensy solange aus der seriellen Schnittstelle, bis eine schließende gescheifte Klammer gefunden wird. Anschließend wird überprüft ob das Befehlszeichen in der Liste der verfügbaren Befehle zu finden ist. Falls ja, werden verfügbare Parameter eingelesen. Aus den Parametern und dem Befehlszeichen wird ein Command-Objekt erstellt, welches für die weitere Verarbeitung des Commands zur Verfügung gestellt wird.