# Übersicht

Das Dokument erklärt alles bezüglich des Servers in der FH http://locator.in.htwg-konstanz.de

## Login
Eingeloggt wird über SSH (z.b. putty) mit unserem username und passwort

## Couchdb
 - Configuration Files liegen unter ```/etc/couchdb```
 - Log Files sind unter ```/var/log/couchdb```
 - Die Datenbank an sich liegt in ```/var/lib/couchdb/[DATENBANKNAME].couch```


### Configuration

**Server stop**: *"ps -U couchdb -o pid= | xargs kill -9"* -> because "sudo /etc/init.d/couchdb stop" stop doesn't work!

**Changes**: *"etc/couchdb/local.ini"* -> change **bind_address = 0.0.0.0** instead of 127.0.0.1

**Server start**: *"sudo /etc/init.d/couchdb start"*

### load input from other database in local db

```
 curl -H 'Content-Type: application/json' -X POST http://localhost:5984/_replicate -d ' {"source": "http://locator.in.htwg-konstanz.de:5984/app", "target": "http://localhost:5984/app", "create_target": true, "continuous": true} '
```

## Locator Applikation
Die Applikation liegt unter ```/home/locator/ark/```

Folgende Schritte sind notwendig um die Applikation laufen zu lassen:
 - ```cd /home/locator/ark/``` ins Verzeichnis wechseln
 - Die richtige node version auswählen mit dem Node Version Manager: ```nvm use iojs``` (Siehe https://github.com/creationix/nvm für mehr Informationen)
 - Neue Module hinzugekommen? => ```npm install```
 - Neue Version von ark auf git? => ```git pull origin master```
 - Die Applikation wird über **PM2** gesteuert. (https://github.com/Unitech/pm2) 
   - Beenden: ```pm2 kill```
   - Starten: ```pm2 start index.js -i 0 --name ark``` (startet die applikation unter dem namen ark mit maximalen kernen)

## Backup der Datenbank
Es wird immer um Eine Minute nach Mitternacht ein Backup der Datenbank gemacht. Dabei wird wie folgt gesichert:
 - Die Couchdb Datei wird kopiert und mit einem aktuellen Datum versehen abgespeichert. (Unter ```/home/couchBackUpFolder```
 - Die Datenbank *app* wird innerhalb von couchdb zu der Datenbank *backup* repliziert.
 - Alle Dateien die älter sind als 30 Tage werden gelöscht

Das Script liegt unter ```/home/couchdbUtility/``` und wird per cronjobs jede Nacht gestartet. Einzusehen mit ```crontabs -l```. Dabei wird der output in das folgendes logfile geschrieben ```/home/couchBackUpFolder/logfile```

## Restore Datenbank
Es gibt zwei Möglichkeiten die Datenbank aus einem Backup wiederherzustellen.

 1. Über die Grafische Oberfläche mittels des Replicators
 2. Kopieren der Backup Datei auf dem Server in den Couchdb Ordner