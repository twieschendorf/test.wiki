## Bug 4:

### Autor des Quellcodes
Lars Müller
### Bug-Report durchgeführt von: 
Tristan Wieschendorf
### Beschreibung des Fehlers
Programm läuft in eine Endlosschleife, bei Falscher Passworteingabe. 
### wie ist der Fehler zu Reproduzieren
* **Revision** 3a47e42e7d2372ebff9fdae53cbec3e7636e18f1
* **Ausführung** main.cpp - Da keine Maximallänge für das Passwort vorgegeben ist führt ein zu langes Passwort zu einer Endlosschleife. Ursache hierfür ist der Datentyp des Passworts. Die Passwörter sind als "shortInt" hinterlegt. Überschreitet man bei der Eingabe den Wertebereich, fällt das Programm in eine Endlosschleife.  Bsp.: Passwort ist 1234. Bei Eingabe von 12345 fällt das Programm in die Endlosschleife. 
### Behebung des Fehlers
Abfrage der Passwortlänge durch eine If-Schleife und Angabe der Zeichenlänge bei der Passworteingabe.  
### Status
Behoben
Der Bug wurde durch Begrenzung der maximalen Zeichenlänge des Passwortes behoben. Dadurch wird der Wertebereich nicht mehr überschritten.  
___

## Bug 9:

### Autor des Quellcodes
Hannes Robben
### Bug-Report durchgeführt von: 
Tristan Wieschendorf
### Beschreibung des Fehlers
Durch Schließen des Login-Fensters per Tastendruck auf den Schließenbutton des QDialogs kann die Passworteingabe umgangen und das Programm normal ausgeführt werden. 
* **Revision** 2308e74b627f56ded3575199b26f1a9b5a6ae079
* **Ausführung** Nach dem Programmstart öffnet sich das Login-Fenster und wartet auf die Eingabe eines Passwortes. Bei richtiger Eingabe starte das Programm, bei falscher Eingabe wird ein neues Passwort angefordert. Schließt man hingegen das Fenster mit der Passworteingabe, gelangt man auch in das Programm, ohne das Passwort zu kennen. 
### wie ist der Fehler zu Reproduzieren
siehe Ausführung.
### Behebung des Fehlers
Möglichkeit 1: Sperren des close(); Befehls des QDialogs über den Schließenknopf. 
Möglichkeit 2: Das schließen des Login-Fensters erzwingt gleichzeitig ein Schließen des Hauptprogramms.   
### Status
Ausstehend (Zeitbedingt)