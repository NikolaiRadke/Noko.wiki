#Bauanleitung Technik

WIRD GERADE ERSTELLT

##Teil 4.2: Datenleitungen  

Nun wird die eigentliche Kommunikation mit den Modulen hergestellt und die Geräte, bis auf den Verstärker, verknüpft.

![Layout unten](http://www.nikolairadke.de/NOKO/NOKO_layout_up_data_wiki3.png)  
[Vergrößern](https://github.com/NikolaiRadke/NOKO/blob/master/schematics/NOKO_layout_up_data.png)   

* **Arduino**  
**D12** wird mit der **Trigger-Leitung**, **D13** mit der **Echo-Leitung** verbunden. Diese sind für den Ultraschallsensor wichtig. **A4** geht an **SDA**, **A5** an **SCL**, somit ist der I2C-Bus angeschlossen. **A0** geht an die **A0-Leitung**, an diesem Port werden die Tasten ausgelesen.

* **MP3-Modul**  
**D2** wird über einen **1.0K-Widerstand** an **TX** angeschlossen. **D3** führt direkt über die Kupferbahn an **RX**. Dies ist die serielle Verbindung, über die das Modul vom Arduino seine Steuersignale erhält.