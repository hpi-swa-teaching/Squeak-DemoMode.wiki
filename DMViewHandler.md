## Übersicht ##

Diese Klasse Klasse ist für das Visualisieren der einzelnen Funktionen zuständig. Zurzeit vergrößert sie Schriftarten und den Mauszeiger.

## Funktionsweise ##

Beim initialisieren der Klasse wird ein Dictionary angelegt.

Die Methoden `saveFonts` & `loadFonts` speichern und laden die Schriftarten ins und aus dem Dictionary. Die Methode `refreshFontSettings` wird dazu benötigt alle neuen Einstellungen anzuwenden. Die Nachricht `setFonts: aScaleFactor` vergrößert die Schrift.

Die Methoden `scaleMouseFormXX` vergrößern eine interne Form des Mauszeigers. Bei senden der Nachricht `updateMouseToForm` wird diese auf den richtigen Curspr angewandt.
