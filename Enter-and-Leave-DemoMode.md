## Enter Demo Mode ##

Um in den *DemoMode* zu gelangen muss dieses *Script* ausgeführt werden:

`SwtProjectXXDemo uniqueInstance enterDemoMode`

Die Methode `uniqueInstance` gibt uns ein Objekt der Klasse *SwtProjectXXDemo*. Dabei ist ihr Verhalten das eine *Singleton*.

Nun sollte die Schrift in (fast) allen Fenstern größer sein.

## Leave Demo Mode ##

Um den DemoMode zu verlassen muss dieses *Script* ausgeführt werden:

`SwtProjectXXDemo uniqueInstance leaveDemoMode`

Nun sollte die Schrift in (fast) allen Fenstern wieder so aussehen wie vor beginnen des *DemoMode's*.

## Reset Singleton ##

`SwtProjectXXDemo close`

Dies kann notwendig sein wenn neue Methoden oder Klassen hinzugefügt werden die nur beim erstellen des *DemoMode's* initialisiert werden.
Dabei wird zuerst der *DemoMode* beendet und dann erst die Instanz beendet.

Möglicherweise nur zu Entwicklungszwecken nötig.
