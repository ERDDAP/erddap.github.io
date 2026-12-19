---
sidebar_position: 1
---

# Installieren
Wie man das erste Setup von ERDDAP™ auf Ihrem Server

 ERDDAP™ kann auf jedem Server laufen, der unterstützt Java und Tomcat (und andere Anwendungsserver wie Jetty, aber wir unterstützen sie nicht) .
 ERDDAP™ wurde unter Linux getestet (Auch bei Amazons AWS) Mac und Windows Computer.

*  **Docker** - Wir bieten [ ERDDAP™ in einem Docker Container](https://hub.docker.com/r/erddap/erddap) 
und IOOS bietet jetzt eine [Quick Start Guide für ERDDAP™ In einem Docker Container](https://ioos.github.io/erddap-gold-standard/index.html) .
Es ist der Standard ERDDAP™ Installation in einem Docker-Container.
Durch Docker Compose bieten wir einfache Möglichkeiten zur Einrichtung von SSL und Überwachung, lesen Sie mehr in out [Docker-Dokumentation](https://github.com/ERDDAP/erddap/blob/main/DOCKER.md) .
Wenn Sie bereits Docker verwenden, werden Sie wahrscheinlich die Docker-Version bevorzugen.
Wenn Sie auf Cloud-Diensten laufen möchten, werden Sie wahrscheinlich die Docker-Version bevorzugen.
*  **Amazon** - Wenn Sie installieren ERDDAP™ auf einer Amazon Web Services EC2-Instanz, siehe diese [Amazon Web Services Übersicht](/docs/server-admin/additional-information#amazon) zuerst.
*  **Linux und Macs** — ERDDAP™ funktioniert hervorragend auf Linux- und Mac-Computern. Siehe die folgenden Anweisungen.
*  **Windows** Windows ist gut zum Testen ERDDAP™ und für den persönlichen Gebrauch (siehe unten stehende Anweisungen) ,
aber wir empfehlen nicht, es für die Öffentlichkeit zu verwenden ERDDAP™ Einsätze. Laufen ERDDAP™ unter Windows können Probleme auftreten:
insbesondere, ERDDAP™ Möglicherweise können Dateien nicht schnell gelöscht und/oder umbenennt werden. Dies ist wahrscheinlich auf Antivirus-Software zurückzuführen
   (z.B. von McAfee und Norton) Hier werden die Dateien auf Viren überprüft. Wenn Sie auf dieses Problem stoßen
(was durch Fehlermeldungen in der [log.txt](/docs/server-admin/additional-information#log) Datei wie
"Kann nicht gelöscht werden ..."), kann das Ändern der Einstellungen der Antivirensoftware das Problem teilweise lindern. Oder verwenden Sie stattdessen einen Linux- oder Mac-Server.

 **Die Norm ERDDAP™ Installationsanweisungen für Linux, Macs und Windows-Computer sind:** 

0. Stellen Sie sicher, dass alle Abhängigkeiten installiert sind. Auf Nicht-Windows-Maschinen (Linux und Mac) Sie brauchen csh.

##  Java  {#java} 

1.  [für ERDDAP™ v2.29.0+, eingerichtet Java 25.](#java) 
Aus Sicherheitsgründen ist es fast immer am besten, die neueste Version von Java 25.
Bitte downloaden und installieren Sie die neueste Version von
    [OpenJDK von Adoptium (Temurin) 25 (LTS) ](https://adoptium.net/temurin/releases/?version=25) .
Um die Installation zu überprüfen, laufen `/javaJreBinDirectory/java -version` z.B.
    `/usr/local/jdk-25.0.1+8/jre/bin/java` .

    ERDDAP™ Arbeiten mit Java aus anderen Quellen, aber wir empfehlen Adoptium, weil es das wichtigste, von der Gemeinschaft unterstützte,
frei (Wie in Bier und Sprache) Fassung Java 25, die langfristige Unterstützung bietet (Kostenlose Upgrades für viele Jahre nach dem ersten Release) .
Aus Sicherheitsgründen aktualisieren Sie bitte Ihre ERDDAP 's Version von Java periodisch als neue Versionen von Java 25 von Adoptium erhältlich.

    ERDDAP™ wurde ausgiebig mit 25 getestet und verwendet, nicht mit anderen Versionen. Aus verschiedenen Gründen testen und unterstützen wir keine anderen Versionen von Java .
     
## Tomcat{#tomcat} 

2.  [Aufbau](#tomcat)   [Tomcat](https://tomcat.apache.org) Tomcat ist der am weitesten verbreitete Java Anwendungsserver,
welches Java Software, die zwischen den Netzwerkdiensten des Betriebssystems steht und Java Server-Software wie ERDDAP™ .
Es ist freie und Open Source Software (FOSS) .

Sie können einen anderen verwenden Java Anwendungsserver (z. B. Jetty) , aber wir testen nur mit und unterstützen Tomcat.

   * Laden Sie Tomcat herunter und entpacken Sie es auf Ihrem Server oder PC.
Aus Sicherheitsgründen ist es fast immer am besten, die neueste Version von Tomcat 10 zu verwenden. (Version 9 und unten sind nicht akzeptabel) 
die für die Arbeit mit Java 25 oder neuer. Im Folgenden wird das Tomcat-Verzeichnis als `Tomcat` .

 Warnung&#33;   Wenn Sie bereits einen Tomcat mit einer anderen Webanwendung haben (Vor allem Gefahren) Wir empfehlen, dass Sie installieren ERDDAP™ in
      [ein zweiter Tomcat](/docs/server-admin/additional-information#second-tomcat) , weil ERDDAP™ braucht unterschiedliche Tomcat-Einstellungen
und sollte nicht mit anderen Anwendungen für das Gedächtnis zu kämpfen haben.

     * Unter Linux, [Download der "Core" "tar" .gz Tomcat-Verteilung](https://tomcat.apache.org/download-10.cgi) und packen Sie es aus.
Wir empfehlen das Auspacken in `/usr/lokal` .
     * Auf einem Mac ist Tomcat wahrscheinlich bereits in `/Bibliothek/Tomcat` , sollte es jedoch auf die neueste Version von Tomcat 10 aktualisieren.
Wenn Sie es herunterladen, [Download der "Core" "tar" .gz Tomcat-Verteilung](https://tomcat.apache.org/download-10.cgi) und entpacken Sie es in `/Bibliothek/Tomcat` .
     * Unter Windows können Sie [Laden Sie die "Core" "zip" Tomcat Distribution herunter](https://tomcat.apache.org/download-10.cgi) 
        (die sich nicht mit der Windows-Registrierung anlegt und die Sie von einer DOS-Befehlszeile aus steuern) und packen Sie es in einem entsprechenden Verzeichnis aus.
        (Für die Entwicklung verwenden wir die Verteilung "Core" "zip". Wir machen einen `/Programme` Verzeichnis und packen Sie es dort aus.) 
Oder Sie können die Verteilung "Core" "64-Bit Windows zip" herunterladen, die weitere Funktionen enthält.
Wenn es sich bei der Distribution um ein Windows-Installationsprogramm handelt, wird Tomcat wahrscheinlich zum Beispiel `/Programmdateien/apache-tomcat-10.0.23` .
             
### server.xml{#serverxml} 

*  [server.xml](#serverxml) - In der `tomcat/conf/server.xml` Datei, es gibt zwei Änderungen, die Sie an jeder der beiden vornehmen sollten ` <Connector> ` Tags
   (einer für `&lt;Connector port="8080"` und einer für `&lt;Conector port="8443"` ) .
   1.  (Empfohlen) Erhöhung der `Verbindung Timeout` Parameterwert, vielleicht bis 300000 (Millisekunden, das sind 5 Minuten) .
   2.  (Empfohlen) Einen neuen Parameter hinzufügen: `relaxQueryChars="[]" | „` . Dies ist optional und etwas weniger sicher,
Es entfällt jedoch die Notwendigkeit, dass Benutzer diese Zeichen prozentual codieren müssen, wenn sie in den Parametern der URL einer Benutzeranfrage vorkommen.
             
### Inhalt.xml{#contentxml} 

* context.xml -- Ressourcen-Cache - In `tomcat/conf/context.xml` unmittelbar vor dem ` </Context> ` tag, ändern Sie den Ressourcen-Tag
   (oder fügen Sie es hinzu, wenn es nicht bereits da ist) um den CacheMaxSize-Parameter auf 80000 zu setzen:
  ```
  <Resources cachingAllowed="true" cacheMaxSize="80000" />
  ```
Dies vermeidet zahlreiche Warnungen in catalina.out, die alle mit
  ```
  WARNING [main] org.apache.catalina.webresources.Cache.getResource Unable to add the resource at [/WEB-INF/classes/...]
  ```
         
### Apache Timeout{#apache-timeout} 

* Ändern Sie auf Linux-Computern die Apache-Timeout-Einstellungen so, dass zeitraubende Benutzeranforderungen keine Timeout-Einstellungen haben
   (mit dem, was oft als "Proxy" oder "Bad Gateway" Fehler erscheint) Als Root-Benutzer:
  * Ändern Sie den Apache ` http d.conf` Datei (In der Regel in `/etc/ http d/conf/` ) :
    * Ändern Sie das Bestehende ` <Timeout> ` Einstellung (oder eine am Ende der Datei hinzufügen) bis 3600 (Sekunden) anstelle der Vorgabe 60 oder 120 Sekunden.
    * Ändern Sie das Bestehende ` <ProxyTimeout> ` Einstellung (oder eine am Ende der Datei hinzufügen) bis 3600 (Sekunden) anstelle der Vorgabe 60 oder 120 Sekunden.
  * Apache neu starten: `/usr/sbin/apachectl -k anmutig`   (Aber manchmal ist es in einem anderen Verzeichnis) .

### Sicherheit{#security} 
         
* Sicherheitsempfehlung: Siehe [Diese Anweisungen](https://tomcat.apache.org/tomcat-10.0-doc/security-howto.html) um die Sicherheit von
Ihre Tomcat Installation, insbesondere für öffentliche Server.
         
* für die Öffentlichkeit ERDDAP™ Installationen auf Linux und Macs, ist es am besten, Tomcat einzurichten (Das Programm) als zum Nutzer gehörend `Tomcat` 
   (einem separaten Benutzer mit eingeschränkten Berechtigungen und [Kein Passwort](https://unix.stackexchange.com/questions/56765/creating-an-user-without-a-password) ) .
Somit kann nur der Super-Benutzer zum Handeln als Benutzer wechseln `Tomcat` Dies macht es Hackern unmöglich, sich bei Ihrem Server als Benutzer anzumelden. `Tomcat` .
Und in jedem Fall sollten Sie es so machen, dass die `Tomcat` Benutzer haben sehr begrenzte Berechtigungen auf dem Dateisystem des Servers (read+write+execute-Privilegien)
für die `Apache-Tomcat` Verzeichnisbaum und ` <bigParentDirectory> ` und schreibgeschützte Rechte für Verzeichnisse mit Daten, die ERDDAP™ braucht Zugang zu.
  * Du kannst die `Tomcat` Benutzerkonto (die kein Passwort hat) unter Verwendung des Befehls:
    ```
    sudo useradd tomcat -s /bin/bash -p '*'
    ```
  * Sie können zum Arbeiten als Benutzer wechseln `Tomcat` unter Verwendung des Befehls
    ```
    sudo su - tomcat
    ```
     (Es wird Sie nach dem Superuser-Passwort fragen, um die Erlaubnis dazu zu erhalten.) 
    * Sie können die Arbeit als User Tomcat beenden, indem Sie den Befehl
    ```
    exit
    ````
    * Machen Sie die meisten der Rest der Tomcat und ERDDAP™ Setup-Anweisungen als Benutzer `Tomcat` Später führen Sie die `startup.sh` und `shutdown.sh` Skripte als Benutzer `Tomcat` 
so dass Tomcat die Erlaubnis hat, in seine Protokolldateien zu schreiben.
    * Nach dem Auspacken Tomcat, vom Elternteil der `Apache-Tomcat` Verzeichnis:
      * Ändern Sie den Besitz des Apache-Tomcat-Verzeichnisbaums an den Tomcat-Benutzer.
        ```
        chown -R tomcat apache-tomcat-10.0.23
        ```
         (Ersetzen Sie jedoch den tatsächlichen Namen Ihres Tomcat-Verzeichnisses) .
      * Ändern Sie die "Gruppe" in tomcat, Ihren Benutzernamen oder den Namen einer kleinen Gruppe, die tomcat und alle Administratoren von Tomcat enthält. ERDDAP :
        ```
        chgrp -R yourUserName apache-tomcat-10.0.23
        ```
      * Ändern Sie die Berechtigungen so, dass tomcat und die Gruppe Berechtigungen lesen, schreiben und ausführen:
        ```
        chmod -R ug+rwx apache-tomcat-10.0.23
        ```
      * Entfernen Sie die Berechtigungen "anderer" Benutzer zum Lesen, Schreiben oder Ausführen:
        ```
        chmod -R o-rwx apache-tomcat-10.0.23
        ```
Dies ist wichtig, weil es verhindert, dass andere Benutzer möglicherweise sensible Informationen in ERDDAP™ Setup-Dateien.

### Speicher{#memory} 

Set Tomcat Umgebungsvariablen

* Unter Linux und Macs:
Erstellen einer Datei `tomcat/bin/setenv.sh`   (oder in Red Hat Enterprise Linux \\[ RH \\] , Edit `~tomcat/conf/tomcat10.conf` ) um die Umgebungsvariablen von Tomcat festzulegen.
Diese Datei wird verwendet von `tomcat/bin/startup.sh` und `shutdown.sh` Die Datei sollte etwa Folgendes enthalten:
  ```
  export JAVA_HOME=/usr/local/jdk-25.0.1+8
  export JAVA_OPTS='-server -Djava.awt.headless=true -Xmx1500M -Xms1500M'
  export TOMCAT_HOME=/usr/local/apache-tomcat-10.0.23
  export CATALINA_HOME=/usr/local/apache-tomcat-10.0.23
  ```
   (aber ersetzen Sie die Verzeichnisnamen von Ihrem Computer) .
   (Wenn Sie vorher festgelegt haben `JRE HOME` Sie können das entfernen.) 
Auf Macs müssen Sie wahrscheinlich nicht festlegen `JAVA — HOME` .

* Unter Windows:
Erstellen einer Datei `tomcat\bin\\setenv.bat` um die Umgebungsvariablen von Tomcat festzulegen.
Diese Datei wird verwendet von `tomcat\bin\\startup.bat` und ` shutdown.bat ` .
Die Datei sollte etwas enthalten wie:
  ```
  SET "JAVA_HOME=\\someDirectory\\jdk-25.0.1+8"
  SET "JAVA_OPTS=-server -Xmx1500M -Xms1500M"
  SET "TOMCAT_HOME=\\Program Files\\apache-tomcat-10.0.23"
  SET "CATALINA_HOME=\\Program Files\\apache-tomcat-10.0.23"
  ```
   (aber ersetzen Sie die Verzeichnisnamen von Ihrem Computer) .
Wenn dies nur für lokale Tests ist, entfernen Sie "-Server".
   (Wenn Sie vorher festgelegt haben `JRE HOME` Sie können das entfernen.) 

Die `-Xmx` und `-Xms` Speichereinstellungen sind wichtig, weil ERDDAP™ Funktioniert besser mit mehr Gedächtnis.
Immer eingestellt `-Xms` auf den gleichen Wert wie `-Xmx` .

* Für 32 Bit Betriebssysteme und 32 Bit Java :
64 Bit Java ist viel besser als 32 Bit Java aber 32 Bit Java wird funktionieren, solange der Server nicht wirklich beschäftigt ist.
Je mehr physischer Speicher im Server, desto besser: 4+ GB ist wirklich gut, 2 GB ist okay, weniger wird nicht empfohlen.
mit 32 Bit Java , auch mit reichlich physischem Gedächtnis, Tomcat und Java wird nicht ausgeführt, wenn Sie versuchen zu setzen `-Xmx` weit über 1500M (1200M auf einigen Computern) .
Wenn Ihr Server weniger als 2 GB Speicher hat, reduzieren Sie die `-Xmx` Wert („M'egaBytes) bis zur Hälfte des physischen Speichers des Computers.

* Für 64 Bit Betriebssysteme und 64 Bit Java :
64 Bit Java Funktioniert nur auf einem 64-Bit-Betriebssystem.
  * mit Java 8, müssen Sie hinzufügen `-d64` Zum Tomcat `CATALINA OPS` Parameter in `setenv.bat` .
  * mit Java 21, wählen Sie 64 Bit Java Wenn Sie eine Version von Java markiert "64 Bit".

mit 64 Bit Java , Tomcat und Java Kann sehr hoch verwenden `-Xmx` und `-Xms` Einstellungen. Je mehr physischer Speicher im Server, desto besser.
Als vereinfachender Vorschlag: Wir empfehlen Ihnen Set `-Xmx` und `-Xms` bis („M'egaBytes) bis 1/2 (oder weniger) des physischen Gedächtnisses des Computers.
Sie können sehen, ob Tomcat, Java , und ERDDAP™ laufen tatsächlich im 64-Bit-Modus, indem sie nach "Bit" suchen, in ERDDAP 's Daily Report E-Mail
oder im `bigParentDirectory/logs/ [log.txt](/docs/server-admin/additional-information#log) ` Datei ( `bigParentDirektorat` ist spezifiziert in [setup.xml](#setupxml) ) .

#### Sammlung von Abfällen{#garbage-collection} 

* In ERDDAP™ s [log.txt](/docs/server-admin/additional-information#log) Datei, Sie werden viele sehen "GC" (Ausfall der Zuweisung) " Nachrichten.
Dies ist normalerweise kein Problem. Es ist eine häufige Nachricht von einem normal arbeitenden Java Sagen, dass es gerade einen kleinen Müll beendet hat
Sammlung, weil es lief aus dem Raum in Eden (Der Abschnitt des Java Haufen für sehr junge Objekte) Normalerweise zeigt Ihnen die Nachricht
   `memoryUseBefore-&gt;memoryUseAfter` Wenn diese beiden Zahlen dicht beieinander liegen, bedeutet das, dass die Müllsammlung nicht produktiv war.
Die Nachricht ist nur ein Zeichen von Schwierigkeiten, wenn sie sehr häufig ist (alle paar Sekunden) , nicht produktiv, und die Zahlen sind groß und wachsen nicht,
die zusammen auf das Java braucht mehr Gedächtnis, kämpft, um Gedächtnis freizugeben, und ist unfähig, Gedächtnis freizugeben.
Dies kann während einer stressigen Zeit passieren, dann gehen Sie weg. Aber wenn es anhält, ist das ein Zeichen von Schwierigkeiten.
* Wenn Sie sehen `java.lang.OutOfMemoryError` s in ERDDAP™ s [log.txt](/docs/server-admin/additional-information#log) Datei,
siehe [OutOfMemoryError](/docs/server-admin/additional-information#outofmemoryerror) für Tipps zur Diagnose und Lösung der Probleme.
         
### Genehmigungen{#permissions} 

*  [Unter Linux und Macs ändern Sie die Berechtigungen](#permissions) von allen `*.sh` Dateien in `Tomcat/bin/` vom Eigentümer auszuführen:
  ```
  chmod +x *.sh
  ```

### Schriftarten{#fonts} 

*  [Schriften für Bilder:](#fonts) Wir bevorzugen die freie [DejaVu-Schriftarten](https://dejavu-fonts.github.io/) zum anderen Java Schriftarten.
Die Verwendung dieser Schriftarten wird dringend empfohlen, ist aber nicht erforderlich.

Wenn Sie die DejaVu-Schriftarten nicht verwenden möchten, müssen Sie die fontFamily-Einstellung in setup.xml auf ` <fontFamily> SansSerif </fontFamily> ` ,
die mit allen verfügbar ist Java Verteilungen. Wenn Sie setzen ` <fontFamily> ` zum Namen einer Schriftart, die nicht verfügbar ist, ERDDAP™ wird nicht geladen
und druckt eine Liste der verfügbaren Schriftarten im `log.txt` Datei. Sie müssen eine dieser Schriftarten verwenden.

Wenn Sie die DejaVu-Schriftarten verwenden, stellen Sie bitte sicher, dass ` <fontFamily> ` Einstellung in setup.xml ist ` <fontFamily> DejaVu Sans </fontFamily> ` .

Um die DejaVu-Schriftarten zu installieren, laden Sie bitte herunter [DejaVuFonts .zip ](/DejaVuFonts.zip)   (5,522,795 Bytes, MD5 = 33E1E61FAB06A547851ED308B4FFEF42) 
und entpacken Sie die Schriftartendateien in ein temporäres Verzeichnis.

  * Unter Linux:
    * für Linux Adoptium Java Verteilungen, siehe [Diese Anweisungen](https://blog.adoptopenjdk.net/2021/01/prerequisites-for-font-support-in-adoptopenjdk/) .
    * mit anderen Java Verteilungen: Wie die `Tomcat` Benutzer, kopieren Sie die Font-Dateien in `$JAVA HOME/lib/fonts` so Java Sie können die Fonts finden.
Denken Sie daran: Wenn/wenn Sie später auf eine neuere Version von Java Sie müssen diese Fonts neu installieren.
  * Auf Macs: Für jede Schriftartdatei doppelklicken Sie darauf und klicken Sie dann auf Font installieren.
  * Unter Windows 7 und 10: Wählen Sie im Windows Explorer alle Schriftartendateien aus. Rechtsklick. Klicken Sie auf Install.
             
### Test Tomcat{#test-tomcat} 

* Testen Sie Ihre Tomcat Installation.
  * Linux:
    * Als Benutzer "tomcat", laufen `tomcat/bin/startup.sh` .
    * Sehen Sie sich Ihre URL + ":8080/" in Ihrem Browser an (z.B. [ http://coastwatch.pfeg.noaa.gov:8080/ ](http://coastwatch.pfeg.noaa.gov:8080/) ) .
  * Mac (tomcat als Systemadministrator-Benutzer ausführen) :
    * Lauf `tomcat/bin/startup.sh` .
    * Sehen Sie sich Ihre URL + ":8080/" in Ihrem Browser an (z.B. [ http://coastwatch.pfeg.noaa.gov:8080/ ](http://coastwatch.pfeg.noaa.gov:8080/) ) .
Beachten Sie, dass Ihr Tomcat standardmäßig nur für Sie zugänglich ist. Sie ist nicht öffentlich zugänglich.
  * Windows localhost:
    * Klicken Sie mit der rechten Maustaste auf das Tomcat-Symbol im Systemfach und wählen Sie "Service starten".
    * Ansicht [ http://127.0.0.1:8080/ ](http://127.0.0.1:8080/) oder vielleicht [ http://localhost:8080/ ](http://localhost:8080/) In Ihrem Browser. Beachten Sie, dass Ihr Tomcat standardmäßig nur für Sie zugänglich ist. Sie ist nicht öffentlich zugänglich.

Sie sollten die Tomcat "Glückwunsch" Seite sehen.

Wenn es Probleme gibt, siehe die Tomcat-Protokolldatei unter `tomcat/logs/catalina.out` .

### Probleme mit der Tomcat-Installation?{#troubles-with-the-tomcat-installation} 

* Unter Linux und Mac, wenn Sie Tomcat oder ERDDAP™   (oder vielleicht können Sie sie einfach nicht von einem Computer außerhalb Ihrer Firewall erreichen) ,
Sie können testen, ob Tomcat Port 8080 hört, indem Sie (als Wurzel) auf einer Kommandozeile des Servers:

  ```
  netstat -tuplen | grep 8080
  ```

Das sollte eine Zeile mit etwas wie zurückgeben:

  ```
  tcp 0 0 :::8080 :::* LISTEN ## ##### ####/java
  ```

   (wo `#` ist einige Ziffer) , angibt, dass a `Java` Prozess (Vermutlich Tomcat) hört auf Port "8080" für "tcp" Verkehr.
Wenn keine Zeilen zurückgegeben wurden, wenn die zurückgegebene Zeile signifikant unterschiedlich ist oder wenn zwei oder mehr Zeilen zurückgegeben wurden, kann es zu einem Problem mit den Porteinstellungen kommen.

* Siehe die Tomcat Log-Datei `tomcat/logs/catalina.out` Tomcat Probleme und einige ERDDAP™ Startprobleme werden dort fast immer angezeigt.
Dies ist üblich, wenn Sie zum ersten Mal einrichten ERDDAP™ .

* Siehe: [Tomcat](https://tomcat.apache.org/) Website oder suchen Sie im Internet nach Hilfe, aber lassen Sie uns bitte wissen, welche Probleme Sie hatten und welche Lösungen Sie gefunden haben.

* Sehen Sie unsere [Abschnitt über zusätzliche Unterstützung](/docs/intro#support) .
             
###  ERDDAP™ Inhalt{#erddap-content} 
3.   [Einrichtung der `tomcat/content/erddap` Konfigurationsdateien.](#erddap-content) 
Unter Linux, Mac und Windows herunterladen [erddapContent .zip ](https://github.com/ERDDAP/erddapContent/releases/download/content1.0.1/erddapContent.zip) 
und es in die `Tomcat` Verzeichnis, Erstellen `tomcat/content/erddap` .

 Version 1.0.1, 20683 Bytes, MD5=98a8099e7e674da59fe35e9c96efa7b5, datiert 2025-06-02  

#### Sonstiges Verzeichnis{#other-directory} 

für Red Hat Enterprise Linux (RH) oder für andere Situationen, in denen Sie das Tomcat-Verzeichnis nicht ändern dürfen oder in denen Sie möchten / benötigen
Um die ERDDAP™ Inhaltsverzeichnis an einem anderen Ort aus einem anderen Grund (Zum Beispiel, wenn Sie Jetty anstelle von Tomcat verwenden) ,
Zacken `erddapContent .zip ` ins gewünschte Verzeichnis (auf die nur die `Tomcat` Nutzer hat Zugriff) und setzen die ` erddapContentDirectory ` Systemeigenschaft
 (z.B. ` erddapContentDirectory  =~tomcat/content/erddap ` ) so ERDDAP™ kann dieses neue Inhaltsverzeichnis finden.

### setup.xml{#setupxml} 

*  [Lesen Sie die Kommentare in `tomcat/content/erddap/setup.xml` ](#setupxml) und die geforderten Änderungen vorzunehmen. setup.xml ist die Datei mit allen Einstellungen, die angeben, wie Ihre ERDDAP™ Verhalten.

Für die erste Einrichtung MÜSSEN Sie zumindest diese Einstellungen ändern:
      *  ` <bigParentDirectory> ` 
      *  ` <emailEverythingTo> ` 
      *  ` <baseUrl> ` 
      *  ` <email...> ` Einstellungen
      *  ` <admin...> ` Einstellungen
      *  ` <baseHttpsUrl> `   (Wenn Sie einrichten https ) 

Wenn Sie die bigParentDirectory erstellen, aus dem übergeordneten Verzeichnis von bigParentDirectory:

    * Machen Sie `Tomcat` Benutzer der Eigentümer des `bigParentDirektorat` :
      ```
      chown -R tomcat bigParentDirectory
      ```
    * Ändern Sie die "Gruppe" in tomcat, Ihren Benutzernamen oder den Namen einer kleinen Gruppe, die tomcat und alle Administratoren von Tomcat enthält. ERDDAP :
      ```
      chgrp -R yourUserName bigParentDirectory
      ```
    * Ändern Sie die Berechtigungen so, dass tomcat und die Gruppe Berechtigungen lesen, schreiben und ausführen:
      ```
      chmod -R ug+rwx bigParentDirectory
      ```
    * Entfernen Sie die Berechtigungen "anderer" Benutzer zum Lesen, Schreiben oder Ausführen. Dies ist wichtig, um zu verhindern, dass möglicherweise sensible Informationen gelesen werden
in ERDDAP™ Logfiles und Dateien mit Informationen über private Datensätze.
      ```
      chmod -R o-rwx bigParentDirectory
      ```

### Umweltvariablen{#environment-variables} 

Beginnend mit ERDDAP™ v2.13, ERDDAP™ Administratoren können jeden Wert in setup.xml überschreiben, indem sie eine Umgebungsvariable angeben.
Name ` ERDDAP valueName` vor dem Laufen ERDDAP™ z. B. Verwendung ` ERDDAP baseUrl` überschreibt die ` <baseUrl> ` Wert.
Dies kann beim Deployment praktisch sein ERDDAP™ mit einem Container wie Docker, da Sie Standardeinstellungen in setup.xml setzen können
und dann spezielle Einstellungen über Umgebungsvariablen liefern. Wenn Sie geheime Informationen an ERDDAP™ über dieses Verfahren,
Achten Sie darauf, dass die Informationen geheim bleiben. ERDDAP™ Umgebungsvariablen nur einmal pro Startup lesen,
In der ersten Sekunde des Starts ist eine Möglichkeit, dies zu verwenden: Setzen Sie die Umgebungsvariablen, starten ERDDAP ,
Warten Sie bis ERDDAP™ wird gestartet, dann die Umgebungsvariablen entschärfen.

###  datasets.xml  {#datasetsxml} 

* Lesen Sie die Kommentare in [ **Arbeiten mit dem datasets.xml Datei** ](/docs/server-admin/datasets) Später, nachdem Sie ERDDAP™ Laufen
Erstmals (in der Regel nur mit den Standarddatensätzen) Sie ändern das XML in `tomcat/content/erddap/ datasets.xml ` 
um alle Datensätze anzugeben, die Sie möchten ERDDAP™ zu dienen. Hier werden Sie den Großteil Ihrer Zeit verbringen
während der Einrichtung ERDDAP™ und später, während Sie Ihre ERDDAP™ .

Sie können ein Beispiel sehen [ datasets.xml über GitHub](https://github.com/ERDDAP/erddap/blob/main/development/jetty/config/datasets.xml) .
     
*  (unwahrscheinlich) Jetzt oder (Etwas wahrscheinlicher) in der Zukunft, wenn Sie die CSS-Datei von erddap ändern möchten, kopieren
   `tomcat/content/erddap/images/erddapStart2.css` bis `tomcat/content/erddap/images/erddap2.css` und dann Änderungen daran vornehmen.
Änderungen an `erddap2.css` nur wirksam werden, wenn ERDDAP™ wird neu gestartet und erfordert oft auch, dass der Benutzer die zwischengespeicherten Dateien des Browsers löscht.
     
 ERDDAP™ funktioniert nicht korrekt, wenn setup.xml oder datasets.xml Eine Datei ist keine gut ausgebildete XML-Datei. Nachdem Sie diese Dateien bearbeitet haben,
Es ist eine gute Idee, zu überprüfen, ob das Ergebnis gut geformtes XML ist, indem Sie den XML-Text in einen XML-Checker einfügen, wie [xmlvalidation](https://www.xmlvalidation.com/) .
     
### Installieren Sie die Datei erddap.war{#install-the-erddapwar-file} 

4. Unter Linux, Mac und Windows,   download [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)   in `Tomcat/Webapps` :

 Version 2.31.5, 720,290,032 Bytes, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4 vom 2026-12-18  

Die .war-Datei ist groß, weil sie hochauflösende Küsten-, Begrenzungs- und Höhendaten enthält, die zum Erstellen von Karten benötigt werden.

Frühere Versionen sind auf der [GitHub veröffentlicht Seite](https://github.com/ERDDAP/erddap/releases) .

### Proxy konfigurieren (Einsatzspezifisch)  {#proxy} 

 ERDDAP™ wird normalerweise hinter einem Webserver-Reverse-Proxy bereitgestellt, damit er auf Standard-HTTP-Ports bereitgestellt werden kann (80 und 443) .
SSL / TLS-Terminierung wird oft auch auf der Proxy-Schicht des Webservers blockiert. Die Besonderheiten hängen von den Anforderungen jedes Einsatzes ab.

#### Apache{#apache} 

1. Stellen Sie sicher, dass `mod proxy` und `mod proxy  http ` beladen sind:

```
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
```

2. Ändern Sie die bestehende ` <VirtualHost> ` Tag (Wenn es einen) , oder fügen Sie eine am Ende der Datei:
```
<VirtualHost *:80>
   ServerName YourDomain.org
   ProxyRequests Off
   ProxyPreserveHost On
   ProxyPass /erddap http://localhost:8080/erddap
   ProxyPassReverse /erddap http://localhost:8080/erddap
</VirtualHost>
```

Wenn ERDDAP™ auf einem anderen Weg als `/Erddap` , setzt auch die `X-Forwarded-Prefix` Header zum
Streckenabschnitt  vor  `/Erddap` Diese Einstellung wäre angemessen für eine ERDDAP™ serviert in
 `/Subpath/Erddap` :

```
RequestHeader set X-Forwarded-Prefix /subpath
```

3. Starten Sie Apache neu: `/usr/sbin/apachectl -k anmutig`   (Aber manchmal ist es in einem anderen Verzeichnis) .
         
#### NGINX{#nginx} 

Setzen Sie in der nginx config-Datei diese Header:
```
proxy_set_header Host              $http_host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header REMOTE_ADDR       $remote_addr;
proxy_set_header HTTP_CLIENT_IP    $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

Wenn ERDDAP™ auf einem anderen Weg als `/Erddap` , setzt auch die `X-Forwarded-Prefix` Header zum
Streckenabschnitt  vor  `/Erddap` Diese Einstellung wäre angemessen für eine ERDDAP™ serviert in
 `/Subpath/Erddap` :

```
proxy_set_header X-Forwarded-Prefix /subpath
```


Um NGINX und ERDDAP™ korrekt arbeiten mit https , müssen Sie den folgenden Snippet innerhalb der Tomcat Server.xml ` <Host> ` Feld:
```
<Valve className="org.apache.catalina.valves.RemoteIpValve"
  remoteIpHeader="X-Forwarded-For"
  protocolHeader="X-Forwarded-Proto"
  protocolHeaderHttpsValue="https" />
```
     
### Start Tomcat{#start-tomcat} 

*  (Ich empfehle nicht, den Tomcat Web Application Manager zu verwenden. Wenn Sie Tomcat nicht vollständig herunterfahren und starten, haben Sie früher oder später PermGen-Speicherprobleme.) 
*  (Wenn Sie unter Linux oder Mac OS einen speziellen Benutzer zum Ausführen von Tomcat erstellt haben, z. B. tomcat, denken Sie daran, die folgenden Schritte als dieser Benutzer auszuführen.) 
* Wenn Tomcat bereits läuft, schließen Sie Tomcat mit (Linux oder Mac OS)   `tomcat/bin/shutdown.sh` 
oder (in Windows)   `tomcat\bin\\ shutdown.bat ` 

Unter Linux, verwenden `ps -ef | grep tomcat` Vorher und Nachher `shutdown.sh` um sicherzustellen, dass der Tomcat-Prozess gestoppt wurde.
Der Prozess sollte vor dem Herunterfahren aufgelistet werden und schließlich nach dem Herunterfahren nicht aufgeführt werden.
Es kann eine Minute oder zwei für ERDDAP™ vollständig herunterzufahren. Seien Sie geduldig. Oder wenn es so aussieht, als würde es nicht von selbst aufhören, verwenden Sie:
   `töten -9 <processID> ` 
* Start Tomcat mit (Linux oder Mac OS)   `tomcat/bin/startup.sh` oder (in Windows)   `tomcat\bin\\startup.bat` 

## Ist ERDDAP™ Laufen?{#is-erddap-running} 

Verwenden Sie einen Browser, um zu versuchen, anzuzeigen http://www.YourServer.org/erddap/status.html.
 
 ERDDAP™ startet ohne geladene Datasets. Datasets werden in einen Hintergrundthread geladen und werden so einzeln verfügbar.

### Fehlerbehebung{#troubleshooting} 

* Wenn eine Anfrage von einem Benutzer kommt, geht es zu Apache (auf Linux und Mac OS Computern) , dann Tomcat, dann ERDDAP™ .
* Sie können sehen, was zu Apache kommt (und damit verbundene Fehler) in den Apache-Protokolldateien.
*    [Sie](/docs/server-admin/additional-information#tomcat-logs) kann sehen, was zu Tomcat kommt (und damit verbundene Fehler) 
in den Tomcat-Protokolldateien ( `tomcat/logs/catalina.out` und andere Dateien in diesem Verzeichnis) .
*    [Sie](/docs/server-admin/additional-information#log) kann sehen, was kommt ERDDAP Diagnosemeldungen von ERDDAP ,
und Fehlermeldungen von ERDDAP , im ERDDAP™   ` <bigParentDirectory> /logs/log.txt` Datei.
* Tomcat startet nicht ERDDAP™ bis Tomcat eine Anfrage für ERDDAP™ So können Sie in den Tomcat-Protokolldateien sehen, ob es
Beginn ERDDAP™ oder wenn eine Fehlermeldung zu diesem Versuch vorliegt.
* Wann ERDDAP™ Es beginnt, es nennt das alte ERDDAP™ log.txt-Datei ( `logArchivedAt <CurrentTime> txt` ) und erstellt eine neue log.txt-Datei.
Wenn also die `log.txt` Datei ist alt, es ist ein Zeichen, dass ERDDAP™ Vor kurzem nicht neu gestartet. ERDDAP™ schreibt Log-Info in einen Puffer
und schreibt den Puffer nur periodisch in die Protokolldatei, aber Sie können ERDDAP™ um den Puffer in die Protokolldatei zu schreiben, indem Sie
     ` /erddap/status.html ` .

### Trouble: Alte Version von Java  {#trouble-old-version-of-java} 

Wenn Sie eine Version von Java Das ist zu alt für ERDDAP , ERDDAP™ wird nicht ausgeführt und Sie sehen eine Fehlermeldung in Tomcats Protokolldatei wie

```
Exception in thread "main" java.lang.UnsupportedClassVersionError:
_some/class/name_: Unsupported major.minor version _someNumber_
```

Die Lösung besteht darin, auf die neueste Version von Java Stellen Sie sicher, dass Tomcat es verwendet.

### Problem: Langsames Starten zum ersten Mal{#trouble-slow-startup-first-time} 

Tomcat muss beim ersten Mal eine Anwendung wie ERDDAP™ Es wird begonnen; insbesondere muss es die `erddap.war` Datei
 (Was wie ein .zip Datei) Auf einigen Servern wird der erste Versuch ERDDAP™ Ställe (30 Sekunden?) bis diese Arbeit abgeschlossen ist.
Auf anderen Servern wird der erste Versuch sofort fehlschlagen. Aber wenn Sie 30 Sekunden warten und es erneut versuchen, wird es gelingen, wenn ERDDAP™ wurde korrekt installiert.

Dafür gibt es keine Lösung. So funktioniert Tomcat einfach. Aber es tritt nur das erste Mal auf, nachdem Sie eine neue Version von ERDDAP™ .

## Herunterfahren und Neustart{#shut-down-and-restart} 

In Zukunft zu schließen (und Neustart)   ERDDAP™ , siehe [Wie man Tomcat herunterfährt und neu startet und ERDDAP ](/docs/server-admin/additional-information#shut-down-and-restart) .

## Ärger?{#trouble} 

Probleme bei der Installation von Tomcat oder ERDDAP™ Sehen Sie unsere [Abschnitt über zusätzliche Unterstützung](/docs/intro#support) .

## E-Mail-Benachrichtigung über neue Versionen von ERDDAP  {#email-notification-of-new-versions-of-erddap} 

Wenn Sie eine E-Mail erhalten möchten, wenn eine neue Version von ERDDAP™ Ist verfügbar oder andere wichtige ERDDAP™ Ankündigungen,
Sie können der ERDDAP™ Bekanntmachungsliste [Hier](https://groups.google.com/g/erddap-announce) Diese Liste entspricht im Durchschnitt etwa einer E-Mail alle drei Monate.

## Customize{#customize} 

*  [Passen Sie Ihre ERDDAP™ um Ihre Organisation hervorzuheben (nicht NOAA   ERD ) .](#customize) 
* Ändern Sie das Banner, das oben auf allen erscheint ERDDAP™ .html Seiten durch Bearbeiten der ` <startBodyHtml5> ` Tag in Ihrem ` datasets.xml ` Datei.
(Wenn es keinen gibt, kopieren Sie den Standard von) ERDDAP™ s `tomcat/webapps/erddap/WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml` Datei
in ` datasets.xml ` und editiere es. Zum Beispiel könnten Sie:
  * Verwenden Sie ein anderes Bild (d.h. das Logo Ihrer Organisation) .
  * Ändere die Hintergrundfarbe.
  * Änderung ERDDAP™ " zu " YourOrganization 's ERDDAP™ „
  * Ändern Sie "Einfacher Zugriff auf wissenschaftliche Daten" in "Einfacher Zugriff auf die Daten von  YourOrganization".
  * Ändern Sie die Links "Präsentiert von", um Links zu Ihrer Organisation und Finanzierungsquellen zu sein.
* Ändern Sie die Informationen auf der linken Seite der Startseite, indem Sie die ` <theShortDescriptionHtml> ` Tag in Ihrem ` datasets.xml ` Datei.
(Wenn es keinen gibt, kopieren Sie den Standard von) ERDDAP™ s `tomcat/webapps/erddap/WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml` Datei
in ` datasets.xml ` und editiere es. Zum Beispiel könnten Sie:
  * Beschreiben Sie, was Ihre Organisation und / oder Gruppe tut.
  * Beschreiben Sie, welche Art von Daten diese ERDDAP™ hat.
  * Um das Symbol zu ändern, das auf den Registerkarten des Browsers erscheint, setzen Sie die favicon.ico Ihrer Organisation in `tomcat/content/erddap/images/` .
Siehe https://en.wikipedia.org/wiki/Favicon.
 
