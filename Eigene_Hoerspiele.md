# Eigene Hörspiele

NOKO unterstützt bis zu **95** Hörspiele. Zu mehr reicht der Speicher für die Darstellung von Autoren- und Titeltexten nicht aus. Natürlich können noch weitere als eigene MP3s aufgespielt werden, dann jedoch fehlt die schöne Beschriftung.  

**Hinweis**  
Das MP3-Modul arbeitet nicht wirklich mit Verzeichnissen, sondern nur mit der Kopierreihenfolge. Wenn ein Hörspiel auf das Modul kopiert wurde, nachdem sich bereits eigene MP3s darauf befinden, wird anstatt des Hörspiels das erste MP3 abgespielt. Die eigenen MP3s müssen also leider gelöscht werden.  

## Höspieltitel und Autor  
Die Titel und der Autorenname der Hörspiele werden beu der Auswahl in NOKOs Display angezeigt und müssen daher vorher im EEPROM der Echtzeituhr abgelegt werden. Wie das funktioniert, wird im Verzeichnis [NOKOs Software 2](Software2) beschrieben. Wie die dazu notwendige Datei *Disco0* für die erlesene eigene Auswahl angepasst wird, soll nun hier beschrieben werden.
  
Für die Hörspieltitel und die Autorennamen sind jeweils **20 Bytes**, also 20 Zeichen vorgesehen. Nicht genutzte Zeichen müssen mit Leerzeichen aufgeüllt werden. Dazu muss die Datei *Disc0* mit einem Texteditor bearbeitet werden, um hintereinander weg die einzelnen Hörspiele zu schreiben also Titel, Autor, Titel, Autor usw.  
  
Leider unterstützt das Display nur eingeschränkt **Umlaute**. Daher ist es notwendig, auf einige zu verzichten und darstellbare zu kodieren:

|Umlaut   |Zeichen  |
|--------|--------|
| Ä | Nicht darstellbar |
| ä | # |
| Ö | Nicht darstellbar |
| ö | $ |
| Ü | Nicht darstellbar |
| ü | % |
| ß | * |
 
Aus *mäßig** wird demnach *m#*ig**. Folglich können diese Ersatzzeichen auch nicht im Titel verwendet werden.


