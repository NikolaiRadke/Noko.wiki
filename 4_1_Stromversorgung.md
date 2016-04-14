#Bauanleitung Technik  

WIRD GERADE ERSTELLT

##Teil 4.1: Stromversorgung  

Nun werden die **Module** an der Platine angebracht und deren **Stromversorgung** gemacht. Die Lötbrücken auf der Rückseite werden hier gold dargestellt. Aus Gründen der Übersichtlichkeit werden hier und in den folgenden Grafiken (wie schon bei der oberen Platine) eher schematisch dargestellt. Für ordentliche Verlegung ist jeder selbst verantwortlich :-)  

![Layout unten](http://www.nikolairadke.de/NOKO/NOKO_layout_up_power_wiki2.png)  
[Vergrößern](https://github.com/NikolaiRadke/NOKO/blob/master/schematics/NOKO_layout_up_power.png)   

* **Lademodul TP4056**  
Zuerst wird das Lademodul angebracht. Dazu müssen zuvor **vier Pins** eingelötet werden. **IN+** und **IN-** kommen vom USB-Port, der über den Stecker **S2** verbunden ist. **BAT+** und **BAT-** werden mit der **Batterie** sowie dem **Step-up-Modul** an **VIN+** und **VIN-** verlötet. 

* **Step-up-Modul MP3608**  
Das zuvor eingestellte Modul wird ebenfalls mit **vier Pins** versehen und auf die Platine gelötet. Der Verstärker wird über die erstellte Lötbrücke versorgt, die untere 6,5V-Bahn mit **VOUT+** verbunden.  

* **Stecker S2**  
Ladespannung und Ein-/Ausschalter über das Poti werden hierüber gelegt. **Alle Pins** werden verlötet. Von hier führt auch ein Kabel über ein weiteres, kurzes Kabel zum **1,0K-Widerstand**. Die Pinbelegung wurde bereits im [Teil 3: Kabel](3_Kabel) vorgestellt.    

* **USB-Hub**  
Das vordere Anschlusskabel wird von der Buchse befreit und aufgetrennt. **USB+, D- weiß, D+ grün** werden mit **S2** verbunden, **GND** unten auf die GND-Leiste, wo auch ein Siebkondensator sitzt.  

* **Regulator**
Der L4940V5 wird, wie kann es anders sein, an der **6,5V-Leiste** und an der **GND-Leiste** angeschlossen. Der Ausgang mit den regulierten **5V** kommt an die **5V-Leiste**, ganz unten an der Platine. Von dort werden dann die anderen Module mit Spannung versorgt.  

* **Arduino Nano**  
Endlich! NOKOs Herz! NOKOs Hirn! Und in Anbetracht dessen, was er so von sich gibt, offenbar auch ein wesentlicher Bestandteil seines Verdauungstraktes.  
Seine Spannung erhält er über die **5V-Leiste** ganz unten, die wiederum an den **5V**-Pin angeschlossen wird. Dieser Pin ist nicht nur, entgegen weitläufiger Meinung, ein Ausgang, sondern auch ein Eingang, sofern regulierte 5V angelegt werden. Über den eigenen Regulator bei VIN wären 5V zu wenig, dort würde zu viel abfallen, und mit den 6,5V über VIN erzeugt das MP3-Modul entsetzliche Störgeräusche. **GND** wird am an der unteren **GND-Leiste** angelegt. Auf der von oben gesehen linken Seite wird eine Verbindung von der unteren **GND**-Leite zur oberen **GND**-Leiste gelegt.  
**3,3V** soll an die **3,3V**-Leiste in der Mitte. Von dort wird einmal das Radio versorgt.  

* **MP3-Modul**  
Das JQ6500-28p bekommt die Spannung am **VIN-Pin** über die **5V-Leiste** und **GND** über die obere **GND-Leiste**. Alle GND-Anschlüsse sind verbunden, durch die Kupferstreifen und durch eine zuvor angebrachte **Lötbrücke**.

* **Stecker S1**  
