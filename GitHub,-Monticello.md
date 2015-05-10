Um das Projekt von Github in das Squeak Image zu bekommen sind folgende Schritte notwendig:

1. Zuerst muss das Repo Lokal gespeichert werden (Verzeichnis ist egal): 
  
  `git clone https://github.com/HPI-SWA-Teaching/SWT15-Project-11.git`
  
  (unter Windows z.B. mit Git Bash)

2. Danach muss der *Monticello Browser* im Image geöffnet werden und ein neues Package erstellt werden.

3. In diesem *+Repository* :arrow_right: *filetree://*

  Jetzt zu dem Verzeichnis, in das ihr geklont habt gehen und den packages Ordner auswählen, also:
  
  ???\SWT15-Project-11\packages\

4. Das Repo muss dann geöffnet werden und alle 3 Packages müssen geladen werden. Nun sollten diese im *System-Browser* und im *Monticello Browser* angezeigt werden.

5. Wenn ihr jetzt z.B. Code in dem ProjectXX-Core package ändert und commiten wollt:

  *Monticello Browser* :arrow_right: *ProjectXX-Core* auswählen :arrow_right: auf *Filetree-Repo* und *Save* klicken

6. Jetzt könnt ihr mit der Kommandozeile *git status*, *git add*, *git commit* und *git push* machen



