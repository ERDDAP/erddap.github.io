---
sidebar_position: 2
---
# Uppdatering
Hur man gör en uppdatering av en befintlig ERDDAP™ på din server

## Förändringar{#changes} 
1. Gör ändringarna som anges i [Förändringar](/changes) i avsnittet med titeln "Things ERDDAP™ Administratörer behöver veta och göra för alla ERDDAP™ versioner sedan den version du använde.
     
##  Java  {#java} 
2. Om du uppgraderar från ERDDAP™ version 2.18 eller nedan måste du byta till Java 25 25 25 25 (eller nyare) och tillhörande Tomcat 10. Se regelbunden ERDDAP™ installationsanvisningar för [ Java ](/docs/server-admin/deploy-install#java) och [Tomcat](/docs/server-admin/deploy-install#tomcat) Du måste också kopiera din _tomcat_/content/erddap Katalog från din gamla Tomcat installation till din nya Tomcat installation.

## Ladda ner{#download} 
3. Ladda ner [Erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)   in `Tomcat/webapps` .
     (version 2.31.5, 720,290,032 byte, SHA256 = a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, daterad 2026-12-18) 
     
## meddelanden.xml{#messagesxml} 
4. 
    * Vanligt: Om du uppgraderar från ERDDAP™ version 1.46 (eller ovanför) och du använder bara standardmeddelanden, den nya standardmeddelanden.xml installeras automatiskt (bland .class filer via erddap.war) .
         
    * Sällsynta: Om du uppgraderar från ERDDAP™ version 1.44 (eller under) ,
Du måste ta bort den gamla meddelanden.xml-filen:
         _tomcat_/content/erddap /messages.xml.
De nya standardmeddelandena.xml installeras automatiskt (bland .class filer via erddap.war) .
         
    * Sällsynta: Om du alltid gör ändringar i standardmeddelandena.xml-filen (På plats) ,
Du måste göra dessa ändringar i den nya meddelanden.xml-filen (som är
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml efter erddap.war dekomprimeras av Tomcat).
         
    * Sällsynta: Om du upprätthåller en anpassad meddelanden.xml-fil i _tomcat_/content/erddap /,
Du måste räkna ut (via diff) Vilka ändringar har gjorts till standardmeddelandena.xml (som finns i den nya erddap.war som
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml) och ändra din anpassade meddelanden.xml-fil därefter.
         
## Installera{#install} 
5. Installera den nya ERDDAP™ I Tomcat:
Använd inte Tomcat Manager. Förr eller senare kommer det att finnas PermGen minnesproblem. Det är bättre att faktiskt stänga och starta Tomcat.
Ersätt referenser till  tomcat  nedan med den faktiska Tomcat-katalogen på din dator.
     
### Linux och Macs{#linux-and-macs} 
1. Shutdown Tomcat: Från en kommandorad, använd:  tomcat /bin/shutdown.sh
Använd ps -ef | grep tomcat för att se om/när processen har stoppats. (Det kan ta en minut eller två.) 
2. Ta bort dekomprimerad ERDDAP™ installation: I  tomcat /webapps, använd
RM -rf Erddap
3. Ta bort den gamla erddap.war-filen: I  tomcat /webapps, använd rm erddap.war
4. Kopiera den nya erddap.war-filen från den tillfälliga katalogen till  tomcat /webapps
5. Restart Tomcat och ERDDAP Använd  tomcat /bin/startup.sh
6. Utsikt ERDDAP™ i din webbläsare för att kontrollera att omstarten lyckades.
     (Ofta måste du prova några gånger och vänta en minut innan du ser ERDDAP™ .)   
             
### Windows Windows{#windows} 
1. Shutdown Tomcat: Från en kommandorad, använd:  tomcat \bin\\ shutdown.bat 
2. Ta bort dekomprimerad ERDDAP™ installation: I  tomcat /webapps, använd
Del /S/Q Erddap
3. Ta bort den gamla erddap.war-filen: I  tomcat \\webapps, använd del erddap.war
4. Kopiera den nya erddap.war-filen från den tillfälliga katalogen till  tomcat \\webapps
5. Restart Tomcat och ERDDAP Använd  tomcat \bin\\startup.bat
6. Utsikt ERDDAP™ i din webbläsare för att kontrollera att omstarten lyckades.
     (Ofta måste du prova några gånger och vänta en minut innan du ser ERDDAP™ .) 

Problem med att uppdatera ERDDAP Se vår [sektion om att få ytterligare stöd](/docs/intro#support) .
