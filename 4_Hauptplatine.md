#Bauanleitung Technik

WIRD GERADE ERSTELLT

##Teil 4: Hauptplatine  

Auf dieser Platine ist das Herzstück NOKOs, der **Arduino Nano**, untergebracht. 

Hier liegt auch die Stromversorgung mit dem **Step-up-Modul** und dem **Lademodul**, von dem auch die **Batterie** abgeht. Mit dieser 6,5V-Spannung wird der **Verstärker**, der direkt mit seinen Komponenten auf die Platine gelötet wird, versorgt. Die anderen Module beziehen ihre 5V durch den **Regulator**. 

Zum Schalten des Verstärkers dient das **MOSFET**, zum Schalten des **AUX** das **Relais**. Als weitere Klangquellen dienen das **Radio** und das **MP3-Modul** samt SD-Karte, dazu noch eine Signalleitung vom Arduino für einfache Pieptöne.  

Zur Kommunikation dient der **USB-Hub**, um neue Software auf den Arduino zu flashen oder neue Lieder und Geschichten auf das MP3-Modul zu laden.  

Zur Verbindung mit dem USB-Port, Poti und der oberen Platine dienen die Wannensteckerbuchsen **S1** und **S2**.  

Des weiteren sind einige **Siebkondensatoren** auf der Hauptplatine untergebracht, um für störungsfreien Klang zu sorgen.  

Fertig gelötet und verdrahtet sollte die Platine ungefähr so aussehen:  
![NOKO Hauptplatine](http://www.nikolairadke.de/NOKO/untere_platine.png)  

###Vorbereitung  

![Layout unten](http://www.nikolairadke.de/NOKO/NOKO_layout_down_wiki.png)  
[Vergrößern](https://github.com/NikolaiRadke/NOKO/blob/master/schematics/NOKO_layout_down.png)   
![Layout oben](http://www.nikolairadke.de/NOKO/NOKO_layout_up_wiki.png)  
[Vergrößern](https://github.com/NikolaiRadke/NOKO/blob/master/schematics/NOKO_layout_up.png)   


