### Was ist das und warum ist das nützlich? ###
Der Test Auto Runner führt nach jeder neuen Codeänderung (in spezifizierten Packages) seine Tests durch und benachrichtigt (visuell oder per Ton) ob die Tests erfolgreich waren oder fehlschlugen. Dabei gibt es nur eine Benachrichtigung wenn sich der Status der Testergebnisse ändert.
 --> Bleibt ein Testergebnis positiv so gibt es keine erneute Benachrichtigung

### Wo finde ich den Test Auto Runner? ###
Der Test Runner befindet sich im Squeak Image unter Apps (in der Dockingbar), Test Auto Runner

### Wie sorge ich dafür das der Test Auto Runner mein Projekt testet? ###
Wurde der Test Runner einmal gestartet, so öffnet sich ein Fenster mit zwei Listen:
* In der linken Spalte werden alle Packages ausgewählt bei deren Änderung der TestRunner ausgeführt werden soll
* In der rechten Spalte werden alle Packages ausgewählt in denen sich die auszuführenden Tests befindne
* Ein Klick auf Add öffnet nun die GUI des Test Auto Runners

Der Test Runner kann nun manuell über das "Refresh-Symbol" testen. Sollte in den ausgewählten Packages nun eine Änderung gespeichert werden, so testet er automatisch neu.

### Wie verbinde ich den Test Auto Runner mit Travic-Ci? ###
 --- TODO ---