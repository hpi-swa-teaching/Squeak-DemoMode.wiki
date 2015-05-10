## Übersicht ##

Die Hauptklasse des DemoMode's mit dem Verhalten einer Singleton. Die Instanz ist per `SwtProjectXXDemo uniqueInstance` zu erhalten.

Hier ist es möglich den DemoMode [[zu starten, zu beenden und ihn zu resetten | Enter and Leave DemoMode]].

## Funktionsweise ##

Die Nachricht `enterDemoMode` startet den DemoMode falls er noch nicht gestartet wurde. Dabei wird mittels dem [[FontDictionary]] gespeichert welche Schriften zurzeit genutzt werden und `restoreDisplay` wird aufgerufen.

Die Nachricht `leaveDemoMode` beendet den DemoMode falls er gerade läuft. Dabei werden mittels des [[FontDictionary's | FontDictionary]] die alten Schriftarten wieder geladen und die Nachricht `restoreDisplay` wird gesendet.

Die Nachricht `restoreDisplay` updatet alle Fenster mit neuen Einstellungen.