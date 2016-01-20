g# Bauteile

NOKO benötigt einige Module und elektronische Teile, die hier einzeln aufgeführt werden. 

## Arduino Nano
Die beliebte Entwicklungsplattform mit ATMEL ATMEGA328-Microcontroller. Einfach zu programmieren, robust, stromsparend und klein. Und ganz besonders: als Nachbau (da OpenSource) günstig zu haben, als China-Clone bereits ab 2,50€. In diesem Fall ist aber zu beachten, dass diese Arduinos nicht mit einem FTDI-Chip, sondern mit der günstigen Variante CH340g bestückt sind. Das ist nicht weiter tragisch - zumindest unter Linux und IOS. Windows hingegen benötigt einen Treiber, den es z.B. [hierher](http://www.arduined.eu/files/CH341SER.zip) gibt.

Programmiert wird der Arduino über die Arduino IDE. Bisher passt mit 29k der NOKO-Sketch in den 30.5k Flash-Speicher, dennoch empfehle ich, mit Blick auf die Zukunft, [OptiBoot](https://github.com/Optiboot/optiboot) als Bootloader aufzuspielen. So erhöht sich der Flash-Speicher um weitere 1.5k, zudem ist die Upload-Geschwindigkeit schneller.

##Serielles LCD
