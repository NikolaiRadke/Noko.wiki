#NOKOs Software 1

Um NOKO auf den ersten Start vorzubereiten, muss der Arduino natürlich mit der Software versehen werden. Darüber hinaus benötigt NOKO einige Voreinstellungen, die im EEPROM des Nano gespeichert werden.

Für einen Prototyp müssen die Sketche angepasst werden, da voreingestellt alle Features aktiviert sind. Das ist auch sinnvoll, NOKO will ja schließlich vorab zeigen, was er alles kann. Die Anpassungen sind zudem sehr einfach.

##NOKO_EEPROM_Disk0.ino

Mit diesem Sketch werden die Grundeinstellungen in das EEPROM gebrannt. Des weiteren wird dieser Sketch auch verwendet, um Hörspieltitel und -Längen im AT24C32-EEPROM auf dem Board der Echtzeituhr zu speichern. Dieses Feature ist optional und wird zu einem späteren Zeitpunkt behandelt.

1. In der Arduino IDE den Sketch *NOKO_EEPROM_Disk0.ino" öffnen.
2. Die Zeile ``` #define def_stories 1 // Stories on SD card? ``` auskommentieren. Das geht, indem man ``` // ``` an den Anfang der Zeile setzt.
3. Ggf. die Zeitzone bei ``` #define zz 1          // Timezone 1 = MEZ ``` anpassen.
4. Persönliche Daten eintragen:
```
// Personal informations
//                {"                    "}
const char name[]={"Nikolai Radke       "};

//                 {"                                        "}
const char email[]={"kontakt@            nikolairadke.de     "};

// Birthday
const byte gt=7; // Ich
const byte gm=12;
```
