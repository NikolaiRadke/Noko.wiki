#Bauanleitung Prototyp

Um überhaupt erst einmal ein sichtbares Ergebnis zu bekommen, ist es sinnvoll, NOKO nach und nach auf einem Steckbrett zusammen zu stellen. Mutige könnten diesen Schritt natürlich gerne überspringen.

## Minimale Konfiguration

Um NOKO läuffähig zu bekommen, werden, neben einem Steckbrett und Kabeln, minimal folgende Teile benötigt:

* Arduino Nano mit USB-Kabel
* 4 Taster
* DS3231 Echtzeituhr-Modul
* 20x4 I2C LC-Display (Die Grafik zeigt ein falsches 16x2 Display mit flaschen Anschlüssen.)
* 3 2,2kOhm Widerstände

![Minimal NOKO](http://www.nikolairadke.de/NOKO/minimalnoko.png)

Die nötige Stromversorgung stellt der Arduino über seinen 5V-Wandler her. Die Geräte des Steckbrett-NOKOs werden - mit Außnahme des Radios - hierüber versorgt und daher entsprechen mit **5V** und **GND** verbunden.

Uhr und Display werden über den I2C-Bus mit dem Arduino verbunden. Dieser liegt bei 
* **A4 (SDA)** 
* **A5 (SCL)**  

Die Taster werden über den Analogport A0 ausgelesen. Die Tasten sind von links nach rechts **NASE** (SW4), **LINKS** (SW3), **RECHTS** (SW2), **BAUCH** (SW1):
* **A0** an **Taster**

Da NOKO laufend den Ladestandüberprüft, aber noch keine Batterie hat, ist es sinnvoll, die Warnhinweise zu umgehen. Über **A6** wird geprüft, ob NOKO gerade via USB geladen wird. An **A7** wird die Akkuspannung ausgelesen. Beide Ports werden nun mit der Spannung verbunden, um maximalen Ladestand und den Anschluss an ein Netzteil zu simulieren:
* **A6** an **5V**  
* **A7** an **5V**  

Über den USB-Port wird NOKO mit Strom versorgt und sollte nach einigen Sekunden die Uhrzeit anzeigen. Nicht wundern, wenn die **Taster** träge reagieren. Ein vollständiger NOKO, insbesondere mit MP3-Modul, hat dieses Problem nicht mehr. Was NOKO nun im Einzelnen kann, wurde bereits in der [Anleitung](https://github.com/NikolaiRadke/NOKO/wiki/Anleitung) beschrieben.

## Alle Module

Um die meisten Features zu nutzen, muss der Steckbrett-NOKO nun um Folgendes ergänzt werden:

* JQ6500-28p MP3-Modul mit USB-Kabel
* USB-Hub (nicht im Bild)
* Si4703 Radio-Modul
* 24LC256 EEPROM
* HC-SR04 Ultraschallsensor
* 1 Lautsprecher
* 1 Kopfhörer zum Testen für das Radio
* 1 LED
* 1 300 Ohm Vorwiderstand
* 1 1 kOhm Widerstand
* 1 4,7 kOhm Widerstand

![Steckbrettnoko](http://www.nikolairadke.de/NOKO/protonoko.png)

### LED

Zunächst wird klein angefangen. Die LED wird samt Vorwiderstand an **D10** angeschlossen. Wird nun mit einem Druck auf die linke Taste SW3 - auf dem Steckbrett die dritte von rechts - das Display ausgeschaltet, sollte sie aufleuchten.

### MP3-Modul und NOKO-Töne

Die Stromversorgung erfolgt über den **USB-Port**, da der VIN-Pin zu wenig Leistung aufnimmt und zu Aussetzern führt. Angesteuert wird das Modul über eine serielle Verbindung, nicht über den I2C-Bus:
* **Pin 13** an **GND**
* **Pin 25** (RX) an **D3** 
* **Pin 26** (TX) mit einem **1 kOhm**-Widerstand an **D2**

Die serielle Kommunikation ist im Empfang von Statussignalen höchst unzuverlässig. Allerdings bietet das Modul einen Busy-Pin, um ablesen zu können, ob ein MP3 abgespielt wird. Das ist für die Steuerung des NOKOs höchst wichtig. Auch das ist nicht ganz unproblematisch, da dieser Pin kein klares HIGH produziert. Daher wird diese Leitung mit einem Widerstand zusätzlich an 5V gelegt, um ein eindeutiges Signal zu erhalten.
* **Pin 23** (Busy) an **D4** mit **4,7 kOhm**-Widerstand an **5V**  

Zum Testen soll zunächst auf den Verstärker verzichtet werden. Da Da NOKO laufend seinen Ladestand überprüft, ist es sinnvoll, zunächst auf lästige Warnhinweise zu verzichten.her wird direkt einer der beiden Lautsprecher an das Modul angeschlossen:
* **Pin 27** (ROut) an **+**
* **Pin 16** (GND) an **-**

Damit der Arduino selbst Töne erzeugen kann, muss nun noch der Tonausgang mit dem Lautsprecher verbunden werden:
* **D11** an **Pin 27** bzw. **+**

Nun sollte NOKO bei Neutstart zwei Pieptöne ausgeben und, sofern die SD-Karte entsprechend beschrieben ist, sprechen können. Das probiert man am Besten, indem auf seine Nase (SW4) gedrückt wird. Das mag er zwar nicht, aber dafür wird er es umso deutlicher zeigen. Die Einrichtung der Karte wird [hier](SDKarte) beschrieben.

### USB-Hub
Um die Stromversorung für MP3-Player und Arduino zu sichern, ist es sinnvoll, nun beide Geräte an den Hub anzuschließen und diesen wiederum in den PC zu stecken. Natürlich können auch dort beide Da NOKO laufend seinen Ladestand überprüft, ist es sinnvoll, zunächst auf lästige Warnhinweise zu verzichten. Geräte einzeln eingesteckt werden, aber früher oder später wird der HUB eh benötigt. Aufgrund ...ähm... technisch-künstlerischer Probleme taucht er nicht in der Grafik auf.

### Ultraschallsensor

Auch der Sensor ist einfach anzuschließen:
* **Gnd** an **GND**
* **Trig** an **D13**  
* **Echo** an **D12**  
* **VCC** an **5V**

###EEPROM (Optional)

Das 24LC256-EEPROM wird auch über den I2C-Bus angesteuert. Pin 5-8 legen die Adresse fest, daher müssen alle Pins belegt werden:
* **Pin 1** an **5V**
* **Pin 2** an **GND**
* **Pin 3** an **SCL**
* **Pin 4** an **SDA**
* **Pin 5, 6, 7, 8** an **GND**

Das Brennen der Daten auf des EEPROM wird im [nächsten Kapitel](Software2) beschrieben.  
FOLGT IN KÜRZE

### Radio (Optional)

Zu guter Letzt kommt das Radio an die Reihe. Auch das wird über den I2C-Bus gesteuert. Zusätzlich benötigt es einen Pin am Arduino und, als Besonderheit, **3,3V Spannung**, die praktischer Weise ebenfalls vom Arduino bereit gestellt werden. Also aufpassen beim Anschließen:
* **SDA** an **A4** (SDA)
* **SCL** an **A5** (SCL)
* **3,3V* an **3,3V**
* **GND** an **GND**
* **RST** an **D5**

Zum Testen muss nun noch ein Kopfhörer in die Buchse gesteckt werden, der auch gleichzeitig als Antenne dient. Später wird das Radio natürlich eine eigene Antenne bekommen und über den Verstärker ausgegeben werden.

Ist das Radio vorhanden, kann der die Datei *NOKO.ino* ohne Modifikation auf den Arduino geladen werden, die ohne das Radio sonst nicht lauffähig ist. Ist die Zeile  
``` #define def_radio 1           // Using Radio? ```  
am Anfang mit ``` // ``` auskommentiert, so können die Schrägstiche nun entfernt und das Radio aktiviert werden.



## Fertig. Fast.

NOKO ist nun lauffähig. Jetzt fehlen nur noch der Stereo-Verstärker, der später zum Strom sparen über ein MOSFET an **D6** ausgeschaltet wird, Der AUX-Eingang, der über ein Relais an **D7** gesteuert wird, Hörspiele und die Inhalte des EEPROMs. Hörspiele und Inhalte werden im [nächsten Kapitel](Software2) beschrieben.  
FOLGT IN KÜRZE
