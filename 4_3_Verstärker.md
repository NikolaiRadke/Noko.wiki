#Bauanleitung Technik

WIRD GERADE ERSTELLT

##Teil 4.3: Verstärker  

Etwas Aufwändiger wird der Verstärker, da es für NOKO ja keine geeignete Modul-Lösung auf dem Markt gibt - oder mit Blick in eine schöne Zukunft: gab. Zum Glück kommt der TDA7053a mit nur wenig Komponenten aus. Ein Blick auf die [Schaltung](https://github.com/NikolaiRadke/NOKO/blob/master/schematics/NOKO_Amp.png) zeigt, dass der Verstärker über das **MOSFET** ein- und ausgeschaltet wird, um Strom zu sparen.  

Das weiteren liegen seine **Eingänge** hinter dem **Relais**. Dieses schaltet 2x2 Kanäle:  
* **Links MP3, Radio, Piepton**  
* **Rechts MP3, Radio**  
und  
* **Links AUX**  
* **Rechts AUX**  

So kann NOKO gleichzeitig Radio spielen und sich über unsachgemäße Bedienung seiner Nase beschweren und Alarmtöne ausgeben. AUX hingegen bleibt separat, da soll er mal brav seine Klappe halten.  

Die Kanäle der Module werden vor dem Relais summiert und mit **1µ Siebkondensatoren** (bzw. **0,1µ und R2,7k** für den Piepton) versehen, bevor sie hinter den Relaisausgängen über weitere **0,47µ Kondensatoren** in den Verstärkereingang gehen. Die **Ausgänge** des Verstärkers werden dann über **Stecker S1** nach oben zu den **Lautsprechern** geführt. Die **Lautstärkeregelung** erfolgt über das **Poti**. Die **Zuleitungen** von MP3, Radio und AUX erfolgt über **abgeschirmte Leitungen**.

Zunächst müssen die passiven Elemente auf die Platine gelötet werden:
* **6** 1µ Elko  
* **2** 0,47µ Kondensatoren
* **1** 0,1µ Kondensator
* **1** 2,7k Widerstand  

Die Elkos werden aufgrund fehlender geeigneter Symbole (und fauler Ausreden) als blaue Ovale auf der Grafik unten dargestellt.

![Layout unten](http://www.nikolairadke.de/NOKO/NOKO_layout_up_amp_wiki8.png)  
[Vergrößern](https://github.com/NikolaiRadke/NOKO/blob/master/schematics/NOKO_layout_up_amp.png)   

Nun werden die nicht-abgeschirmten Zuleitungen verlegt. 

* **Arduino** 
**D6** liegt am **Gate** des **MOSFET**, um die Stromzufuhr mit 6,5V zum Verstärker zu schalten, wobei LOW=EIN und HIGH=AUS bedeuten. **D7** schaltet das Relais. **D11** liefert die Pieptöne.  

* **Stecker S2**  
Eine Leitung nach S2, die über eine weitere Leitung in den Verstärker führt, regelt die Lautstärke über das Poti.  

* **Stecker S1**  
Hier werden die Ausgänge **L+, L-, R+ und R-** über S1 nach oben zu den Lautsprechern geführt.  
