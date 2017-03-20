# Bauanleitung Technik

## Teil 3: Kabel

NOKO wird seine Ladespannung über **USB** beziehen. Ebenso werden die zugehörigen Datenleitungen verwendet, um auf den Arduino und das MP3-Modul über den HUB zugreifen zu können. Des weiteren wird die Verbindung der **oberen** mit der **unteren** Platine über den 16-poligen Wannenstecker **S1** hergestellt. Auch das **Poti** soll im unteren Gehäuseteil liegen. Das wiederum wird über dem 10-poligen Wannenstecker **S2** mit der Hauptplatine verbunden.

Das hat den Vorteil, dass die untere Platine jederzeit entnommen werden kann, indem nur die beiden Flachbandkabel gezogen werden müssen.  

Das Kabel ist eine entsetzliche Flickschusterei, aber es lohnt sich doch sehr, da es die Arbeit letztlich erheblich vereinfacht.  

![Verbindungskabel mit S2](http://www.nikolairadke.de/NOKO/kabel1.png)  

### AUX

Der **AUX**-Anschluss ist eigentlich ein separates Kabel, dass mechanisch mit der USB-Buchse verbunden wird. Dazu kann eines der Schraublöcher in der Portverkleidung aufgebohrt werden. Ein wenig Gaffa und Kabelbinder tun es aber auch. Natürlich muss noch ein passendes Loch in die obere Gehäuseschale gebohrt oder mit dem Lötkolben geschmolzen werden. Zur **Zugentlastung** bieten sich wieder Kabelbinder an.  

Beide Buchsen sollten möglichst nah am Gehäuse liegen, damit NOKO keine hässliche Beule bekommt.  

### USB, S2 und Poti

Der **USB-Anschluss** liegt natürlich auch außerhalb und kann durch dasselbe Loch des AUX-Kabels hinausgeführt werden. Das Kabel wird zusätzlich mit einer **Kabelschelle** und einer **M3-Schraube** samt Mutter am Gehäuse gesichert.

Das **USB-Kabel** wird aufgetrennt und mit den Enden das **Flachbandkabels** gemäß des folgenden Diagrammes verbunden. Die Verbindungen werden zur Sicherheit in einer **Schleife** gemacht und verschrumpft, siehe oberes Foto.  

![Stecker S2](http://www.nikolairadke.de/NOKO/NOKO_layout_s2_wiki.png)  
[Vergrößern](https://github.com/NikolaiRadke/NOKO/blob/master/schematics/NOKO_layout_s2.png)  

Gleiches gilt für das **Poti**, das ebenfalls an das Flachbandkabel angelötet wird. Hierzu müssen allerdings noch **Bauteile** angebracht werden, um die Lautstärke besser regulieren zu können. Bei diesem NOKO wurden sie gemäß [Schaltplan Verstärker](https://github.com/NikolaiRadke/NOKO/tree/master/schematics/NOKO_Amp.png) direkt am Poti angelötet: 
* **10k-Widerstand**  
* **110k-Widersand** - 10k+100k in Reihe, dienen der Einstellung der Maximallautstärke.
* **1μ Elko** - um ein Knacken beim Einschalten des Verstärkers über das MOSFET zu verhindern.

![Poti und S2](http://www.nikolairadke.de/NOKO/kabel2.png)  

So soll es dann aussehen. Auch hier beim Verbinden die **Schleife** nicht vergessen. Das andere Ende des Flachbandkabels wird noch mit dem **10-poligen Stecker** (ohne Zugentlastung, die nimmt zu viel Platz weg!) versehen.

Für das **Poti** kann schon ein entsprechendes Loch in der Unterseite vorbereitet werden. Allerdings sollte es erst **ganz zum Schluss** eingebaut werden, da es schrecklich im Weg ist.  

### Und weiter

**Durchmessen nicht vergessen!**   
Nun ist es Zeit für NOKOs Hauptplatine im [Teil 4: Hauptplatine](4_Hauptplatine).



