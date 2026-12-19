---
sidebar_position: 2
---
# Oppdater
Hvordan gjøre en oppdatering av en eksisterende ERDDAP™ på din server

## Endringer{#changes} 
1. Gjør endringene oppført i [Endringer](/changes) i avsnittet med tittelen " Ting ERDDAP™ Administratorer trenger å vite og gjøre - for alle ERDDAP™ versjoner siden den versjonen du brukte.
     
##  Java  {#java} 
2. Hvis du oppgraderer fra ERDDAP™ versjon 2.18 eller nedenfor, må du bytte til Java 25 (eller nyere) og den tilhørende Tomcat 10. Se det vanlige ERDDAP™ installasjonsanvisninger for [ Java ](/docs/server-admin/deploy-install#java) og [Tomcat](/docs/server-admin/deploy-install#tomcat) Du må også kopiere din _tomcat_/content/erddap katalog fra din gamle Tomcat installasjon til din nye Tomcat installasjon.

## Last ned{#download} 
3. Last ned [Erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) inn i `tomcat/webapps` ..
     (versjon 2.31.5, 720.292.032 bytes, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, datert 2026-12-18) 
     
## messages.xml{#messagesxml} 
4. 
    * Vanlig: Hvis du oppgraderer fra ERDDAP™ versjon 1.46 (eller over) og du bare bruker standard meldinger, den nye standard meldinger.xml vil bli installert automatisk (blant .class-filer via erddap.war) ..
         
    * Sjeldne: Hvis du oppgraderer fra ERDDAP™ versjon 1.44 (eller under) ,
du må slette den gamle meldinger.xml-filen:
         _tomcat_/content/erddap / Meldinger.xml.
De nye standard messages.xml vil bli installert automatisk (blant .class-filer via erddap.war) ..
         
    * Sjeldne: Hvis du alltid gjør endringer i standard messages.xml fil (på plass) ,
du må gjøre disse endringene i den nye messages.xml-filen (som er
WEB-INF/classes/gov/noaa/pfel/erddap/utili/messages.xml etter at erddap.war er dekomprimert av Tomcat).
         
    * Sjeldne: Hvis du opprettholder en egendefinert melding.xml-fil i _tomcat_/content/erddap /,
Du må finne ut (via diff) hvilke endringer har blitt gjort til standardmeldingene.xml (som er i den nye erddap.war som
WEB-INF/classes/gov/noaa/pfel/erddap/utili/messages.xml) og endre din egendefinerte messages.xml-fil.
         
## Installer{#install} 
5. Installer den nye ERDDAP™ i Tomcat:
* Ikke bruk Tomcat Manager. Før eller senere vil det være problemstillinger i minnet. Det er bedre å faktisk avslutte og starte Tomcat.
* Bytt ut referanser til  tomcat  nedenfor med den faktiske Tomcat-katalogen på datamaskinen.
     
### Linux og Macs{#linux-and-macs} 
1. Avslutt Tomcat: Fra en kommandolinje, bruk:  tomcat /bin/shutdown.sh
Og bruk ps-ef | grep tomcat for å se om/når prosessen er stoppet. (Det kan ta et minutt eller to.) 
2. Fjern dekomprimert ERDDAP™ installasjon: I  tomcat /webapps, bruk
rm-rf erddap
3. Slett den gamle erddap.war-filen: I  tomcat /webapps, bruk rm erddap.war
4. Kopier den nye erddap.war-filen fra den midlertidige katalogen til  tomcat /webapps
5. Start Tomcat på nytt og ERDDAP : bruk  tomcat /bin/startup.sh
6. Vis ERDDAP™ i nettleseren din for å sjekke om omstarten lykkes.
     (Ofte må du prøve noen ganger og vente et øyeblikk før du ser ERDDAP™ ..)   
             
### Vinduer{#windows} 
1. Slå av Tomcat: Fra en kommandolinje, bruk:  tomcat \\bin\\ shutdown.bat 
2. Fjern dekomprimert ERDDAP™ installasjon: I  tomcat /webapps, bruk
del /S/Q erddap
3. Slett den gamle erddap.war-filen: I  tomcat \\webapps, bruk del erddap.war
4. Kopier den nye erddap.war-filen fra den midlertidige katalogen til  tomcat \\webapps
5. Start Tomcat på nytt og ERDDAP : bruk  tomcat \\bin\\startup.bat
6. Vis ERDDAP™ i nettleseren din for å sjekke om omstarten lykkes.
     (Ofte må du prøve noen ganger og vente et øyeblikk før du ser ERDDAP™ ..) 

Problemer med oppdatering ERDDAP Se vår [Seksjon om å få ekstra støtte](/docs/intro#support) ..
