# Mitmachen!

Zunächst möchte ich darauf hinweisen, dass jeder NOKO anders ist. Alle haben kleinere Macken und Unterschiede in der Handhabung. Bei dem einen funktionieren die Taster etwas träger, beim anderen stimmt die Entladeanzeige nicht - NOKO ist **Handarbeit** und zu komplex, um ihn industriell perfekt zu bauen. Das macht aber auch nichts, das hat DIY ja so an sich. Etwas Eigenkreativität bei der der Problemsuche ist also gefragt.  

### Wie kann ich mitmachen?
Ich freue mich über jede Art von Verbesserungsvorschlägen, zum Beispiel  
* **Bessere Programmierung**: Zeitumstellung, Stromsparmöglichkeiten, schnellere Codeausführung, Korrektur unsinniger Abschnitte, Tastenentprellung undundund. Aber bitte fair bleiben. Ich bin kein Profi.  
* **Hardwaredesign**: Bessere Module, Verstärkeroptimierungen, vereinfachte Bauabläufe, auch hier gibt es viel Raum für Verbesserungen.  
* **Fehlerkorrekturen**: Her damit!  
* **Neuentwürfe**: **GitHub** hat den entscheidenden Vorteil, ein Projekt **forken** zu können. Nur zu! NOKO ist Open Source.   

### Was benötigt wird
* **Neue Sprachsets**: Weiblich, auf Englisch, Französisch, Türkisch, Platt, Portugriechisch, Alkoholisch, was auch immer. Nur nicht zu obszön.  
* **Übersetzungen**: Das Wiki kann gerne in alle erdenklichen Sprachen übersetzt werden. Das Gleiche gilt für die Anleitung.  
* **Hilfsprogramme**: Die EEPROM-Programme sind noch suboptimal. Eine bessere Möglichkeit, die EEPROMs zu brennen, wäre fürchterlich praktisch.  
* **Eine Platine**: Eine Platine ist tatsächlich in Arbeit, die erste Version funktioniert bereits und wird optimiert. Bald ist sie für jedermann zu haben!  
  
### Ausblick  
Ich bin sehr gespannt auf die Reaktionen. Bisher erfreut sich der kleine Racker großer Beliebtheit bei Jung und Alt.  

Von meiner Seite aus wird gerade an einem Programm zum **Firmwareupdate** gearbeitet, damit auch völlig Fachfremde eine neue Software aufspielen können. Es soll ja nicht bei **Version 1.0** bleiben. Genau genommen gibt es das schon für Linux (und somit wohl auch Mac), das Tool für Windows hat aber noch keine schicke Benutzeroberfläche. Hat jemand Ideen? 

Der nächste NOKO soll einige Änderungen bekommen, die hier natürlich auch dokumentiert werden:
* Eine einzelne Platine, gedruckt - **Check**  
* Kein Regulator, alles läuft auf 5V - **Check**  
* Eine Alternative zum Hub - **Check**  
* Busy wird analog ausgelesen - **Check**  
* Mehr Sprachdateien - **Check**  
* Automatisches Stellen der Uhrzeit via RDS - Irgendwann... 
  
### NOKOs PCB

Am 22.01.2018 bekam ich 15 Platinen, die nun getestet werden. Wenn alles klappt, wie es sollte, dann kommt auch bald ein neues Wiki. Das alte bleibt natürlich weiterhin bestehen, wer sich lieber an ein Oldschool-NOKO wagen möchte.

So sieht die aktuelle Platine aus. Sie ist **8x10cm** groß und arbeitet komplett mit 5V (Vorder- und Rückseite):  
![NOKOs PCB](http://www.nikolairadke.de/NOKO/noko_pcb.png)  
  
### Der erste NOKO  

Im Laufe der Entwicklungsjahre hat sich viel getan:  
  
![Erster NOKO](http://www.nikolairadke.de/NOKO/Erster_NOKO.png) ![Letzter NOKO](http://www.nikolairadke.de/NOKO/Letzter_NOKO.png)
  
Links ist das Innenleben meines allerersten NOKOs. Er unterschied sich in etlichen Punkten zum rechten NOKO, aber auch das ist noch nicht die neuste Version:
  
* Nur ein Lautsprecher, Mono-Verstärker  
* Kein RDS-fähiges Radio (TEA5767)  
* Kein über USB beschreibbares MP3-Modul (WT5001), daher auch
* Kein USB-HUB    
* Kein zusätzliches EEPROM, also keine Schimpfwörter, Sprüche und Zitate  
* Kein AUX  
* Keine gedruckte Schaltung  
  
Aber dennoch war er ein tolles und witziges Kerlchen, bis er nach einem Hardwaredefekt recycled wurde.
   
### ...und zum Schluss
...geht es hier zum [Feedback](Feedback) - Dinge die anderen Bastlern aufgefallen sind.  
...und hier zu den [Danksagungen](Danke). 