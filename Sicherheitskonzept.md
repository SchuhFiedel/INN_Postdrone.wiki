# INN – Postdrohne
# Das Sicherheitskonzept

Unser Sicherheitskonzept ist in mehrere Abschnitte unterteilt, wobei ihnen eine absteigende Wichtigkeit zu geordnet wird. Unsere Implemtierung muss einen sicheren Flug gewährleisten, soll aber in erster Linie keinen Schaden an Menschen oder Eigentum anderer Personen verursachen.

## Kein Schaden an Menschen und Gegenständen
Damit unsere Drohne keinen Schaden an Menschen anrichtet, sollte sie in erster Linie ein einer ausreichenden Höhe fliegen. 
Hier ist zu erwähnen, dass der Drohne ein Bereich angegeben werden sollte. 50 Meter Höhe ist beispielsweise die gewünschte Flughöhe, an dieser sollte sich die Drohne auch orientieren. Das Notfallprogramm wird allerdings erst eingeleitet, wenn die Drohne unter 30 Meter sinkt oder über 70 Meter. 
Dies könnte ungewollt gegeben sein, im Falle eines Fehlers der Sensoren oder bei einem Absturz.
Oder gewollt, wenn sie startet und landet.

### Nicht in ausreichender Höhe (gewollt):
Beim Starten und Landen befindet sich die Drohne nicht in der erwünschten Flughöhe. Daher muss geprüft werden, ob der Start- bzw. Landevorgang durchgeführt werden kann. 
-       Die Wetterbedingungen müssen von dem Team geprüft werden.
        Sind die Windgeschwindigkeiten zu hoch, darf die Drohne zum Beispiel nicht gestartet werden.
-       Ob sich Hindernisse in der Flugbahn befinden, sollte die Drohne selbst prüfen. 
        Es ist wichtig den Bereich unter der Drohne zu prüfen, beim Landevorgang. Ebenso sollte der Bereich über der Drohne beim Startvorgang geprüft 
        werden (entweder vom Team oder von der Drohne)

### Nicht in ausreichender Flughöhe (ungewollt):
Sollte ein Fehler auftreten und die Drohne gerät unter den Schwellwert für die gewünschte Flughöhe, müssen Maßnahmen getroffen werden. Offensichtlich ist hier bereits ein Fehler aufgetreten, da es der Drohne nicht möglich war, den Toleranzbereich für die Flughöhe einzuhalten. 
-	Nun muss ein umfassender Systemcheck ausgeführt werden (wenn nicht im laufenden Betrieb implementiert)
        Ist möglicherweise ein Motor ausgefallen?
-	Auf ein anderes Objekterkennungsprogramm wechseln
        Sind Menschen oder Autos in der Flugbahn?
-	Sofortige Landung an einer sicheren Stelle
-	Notsignal absetzen (vielleicht mit einem kleinen extra Akku) und GPS-Verbindung aufrecht halten
-	Drohne zu einem „Safe-Start“ vorbereiten (falls sie zum Beispiel auf einem Dach landet)


### WORST CASE:
Absturz der Drohne
-	Eventuell wirklich ein kleiner Fallschirm, um den Fall zu bremsen
-	Rotoren ausschalten, um niemanden zu verletzen 
-	Eventuell eine Polsterung der scharfen Kanten

### Während des gewöhnlichen Fluges
Die Drohne muss trotzdem in regelmäßigen Abständen die Umgebung prüfen.
Sie sollte in kurzen Abständen die Höhe prüfen. 
Sie sollte den Akkustand prüfen können.
Sie sollte die Flugrichtung und den aktuellen Standort prüfen.
Vielleicht auch die verbleibende Flugdauer im Auge behalten. 

### Sonstige Anwendungen
-	Manuelle Fern-System-Diagnose durchführen
-	Live Standort überwachen
-	Remote Fernzugriff für erneuten Start
-	Fehlerlog
