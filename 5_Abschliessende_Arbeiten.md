# Bauanleitung Technik

## Teil 5: Abschließende Arbeiten  

Noko ist fast fertig, mit den beiden Platinen und deren Verbindungen ist die Hauptarbeit erledigt. Bravo!

### USB-Verbindung

Damit die Kommunikation mit dem hauseigenen **PC/Mac/Wasauchimmer** zum Arduino und zum MP3-Player funktioniert, müssen noch die USB-Anschlüsse der beiden Module mit dem **USB-Hub**, wie im [Schaltplan](https://github.com/NikolaiRadke/Noko/blob/master/schematics/Noko_USB.png) beschrieben, verbunden werden. 

![Winkelstecker](http://www.nikolairadke.de/NOKO/usb_winkelstecker.png)  

Die beiden USB-Kabel mit dem **Winkelstecker** werden zunächst vom großen USB-A Port getrennt und anschließend auf eine gute Länge gekürzt. Gleiches geschieht mit den drei **Ausgängen des Hubs**. Anschließend werden jeweils die **grünen** und **weißen** Kabel verlötet und veschrumpft. Blau und rot werden nicht benötigt. Nun werden noch die beiden Stecker in die Module gesteckt.  

### Akku

Bevor die Hauptplatine im Gehäuse verschraubt wird, muss zuvor der **Akku** auf ihrer Rückseite befestigt werden. Das geht z.B. mit **klebenden Klettstreifen**. Alternativ kann auch **Montageband** verwendet werden. Dazu sollte aber Noko zuvor wirklich auf Herz und Nieren geprüft werden, das Zeug klebt teuflisch!  

### Hauptplatine

Die Hauptplatine wird auf die Muttern der **M3-Schrauben** im unteren Gehäuseteil gelegt und mit jeweils einer weiteren Mutter **handfest** verschraubt. Beide **Flachbandkabel** können nun noch auf eine angenehme Länge gekürzt werden, es wird bestimmt arg voll im Gehäuse. Dabei werden jedoch die Stecker unbrauchbar. Aus diesem Grund stehen ein 10-poliger und ein 16-poliger Stecker mehr als auf der Einkaufsliste. Kabel **S1** sollte zudem vorgefaltet werden. Das geht am Besten, indem es mit einem Fön erwärmt wird.  

### Gehäuse

Jetzt sollte auch das **Poti** verschraubt werden, das von nun an immer im Weg sein wird. Den Regler also ruhig etwas kürzen. Um Ordnung in die vielen Kabelverbindungen zu bekommen, sollten einige mit **Kabelbindern** versehen werden, die zudem als Zugentlastung dienen und Noko erschütterungsfester machen. Jetzt ist das Innenleben des Gehäuses fertig und kann, sofern Kabel nicht anders und womöglich (deutlich) effizienter verlegt worden sind, so aussehen:

![Stecker S2](http://www.nikolairadke.de/NOKO/innenleben_aufgeklappt.png)  
[Vergrößern](https://github.com/NikolaiRadke/Noko/blob/master/schematics/Noko_inside.png)  

Wem das Flachbandkabel merkwürdig verdreht erscheint, kann gerne die Ausrichtung der Nasen anpassen. Bei mir war es dazu schon zu spät...  

Zu guter Letzt können noch offene Stellen mit etwas **Silikon** abgedichtet werden. Nun kann das Gehäuse geschlossen werden. Vielleicht müssen noch Kondensatoren umgebogen oder Kabel hin- und hergeschoben werden. Hierbei ist leider auch etwas Mut gefragt...

### Und weiter
Gratulation! Noko ist soweit fertig und sollte nun einige Zeit, evtl. Tage, umfangreich getestet werden. Aber ist er wirklich fertig? Nein. Noko wäre nicht Noko ohne ein **monströses Kostüm!**  

Wird Noko als lauf- bzw. lebensfähig befunden, kann nun seine Hülle angefertigt werden. Damit geht es hier weiter mit der [Bauanleitung Monster](Noko_Huelle).
