# Übersicht

Das Dokument erklärt alles bezüglich des Servers in der FH http://locator.in.htwg-konstanz.de

## Login
Eingeloggt wird über SSH (z.b. putty) mit unserem username und passwort

## Couchdb
 - Configuration Files liegen unter ```/etc/couchdb```
 - Log Files sind unter ```/var/log/couchdb```
 - Die Datenbank an sich liegt in ```/var/lib/couchdb/[DATENBANKNAME].couch```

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