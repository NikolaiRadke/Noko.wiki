#NOKOs Software 1

Um NOKO auf den ersten Start vorzubereiten, muss der Arduino natürlich mit der Software versehen werden. Darüber hinaus benötigt NOKO einige Voreinstellungen, die im EEPROM des Nano gespeichert werden.

Für einen Prototyp müssen die Sketche angepasst werden, da voreingestellt alle Features aktiviert sind. Das ist auch sinnvoll, NOKO will ja schließlich vorab zeigen, was er alles kann. Die Anpassungen sind zudem sehr einfach.

##NOKO_EEPROM_Disk0.ino

Mit diesem Sketch werden die Grundeinstellungen in das EEPROM gebrannt. Des weiteren wird dieser Sketch auch verwendet, um Hörspieltitel und -Längen im AT24C32-EEPROM auf dem Board der Echtzeituhr zu speichern. Dieses Feature ist optional und wird zu einem späteren Zeitpunkt behandelt.

1. In der Arduino IDE den Sketch *NOKO_EEPROM_Disk0.ino* öffnen.
2. Die Zeile ``` #define def_stories 1 // Stories on SD card? ``` auskommentieren. Das geht, indem man ``` // ``` an den Anfang der Zeile setzt.
3. Ggf. die Zeitzone bei ``` #define zz 1          // Timezone 1 = MEZ ``` anpassen.
4. Persönliche Daten eintragen: 
```
// Personal informations
//                {"                    "}
const char name[]={"Nikolai Radke       "};

//                 {"                                        "}
const char email[]={"kontakt@            nikolairadke.de     "};

// Birthday: gt=day, gm=month
const byte gt=7; // Ich
const byte gm=12;
```
Leerzeichen und Zeilenumbrüche beachten, da das Display 4x20 Zeilen hat. 

Zum Schluss den Sketch auf den Arduino laden. Dabei beachten, dass unter *Board*, sofern Optiboot aufgespielt wurde, nicht mehr *Arduino NANO*, sondern *Arduino/Genuino UNO* eingestellt ist. Für Neulinge: Das geht unter ``` Sketch > Hochladen ```.  
  
Die Voreinstellungen werden nun in das EEPROM geschrieben. Neugierige können über den seriellen Monitor zusehen. Nach einigen Sekunden ist der Vorgang abgeschlossen.

##NOKO.ino

Nun wird der eigentliche Sketch fällig. Auch hier müssen einige kleine Anpassungen vorgenommen werden.

1. Den Sketch *NOKO.ino* öffnen.
2. Optionale Features deaktivieren. Das sind das Radio, das 24LC256-EEPROM und die Hörspiele. Dazu müssen diese drei Zeilen am Anfang des Sketches auskommentiert werden:
```
#define def_radio 1           // Using Radio?
#define def_external_eeprom 1 // Using external EEPROM?
#define def_stories 1         // Stories on SD card?
```  
Nun kann der Sketch auf den Arduino geladen und ein Prototyp gebaut werden. Wie das geht, wird im [nächsten Kapitel](Prototyp) beschrieben.

