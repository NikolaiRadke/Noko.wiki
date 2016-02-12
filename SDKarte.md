# Wie kommen die Dateien auf die Karte?
Die SD-Karte muss zunächst **FAT**-formatiert sein. Das sind Karten in der Regel bereits ab Kauf. Die Karte kann dann mithilfe eines handelsüblichen Kartenlesegerätes im 1-2€-Preissegment beschrieben werden.

Auf der Karte müssen nun zwei Verzeichnisse eingerichtet werden: **001** und **mp3**. Im Verzeichnis 001 werden alle Dateien liegen, die NOKO benötigt und in mp3 die eigenen Dateien.

###001
Hier muss zunächst das Sprachset mit den Dateien 001.mp3 bis 111.mp3 hinein kopiert werden, die sich im [Verzeichnis mp3](https://github.com/NikolaiRadke/NOKO/tree/master/mp3) befinden.

Wichtig ist dabei, die **Reihenfolge** einzuhalten. 021.mp3 muss auch tatsächlich als 21. Datei auf die Karte kopiert werden. Das klappt unter **Linux** problemlos. **Windows** hat jedoch ganz eigene Vorstellungen einer Reihenfolge. In diesem Fall müssen die Dateien einzeln in das Verzeichnis kopiert werden - zumiindest wenn man wissen will, wie sich der arme Sysiphos gefühlt haben muss. Alternativ empfehle ich die Freeware **CopyTool**, die das automatisch erledigt. Das Programm kann z.B. auf [heise.de](http://www.heise.de/download/copytool-1195171.html) heruntergeladen werden.
