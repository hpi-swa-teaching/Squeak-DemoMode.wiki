## Übersicht ##

Die Hauptklasse des DemoMode's mit dem Verhalten einer Singleton. Die Instanz ist per `DemoMode uniqueInstance` zu erhalten.

Hier ist es möglich den DemoMode [[zu starten, zu beenden und ihn zu resetten | Enter and Leave DemoMode]].

## Funktionsweise ##

Die Nachricht `enterDemoMode` startet den DemoMode falls er noch nicht gestartet wurde. Dabei werden der [[DMInputHandler]] und der [[DMViewHandler]] aktiv. Nun ist die Schrift größer und der Input wird getrackt.

Die Nachricht `leaveDemoMode` beendet den DemoMode falls er gerade läuft. Dabei werden mittels des [[DMInputHandlers's | DMInputHandler]] die alten Schriftarten wieder geladen und der DMViewHandler wird geschlossen.

Die Nachricht `updateGuis` updatet alle offenen `DMGui` Morphs.