## Übersicht ##

Diese Klasse speichert vor starten des DemoMode's alle Schriftarten und speichert diese.
Bei Verlassen des DemoMode's lädt diese wieder alle Schriften um den Vorherigen Zustand wiederherzustellen.

## Funktionsweise ##

Beim initialisieren der Klasse wird ein Dictionary angelegt.

Die Methoden `saveFonts` & `loadFonts` speichern und laden die Schriftarten ins und aus dem Dictionary. Die Methode `refreshFontSettings` wird dazu benötigt alle neuen Einstellungen anzuwenden.