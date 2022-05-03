### Problembeschreibung
Die erste Aufgabe in der Erstellung einer Steuerung für den Omniwheel Roboter bestand darin, die Schrittmotoren korrekt anzusprechen und mit der korrekten Geschwindigkeit zu drehen. Die Schrittmotortreiber wandeln High-Low-Spannungswechsel in Schritte um. Jedes Mal, wenn sich die Spannung am Step-Pin ändert führt der Motor einen halben Schritt aus. Die Pulse müssen also mit einer möglichst gleichmäßigen Frequenz ohne große Unterschiede in der Periode geschickt werden. Die Frequenz der Pulse ist dann proportional zur Radgeschwindigkeit. 

### Lösungsansätze
In meiner Arbeit an der Steuerung habe ich zwei Ansätze zur Erzeugung der Motorpulse in Erwägung gezogen:

1. Dauerschleife:
Der Microcontroller führt eine Dauerschleife aus, in welcher ständig überprüft wird, ob für einen der Motoren ein Wechsel des Pinstatus notwendig ist. Die Überprüfung erfolgt durch eine timer-Variable und eine Perioden-Variable für jeden Motor. Die Timer-Variable wird aktualisiert mit der Zeit in Mikrosekunden seit dem letzten Statuswechsel und anschließend mit der Perioden-Variable verglichen, welche die Zeit zwischen zwei Statuswechseln vorgibt. Wenn die Timer-Variable den Wert der Perioden-Variable erreicht hat, es also Zeit für einen Statuswechsel ist, wird der Wert des digitalen Pins umgekehrt und die Timer-Variable zurückgesetzt. Durch ändern der Perioden-Variable ist so eine Änderung der Geschwindigkeit möglich.
Damit diese Methode funktioniert muss die Laufzeit eines einzelnen Durchlaufes der Dauerschleife deutlich kleiner sein als die Periodendauer, da sonst große Abweichungen in den tatsächlichen Periodendauern entstehen können.

2. Hardware-Timer:
Der Teensy 4.1 bietet die Möglichkeit Hardware-Timer zu setzen, welche in einstellbaren Intervallen Hardware-Interrupts auslösen. In der Handler-Funktion eines solchen Interrupts kann beliebiger Code ausgeführt werden. Es ist also möglich durch Setzen des Timer-Intervalls und Umkehr des Pinstatus' innerhalb des Handlers die Motoren mit der gewünschten Geschwindigkeit anzusprechen. Da aber für jeden Motor ein eigener Timer benötigt wird können Race-Conditions auftreten. Dies wird besonders auffällig, wenn zwei oder mehr Motoren mit derselben Geschwindigkeit angesprochen werden. Dann lösen die Timer gleichzeitig einen Interrupt aus oder ein Timer unterbricht den Handler des anderen Timers. Dadurch können schnell Schritte verloren gehen und die Motoren haben effektiv verschiedene Geschwindigkeiten. Dies lässt sich umgehen indem für die Ausführungszeit der Handler Interrupts ausgeschalten werden. Das kann aber widerum dazu führen, dass Übertragungen der seriellen Schnittstelle zwischen Teensy und Host verloren gehen. Desweiteren kann es zu Race-Conditions zwischen der Hauptschleife des Programms, in welcher die Geschwindigkeiten geändert werden, und den Timer-Handlern kommen. 

Ein simpler Ansatz, der perfekte Periodendauern garantieren würde, ist der Einsatz einer blockierenden Delay-Funktion. Diese überprüft dauerhaft ob eine bestimmte Zeit vergangen ist und lässt den Programmablauf erst weiterlaufen, wenn die Zeit verstrichen ist. Dies ist hier aber keine valide Lösungsmöglichkeit, da hierdurch ein großer Teil der Rechenzeit des Prozessors verloren ginge. Desweiteren müssten Annahmen über die Laufzeit bestimmter Codeabschnitte getroffen werden, welche widerum zu Ungenauigkeiten führen würden.

### Lösung
Aufgrund der oben genannten Probleme habe ich mich für die Variante entschieden, die Motoren über eine Dauerschleife zu steuern. Da der Teensy 4.1 eine hohe Clock-Frequenz besitzt sollte das Problem des Verhältnisses von Periodendauer und Schleifendurchlaufdauer vernachlässigbar werden. Um diese Hypothese zu überprüfen habe ich die Maximalgeschwindigkeit eines Motors mit meiner Steuerung mit der Maximalgeschwindigkeit eines Motors unter Idealbedingungen, also einer Steuerung mithilfe einer Schleife die eine exakt gleichbleibende Periodendauer durch Delays garantiert, verglichen. Der Unterschied in den Maximalgeschwindigkeiten betrug circa 15%, was für dieses Praxisprojekt ein annehmbarer Wert ist. Er zeigt, dass meine Steuerung keine perfekte Frequenz erzeugt, aber auch keine großen Abweichungen auftreten.

Die Richtung der Motordrehung wird den Treibern über den DIR-Pin mitgeteilt. Alle 50ms wird dieser Pin bei Bedarf neu gesetzt, siehe [Kinematik/Beschleunigung](https://github.com/baldhat/omniwheel/wiki/Forward-Kinematics/).

Zur Umwandlung der Geschwindigkeit eines Rades in Metern pro Sekunde in die Dauer zwischen zwei Schritten in Mikrosekunden wurde folgende Formel verwendet:

![f1]

### Optimierungen
Um die Laufzeit eines einzelnen Schleifendurchlaufs zu minimieren wurden einige Optimierungen im Code durchgeführt, welche hier erläutert werden sollen.

Statt der digitalWrite-Funktionen der Arduino-Bibliothek, welche weiteres Verhalten neben dem Setzen eines digitalen Pins beinhalten, werden die Hardware-Register der Pins direkt gesetzt. Dies ist um ein Vielfaches schneller als die Arduino-Funktionen. Die Vorgehensweise wird in [diesem Post](https://forum.pjrc.com/threads/57717-port-and-toggle-question-T4?p=216620&viewfull=1#post216620) beschrieben. 

Anstelle der Führung einer Status-Variablen und der Überprüfung dieser bei jedem Status-Wechsel oder einer Überprüfung des Pin-Status bei jedem Status-Wechsel wird der Pin-Status nicht explizit überprüft, sondern der Bitwise-XOR-Operator wechselt den Pin-Status implizit ohne Kenntnis des derzeitigen Status.

Die Motortreiber unterstüzten Micro-Stepping mit bis zu 32 Zwischenschritten. Eine höhere Zahl von Micro-Steps führt zu einer geringeren Periodendauer der Step-Pulse aber auch zu einer gleichmäßigeren Motorbewegung. Um einen passenden Kompromiss zwischen diesen beiden Auswirkungen zu finden sind die Micro-Steps einstellbar und können zur Laufzeit programmatisch geändert werden.


### Links:

Datenblatt des DRV8825 Treibers: https://www.ti.com/lit/ds/symlink/drv8825.pdf

Erklärungsartikel zu Schrittmotoren: https://kem.industrie.de/elektromotoren/was-sind-schrittmotoren-welche-typen-gibt-es-und-wie-funktionieren-sie/

Anleitungsartikel zum DRV8825 Treiber: https://www.makerguides.com/drv8825-stepper-motor-driver-arduino-tutorial/


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{1000000}{velocity\cdot%20motorRevsPerSecondPerMeterPerSecond\cdot%20stepsPerRev}
