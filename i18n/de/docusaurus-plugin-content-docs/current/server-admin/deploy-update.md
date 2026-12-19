---
sidebar_position: 2
---
# Aktualisierung
Wie man ein Update einer bestehenden ERDDAP™ auf Ihrem Server

## Änderungen{#changes} 
1. Führen Sie die aufgeführten Änderungen durch [Änderungen](/changes) im Abschnitt "Dinge" ERDDAP™ Administratoren müssen wissen und tun für alle ERDDAP™ Versionen seit der Version, die Sie verwendet haben.
     
##  Java  {#java} 
2. Wenn Sie ein Upgrade von ERDDAP™ Version 2.18 oder darunter, müssen Sie zu Java 25 (oder neuer) und die damit verbundene Tomcat 10. Siehe die Regular ERDDAP™ Einbauanweisungen für [ Java ](/docs/server-admin/deploy-install#java) und [Tomcat](/docs/server-admin/deploy-install#tomcat) Sie müssen auch Ihre _tomcat_/content/erddap Verzeichnis Ihrer alten Tomcat-Installation zu Ihrer neuen Tomcat-Installation.

## Download{#download} 
3. Download [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)   in `Tomcat/Webapps` .
     (Version 2.31.5, 720,290,032 Bytes, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4 vom 2026-12-18) 
     
## Nachrichten.xml{#messagesxml} 
4. 
    * Allgemein: Wenn Sie ein Upgrade von ERDDAP™ Version 1.46 (oder höher) und Sie verwenden nur die Standardnachrichten, die neue Standardnachrichten.xml wird automatisch installiert (unter den .class Dateien via erddap.war) .
         
    * Selten: Wenn Sie ein Upgrade von ERDDAP™ Version 1.44 (oder darunter) ,
Sie MÜSSEN die alte messages.xml-Datei löschen:
         _tomcat_/content/erddap /messages.xml.
Der neue Standard messages.xml wird automatisch installiert (unter den .class Dateien via erddap.war) .
         
    * Selten: Wenn Sie immer Änderungen an der Standarddatei messages.xml vornehmen (vor Ort) ,
Sie müssen diese Änderungen an der neuen messages.xml-Datei vornehmen (was
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml nach erddap.war wird von Tomcat dekomprimiert.
         
    * Selten: Wenn Sie eine benutzerdefinierte messages.xml-Datei in _tomcat_/content/erddap /,
Sie müssen herausfinden, (via diff) welche Änderungen an den Standardnachrichten.xml vorgenommen wurden (die sich im neuen erddap.war als
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml) und ändern Sie Ihre benutzerdefinierte messages.xml-Datei entsprechend.
         
## Installieren{#install} 
5. Installieren Sie das neue ERDDAP™ in Tomcat:
Verwenden Sie keinen Tomcat Manager. Früher oder später wird es PermGen-Gedächtnisprobleme geben. Es ist besser, Tomcat tatsächlich herunterzufahren und zu starten.
\\* Ersetzen Sie Verweise auf  tomcat  unten mit dem aktuellen Tomcat-Verzeichnis auf Ihrem Computer.
     
### Linux und Macs{#linux-and-macs} 
1. Herunterfahren Tomcat: Von einer Befehlszeile verwenden:  tomcat /bin/shutdown.sh
Verwenden Sie ps -ef | grep tomcat, um zu sehen, ob / wann der Prozess gestoppt wurde. (Es kann ein oder zwei Minuten dauern.) 
2. Entfernen Sie die dekomprimierte ERDDAP™ Installation: In  tomcat /webapps, Verwendung
rm -rf erddap
3. Löschen Sie die alte Datei erddap.war: Verwenden Sie in  tomcat /webapps rm erddap.war
4. Kopieren Sie die neue Datei erddap.war aus dem temporären Verzeichnis in  tomcat /webapps
5. Neustart Tomcat und ERDDAP : verwenden  tomcat /bin/startup.sh
6. Ansicht ERDDAP™ in Ihrem Browser, um zu überprüfen, ob der Neustart erfolgreich war.
     (Oft müssen Sie es ein paar Mal versuchen und eine Minute warten, bevor Sie sehen ERDDAP™ .)   
             
### Windows{#windows} 
1. Herunterfahren Tomcat: Von einer Befehlszeile verwenden:  tomcat \\bin\\ shutdown.bat 
2. Entfernen Sie die dekomprimierte ERDDAP™ Installation: In  tomcat /webapps, Verwendung
del /S/Q erddap
3. Löschen Sie die alte Datei erddap.war: Verwenden Sie in  tomcat \\webapps del erddap.war
4. Kopieren Sie die neue Datei erddap.war aus dem temporären Verzeichnis in  tomcat \\webapps
5. Neustart Tomcat und ERDDAP : verwenden  tomcat \bin\\startup.bat
6. Ansicht ERDDAP™ in Ihrem Browser, um zu überprüfen, ob der Neustart erfolgreich war.
     (Oft müssen Sie es ein paar Mal versuchen und eine Minute warten, bevor Sie sehen ERDDAP™ .) 

Aktualisierung von Problemen ERDDAP Sehen Sie unsere [Abschnitt über zusätzliche Unterstützung](/docs/intro#support) .
