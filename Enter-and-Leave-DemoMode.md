## Vorgehen per GUI ##

Um die GUI zu starten muss das *Script*

`DMGui new`

ausgeführt werden. Dort befinden sich Buttons zu Starten und Verlassen des DemoMode's.

## Workspace: Enter Demo Mode ##

Um in den *DemoMode* zu gelangen muss dieses *Script* ausgeführt werden:

`DemoMode uniqueInstance enterDemoMode`

Die Methode `uniqueInstance` gibt uns ein Objekt der Klasse *DemoMode*. Dabei ist ihr Verhalten das einer *Singleton*.

Nun sollte die Schrift in (fast) allen Fenstern größer sein.

## Workspace: Leave Demo Mode ##

Um den DemoMode zu verlassen muss dieses *Script* ausgeführt werden:

`DemoMode uniqueInstance leaveDemoMode`

Nun sollte die Schrift in (fast) allen Fenstern wieder so aussehen wie vor beginnen des *DemoMode's*.

## Workspace: Reset Singleton ##

`DemoMode close`

Dies kann notwendig sein wenn neue Methoden oder Klassen hinzugefügt werden die nur beim erstellen des *DemoMode's* initialisiert werden.
Dabei wird zuerst der *DemoMode* beendet und dann erst die Instanz beendet.

Möglicherweise nur zu Entwicklungszwecken nötig.
