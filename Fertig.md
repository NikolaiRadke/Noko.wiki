#Fertig!

Endlich. Viel Arbeit, aber beim Anblick dieses frechen Kerls war es das bestimmt wert. Jetzt sind es nur noch wenige kleine Schritte.

###Hülle

An NOKOs Äußerem fehlt nur noch der **Potiknopf**. Anschrauben. Da kann man wirklich nicht viel falsch machen.

###Programmierung

Da über dem Ultraschallsensor jetzt Stramin und Fleece liegen, muss die Reaktionszeit angepasst werden, damit NOKO sich nicht selber "sieht". Ab Zeile **100** im Quelltext stehen folgende Zeilen:

```
// Developer options
#define pwd_delay     50  // Button debounce
#define reaktionszeit 70  // Startup time for the amplifier
#define sensor        10  // Ultrasonic: with cover 10, without 25
#define vol_mp3       30  // JQ6500 volume 0-30
#define vol_radio     10  // Si4703 volume 0-15
```
* Bei `#define sensor 10` muss nun eine **25** eingetragen werden. Sollte das nicht ausreichen, kann der Wert auch auf 30 oder evtl. etwas mehr erhöht werden. Das ist aber bisher noch nicht vorgekommen.  

* Wem die **Taster** zu hektisch sind, der kann bei `define pwd_delay 50` die Zeit zur Tastenentprellung etwas erhöhen.  

* Auch die **Lautstärke** von **Radio** und **MP3-Modul** kann noch angepasst werden, wenn z.B. die Differenzen zu hoch sind.  



* Potiknopf  
* Programmierung anpassen  

