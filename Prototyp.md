#Bauanleitung Prototyp

Um überhaupt erst einmal ein sichtbares Ergebnis zu bekommen, ist es sinnvoll, NOKO nach und nach auf einem Steckbrett zusammen zu stellen. Mutige könnten diesen Schritt natürlich gerne überspringen.

### Minimale Konfiguration

Um NOKO läuffähig zu bekommen, werden, neben einem Steckbrett und Kabeln, minimal folgende Teile benötigt:

* Arduino Nano
* 4 Taster
* DS3231 Echtzeituhr-Modul
* 20x4 I2C LC-Display (Die Grafik zeigt ein falsches 16x2 Display.)
* 3 2,2kOhm Widerstände

![Minimal NOKO](http://www.nikolairadke.de/NOKO/minimal_noko.png)

Uhr und Display werden über den I2C-Bus mit dem Arduino verbunden. Dieser liegt bei **A4 (SDA)** und **A5 (SCL)**. Die Taster werden über den Analogport **A0** ausgelesen. Da NOKO laufend seinen Ladestand überprüft, ist es sinnvoll, zunächst auf lästige Warnhinweise zu verzichten. Über **A6** wird geprüft, ob NOKO gerade via USB geladen wird. An **A7** wird die Akkuspannung ausgelesen. Beide Ports werden nun mit **5V** verbunden.

Über den USB-Port wird NOKO mit Strom versorgt und sollte nach einigen Sekunden Die Uhrzeit anzeigen. Nicht wundern, wenn die **Tasten** träge reagieren. Ein vollständiger NOKO, insbesondere mit MP3-Modul, hat dieses Problem nicht mehr. Was NOKO nun im Einzelnen kann, wurde bereits in der [Anleitung](https://github.com/NikolaiRadke/NOKO/wiki/Anleitung) beschrieben.

[WIRD DEMNÄCHST FORTGESETZT]
