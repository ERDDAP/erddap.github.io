---
sidebar_position: 1
---

# Installer
Hvordan å gjøre den første oppsett av ERDDAP™ på din server

 ERDDAP™ kan kjøres på enhver server som støtter Java og Tomcat (og andre programservere som Jetty, men vi støtter dem ikke) ..
 ERDDAP™ Har blitt testet på Linux (Inkludert på Amazons AWS) Mac og Windows datamaskiner.

*  **Docker** - Vi tilbyr [ ERDDAP™ i en Docker-beholder](https://hub.docker.com/r/erddap/erddap) 
IOOS tilbyr nå [Hurtigstartguide for ERDDAP™ I en Docker Container](https://ioos.github.io/erddap-gold-standard/index.html) ..
Det er standarden ERDDAP™ installasjon, i en Docker beholder.
Gjennom Docker Composite tilbyr vi enkle måter å konfigurere ssl og overvåking på, lese mer ut [Docker-dokumentasjon](https://github.com/ERDDAP/erddap/blob/main/DOCKER.md) ..
Hvis du allerede bruker Docker, vil du sannsynligvis foretrekke Docker versjonen.
Hvis du ønsker å kjøre på skytjenester vil du sannsynligvis foretrekke Docker-versjonen.
*  **Amazon** - Hvis du installerer ERDDAP™ på en Amazon Web Services EC2-instans, se dette [Amazon Web Services Oversikt](/docs/server-admin/additional-information#amazon) Først.
*  **Linux og Macs** -- ERDDAP™ Fungerer bra på Linux og Mac datamaskiner. Se instruksjonene nedenfor.
*  **Vinduer** Windows er bra for testing ERDDAP™ og til personlig bruk (Se instruksjonene nedenfor) ,
Men vi anbefaler ikke å bruke det til offentlig ERDDAP™ Utdelinger. Kjøring ERDDAP™ på Windows kan ha problemer:
særlig, ERDDAP™ kan være i stand til å slette og/eller omdøpe filer raskt. Dette skyldes sannsynligvis antivirusprogramvare.
   (For eksempel fra McAfee og Norton) som kontrollerer filene for virus. Hvis du løper inn i dette problemet
(som kan ses av feilmeldinger i [log.txt](/docs/server-admin/additional-information#log) fil som
"Ukan ikke slette ..."), endre innstillingene til antivirusprogramvaren kan delvis lindre problemet. Eller vurdere å bruke en Linux eller Mac-server i stedet.

 **Standarden ERDDAP™ installasjonsanvisninger for Linux, Macs og Windows-datamaskiner er:** 

0. Sørg for at alle avhengigheter er installert. På ikke-Windows maskiner (Linux og Mac) Du trenger csh.

##  Java  {#java} 

1.  [For ERDDAP™ v2.29.0+, sett opp Java 25.](#java) 
Av sikkerhetsgrunner er det nesten alltid best å bruke den nyeste versjonen av Java 25.
Last ned og installer den nyeste versjonen av
    [Adoptiums OpenJDK (Temurin) 25 (LTS) ](https://adoptium.net/temurin/releases/?version=25) ..
For å verifisere installasjonen, kjør `/javaJreBinDirectory/java -versjon` For eksempel
    `/usr/lokal/jdk-25.0.1+8/jre/bin/java -version` ..

    ERDDAP™ Arbeid med Java fra andre kilder, men vi anbefaler Adoptium fordi det er det viktigste, samfunnsstøttede,
gratis (som i øl og tale) versjon av Java 25 som tilbyr langvarig støtte (gratis oppgraderinger i mange år gjennom den første utgivelsen) ..
Av sikkerhetsgrunner, vennligst oppdater din ERDDAP versjon av Java periodisk som nye versjoner av Java 25 blir tilgjengelig fra Adoptium.

    ERDDAP™ har blitt testet og brukt mye med 25, ikke andre versjoner. Av ulike grunner prøver vi ikke med eller støtter andre versjoner av Java ..
     
## Tomcat{#tomcat} 

2.  [Sett opp](#tomcat)   [Tomcat](https://tomcat.apache.org) Tomcat er den mest brukte Java applikasjonsserver,
som er Java programvare som står mellom operativsystemets nettverkstjenester og Java serverprogramvare som ERDDAP™ ..
Det er gratis og åpen kilde programvare (FOSS) ..

Du kan bruke en annen Java Applikasjonsserver (f.eks. Jetty) Men vi tester bare med og støtter Tomcat.

   * Last ned Tomcat og pakke det ut på serveren eller PCen.
Av sikkerhetsgrunner er det nesten alltid best å bruke den nyeste versjonen av Tomcat 10 (Utgave 9 og nedenfor er ikke akseptable) 
som er designet for å jobbe med Java 25 eller nyere. Nedenfor vil Tomcat-katalogen bli kalt `tomcat` ..

Varsel&#33;    Hvis du allerede har en Tomcat som kjører noe annet webprogram (Spesielt tredder) Vi anbefaler at du installerer ERDDAP™ i
      [en andre Tomcat](/docs/server-admin/additional-information#second-tomcat) fordi ERDDAP™ trenger forskjellige Tomcat-innstillinger
og bør ikke trenge å kjempe med andre programmer for minne.

     * på Linux [Last ned "Kore" "tartar .gz " Tomcat distribusjon](https://tomcat.apache.org/download-10.cgi) og pakke den ut.
Vi anbefaler å pakke det i `/usr/lokal` ..
     * På en Mac er Tomcat sannsynligvis allerede installert i `/Library/Tomcat` , men bør oppdatere det til den nyeste versjonen av Tomcat 10.
Hvis du laster det ned, [Last ned "Kore" "tartar .gz " Tomcat distribusjon](https://tomcat.apache.org/download-10.cgi) og pakke den i `/Library/Tomcat` ..
     * På Windows kan du [Last ned  "Kore" "zip" Tomcat-distribusjonen](https://tomcat.apache.org/download-10.cgi) 
        (som ikke forstyrrer Windows-registeret og som du kontrollerer fra en DOS-kommandolinje) og pakke den i en passende katalog.
        (For utvikling bruker vi distribution Core" "zip"-distribusjonen. Vi lager en `/programmer` Katalog og pakke den der.) 
Eller du kan laste ned Windows Core" "64-bits Windows zip"-distribusjonen, som inneholder flere funksjoner.
Hvis distribusjonen er en Windows-installerer, vil den sannsynligvis legge Tomcat i for eksempel, `/Program Filer/apache-tomcat-10.0.23` ..
             
### server.xml{#serverxml} 

*  [server.xml](#serverxml) - I `Tomcat/conf/server.xml` fil, det er to endringer du bør gjøre til hver av de to ` <Connector> ` tagger
   (En for `&lt;Connector port="8080"` og én til `&lt;Conector port="8443"` ) ..
   1.  (Anbefalt) Øke `tilkobling Tidsavbrudd` parameterverdi, kanskje til 300000 (millisekunder, som er 5 minutter) ..
   2.  (Anbefalt) Legg til en ny parameter: `AvslappetQueryChars="[] | "` . Dette er valgfritt og litt mindre trygt,
men fjerner behovet for brukerne til prosentkode disse tegnene når de oppstår i parametrene til en brukers forespørsel URL.
             
### content.xml{#contentxml} 

* context.xml -- Resources Cache - I `Tomcat/conf/context.xml` rett før ` </Context> ` Tagge, endre ressurstaggen
   (Legg til det hvis det ikke allerede er der) å angi parameteren cacheMaxSize til 80000:
  ```
  <Resources cachingAllowed="true" cacheMaxSize="80000" />
  ```
Dette unngår mange advarsler i catalina.out som alle starter med
  ```
  WARNING [main] org.apache.catalina.webresources.Cache.getResource Unable to add the resource at [/WEB-INF/classes/...]
  ```
         
### Apache Tidsavbrudd{#apache-timeout} 

* På Linux-datamaskiner, endre innstillingene for tidsavbrudd for Apache slik at tidskrævende brukerforespørsler ikke tidsavbrudd
   (med det som ofte vises som en "Proxy" eller "Bad Gateway" feil) . Som rotbrukere:
  * Endre Apache ` http d.conf` fil (Vanligvis i `/etc/ http d/conf/` ) :)
    * Endre eksisterende ` <Timeout> ` innstilling (eller legge til en på slutten av filen) til 3600 (sekunder) I stedet for standard 60 eller 120 sekunder.
    * Endre eksisterende ` <ProxyTimeout> ` innstilling (eller legge til en på slutten av filen) til 3600 (sekunder) I stedet for standard 60 eller 120 sekunder.
  * Start Apache på nytt: `/usr/sbin/apachectl -k graceful`   (Men noen ganger er det i en annen katalog) ..

### Sikkerhet{#security} 
         
* Sikkerhetsanbefaling: Se [disse instruksjonene](https://tomcat.apache.org/tomcat-10.0-doc/security-howto.html) å øke sikkerheten til
Tomcat-installasjonen, spesielt for offentlige servere.
         
* For offentlig ERDDAP™ installasjoner på Linux og Macs, er det best å sette opp Tomcat (programmet) som tilhører brukeren `tomcat` 
   (en separat bruker med begrenset tillatelse og som [har ikke passord](https://unix.stackexchange.com/questions/56765/creating-an-user-without-a-password) ) ..
Slik kan bare superbrukeren bytte til å fungere som bruker `tomcat` . Dette gjør det umulig for hackere å logge inn på serveren din som bruker `tomcat` ..
Og i alle fall bør du gjøre det slik at `tomcat` brukeren har svært begrensede tillatelser på serverens filsystem (lese+write+e executive privilegier
For `apache-tomcat` katalogtre og ` <bigParentDirectory> ` og skrivebare privilegier for mapper med data som ERDDAP™ trenger tilgang til).
  * Du kan opprette `tomcat` brukerkonto (som ikke har passord) Ved å bruke kommandoen:
    ```
    sudo useradd tomcat -s /bin/bash -p '*'
    ```
  * Du kan bytte til å jobbe som bruker `tomcat` ved å bruke kommandoen
    ```
    sudo su - tomcat
    ```
     (Det vil be deg om superbrukarpassord for tillatelse til å gjøre dette.) 
    * Du kan slutte å jobbe som brukertomcat ved å bruke kommandoen
    ```
    exit
    ````
    * Gjør det meste av resten av Tomcat og ERDDAP™ installasjonsanvisninger som bruker `tomcat` . Senere, kjøre `startup.sh` og `Shutdown.sh` skript som bruker `tomcat` 
slik at Tomcat har tillatelse til å skrive til sine loggfiler.
    * Etter å ha pakket ut Tomcat, fra foreldre til `apache-tomcat` mappe:
      * Endre eierskapet til Apache-tomcat katalogtre til tomcat bruker.
        ```
        chown -R tomcat apache-tomcat-10.0.23
        ```
         (men erstatte det faktiske navnet på tomcat-katalogen din) ..
      * Endregroupgruppen" for å være tomcat, ditt brukernavn eller navnet på en liten gruppe som inkluderer tomcat og alle administratorer av Tomcat/ ERDDAP :)
        ```
        chgrp -R yourUserName apache-tomcat-10.0.23
        ```
      * Endre tillatelser slik at Tomcat og gruppen har lest, skrevet, utført privilegier:
        ```
        chmod -R ug+rwx apache-tomcat-10.0.23
        ```
      * Fjern andres tillatelser til å lese, skrive eller utføre:
        ```
        chmod -R o-rwx apache-tomcat-10.0.23
        ```
Dette er viktig, fordi det hindrer andre brukere i å lese eventuelt sensitiv informasjon i ERDDAP™ installasjonsfiler.

### Minne{#memory} 

Sett Tomcats miljøvariabler

* På Linux og Macs:
Opprett en fil `tomcat/bin/setenv.sh`   (eller i Red Hat Enterprise Linux \\[ RHEL \\] , rediger `~tomcat/conf/tomcat10.conf` ) For å sette Tomcats miljøvariabler.
Denne filen vil bli brukt av `tomcat/bin/startup.sh` og `Shutdown.sh` . Filen bør inneholde noe som:
  ```
  export JAVA_HOME=/usr/local/jdk-25.0.1+8
  export JAVA_OPTS='-server -Djava.awt.headless=true -Xmx1500M -Xms1500M'
  export TOMCAT_HOME=/usr/local/apache-tomcat-10.0.23
  export CATALINA_HOME=/usr/local/apache-tomcat-10.0.23
  ```
   (men erstatte mappenavn fra datamaskinen) ..
   (Hvis du tidligere har satt `JRE HOME` Du kan fjerne det.) 
På Macs trenger du sannsynligvis ikke å sette `JAVA HOME` ..

* På Windows:
Opprett en fil `nomcat\bin\\setenv.bat` For å sette Tomcats miljøvariabler.
Denne filen vil bli brukt av `Tomcat\bin\\startup.bat` og ` shutdown.bat ` ..
Filen skal inneholde noe som:
  ```
  SET "JAVA_HOME=\\someDirectory\\jdk-25.0.1+8"
  SET "JAVA_OPTS=-server -Xmx1500M -Xms1500M"
  SET "TOMCAT_HOME=\\Program Files\\apache-tomcat-10.0.23"
  SET "CATALINA_HOME=\\Program Files\\apache-tomcat-10.0.23"
  ```
   (men erstatte mappenavn fra datamaskinen) ..
Hvis dette bare er for lokal testing, fjern "-server".
   (Hvis du tidligere har satt `JRE HOME` Du kan fjerne det.) 

Den `-Xmx` og `-Xms` minneinnstillinger er viktige fordi ERDDAP™ fungerer bedre med mer minne.
Alltid satt `-Xms` til samme verdi som `-Xmx` ..

* For 32 bit operativsystemer og 32 bit Java :)
64 bit Java Er mye bedre enn 32 bit Java men 32 bit Java Fungerer så lenge serveren ikke er opptatt.
Jo mer fysisk minne i serveren jo bedre: 4+ GB er virkelig bra, 2 GB er ok, mindre anbefales ikke.
Med 32 bit Java , selv med rikelig fysisk minne, Tomcat og Java vil ikke løpe hvis du prøver å sette `-Xmx` Mer enn 1500 m (1200M på noen datamaskiner) ..
Hvis serveren din har mindre enn 2GB minne, redusere `-Xmx` verdi (i 'M'egabytes) 1/2 av datamaskinens fysiske minne.

* For 64 bit operativsystemer og 64 bit Java :)
64 bit Java Det vil bare fungere på et 64-biters operativsystem.
  * Med Java 8 du må legge til `-d64` til Tomcat `CATALINA OPTS` parameter i `Setenv.bat` ..
  * Med Java 21 du velger 64 bit Java Når du laster ned en versjon av Java merket "64 bit".

Med 64 bit Java Tomcat og Java Kan bruke svært høy `-Xmx` og `-Xms` innstillinger. Jo mer fysisk minne på serveren jo bedre.
Som et simplistisk forslag: vi anbefaler at du setter `-Xmx` og `-Xms` til (i 'M'egabytes) til 1/2 (eller mindre) av datamaskinens fysiske minne.
Du kan se om Tomcat, Java , og ERDDAP™ er faktisk kjører i 64-bits modus ved å søke etter - bit, - i ERDDAP Daglig rapport e-post
eller i `bigParentDirectory/logs/ [log.txt](/docs/server-admin/additional-information#log) ` fil ( `bigParentDirectory` er spesifisert i [config.xml](#setupxml) ) ..

#### Garbage Samling{#garbage-collection} 

* I ERDDAP™ 's [log.txt](/docs/server-admin/additional-information#log) fil, vil du se mange "GC (Tildelingsfeil) " Meldinger.
Dette er vanligvis ikke et problem. Det er et hyppig budskap fra en normalt drift Java å si at det nettopp fullførte et mindre søppel
samling fordi det gikk tom for rom i Eden (delen av Java haug for svært unge objekter) Vanligvis viser meldingen deg
   `minnebruk før-&gt;minnebruk` Hvis disse to tallene er tett sammen, betyr det at søppelsamlingen ikke var produktiv.
Budskapet er bare et tegn på problemer hvis det er svært hyppig (hvert sekund) ikke produktive, og tallene er store og ikke voksende,
som sammen indikerer at Java trenger mer hukommelse, sliter med å frigjøre minne, og kan ikke frigjøre minne.
Dette kan skje under en stressende tid, så gå bort. Men hvis det fortsetter, er det et tegn på problemer.
* Hvis du ser `java.lang.OutOfMemoryError` i ERDDAP™ 's [log.txt](/docs/server-admin/additional-information#log) fil,
se [OutOfMemory feil](/docs/server-admin/additional-information#outofmemoryerror) For tips om hvordan å diagnostisere og løse problemene.
         
### Tillatelser{#permissions} 

*  [På Linux og Macs endrer du tillatelsene](#permissions) av alle `*.sh` filer i `tomkat/bin/` å være kjørbar av eieren:
  ```
  chmod +x *.sh
  ```

### Skrifter{#fonts} 

*  [Skrifter for bilder:](#fonts) Vi foretrekker sterkt det frie [DejaVu skrifttyper](https://dejavu-fonts.github.io/) til den andre Java Skrifter.
Bruk av disse skriftene er sterkt anbefalt, men ikke nødvendig.

Hvis du velger å ikke bruke DejaVu-fontene, må du endre fontFamily-innstillingen i setup.xml til ` <fontFamily> SansSerif </fontFamily> ` ,
som er tilgjengelig med alle Java Distribusjoner. Hvis du setter ` <fontFamily> ` navn på en skrift som ikke er tilgjengelig, ERDDAP™ vil ikke laste
og vil skrive ut en liste over tilgjengelige skrifttyper i `log.txt` fil. Du må bruke en av disse skriftene.

Hvis du velger å bruke DejaVu skrifttyper, må du sørge for at ` <fontFamily> ` innstilling i setup.xml er ` <fontFamily> DejaVu Sans </fontFamily> ` ..

Hvis du vil installere DejaVu-skriftene, vennligst last ned [DejaVuFonts .zip ](/DejaVuFonts.zip)   (5 522 795 bytes, MD(95)33E1E61FAB06A547851ED308B4FFEF42) 
og fjern fontfilene til en midlertidig mappe.

  * På Linux:
    * For Linux Adoptium Java Fordelinger, se [disse instruksjonene](https://blog.adoptopenjdk.net/2021/01/prerequisites-for-font-support-in-adoptopenjdk/) ..
    * Med andre Java Fordelinger: Som `tomcat` bruker, kopiere skriftfilene til `$JAVA HOME/lib/fonts` så Java finner skriftene.
Husk: hvis/når du senere oppgraderer til en nyere versjon av Java Du må installere disse skriftene på nytt.
  * På Macs: For hver skrifttypefil, dobbeltklikk på den og klikk deretter Installer Font.
  * På Windows 7 og 10: i Windows Explorer velger du alle skriftfilene. Høyreklikk. Klikk på Installer.
             
### Test Tomcat{#test-tomcat} 

* Test din Tomcat installasjon.
  * Linux:
    * Som bruker "tomcat", kjører `tomcat/bin/startup.sh` ..
    * Vis din URL + ":8080/" i nettleseren din (f.eks. [ http://coastwatch.pfeg.noaa.gov:8080/ ](http://coastwatch.pfeg.noaa.gov:8080/) ) ..
  * Mac (kjøre tomcat som systemadministrator bruker) :)
    * Kjør `tomcat/bin/startup.sh` ..
    * Vis din URL + ":8080/" i nettleseren din (f.eks. [ http://coastwatch.pfeg.noaa.gov:8080/ ](http://coastwatch.pfeg.noaa.gov:8080/) ) ..
Merk at Tomcat som standard er kun tilgjengelig av deg. Det er ikke offentlig tilgjengelig.
  * Windows localhost:
    * Høyreklikk på Tomcat-ikonet i systembrettet, og velg " Start tjeneste".
    * Vis [ http://127.0.0.1:8080/ ](http://127.0.0.1:8080/) Eller kanskje [ http://localhost:8080/ ](http://localhost:8080/) I nettleseren din. Merk at Tomcat som standard er kun tilgjengelig av deg. Det er ikke offentlig tilgjengelig.

Du bør se Tomcat-Congratulations - siden.

Hvis det er problemer, se Tomcat-loggfilen på `Tomcat/logs/catalina.out` ..

### Problemer med Tomcat installasjon?{#troubles-with-the-tomcat-installation} 

* På Linux og Mac, hvis du ikke kan nå Tomcat eller ERDDAP™   (Eller kanskje kan du ikke nå dem fra en datamaskin utenfor brannmuren din) ,
du kan teste om Tomcat lytter til port 8080, ved å skrive (som rot) på en kommandolinje på serveren:

  ```
  netstat -tuplen | grep 8080
  ```

Dette bør returnere én linje med noe som:

  ```
  tcp 0 0 :::8080 :::* LISTEN ## ##### ####/java
  ```

   (hvor `#` er noe digitalt) som indikerer at `Java` prosess (Sannsynligvis Tomcat) Lytter på havnen "8080" for "tcp" trafikk.
Hvis ingen linjer ble returnert, hvis linjen returnerte er betydelig forskjellig, eller hvis to eller flere linjer ble returnert, kan det være et problem med portinnstillingene.

* Se Tomcat-loggfilen `Tomcat/logs/catalina.out` . Tomcat problemer og noen ERDDAP™ oppstartsproblemer er nesten alltid angitt der.
Dette er vanlig når du først setter opp ERDDAP™ ..

* Se [Tomcat](https://tomcat.apache.org/) nettside eller søk på nettet etter hjelp, men vennligst gi oss beskjed om problemene du hadde og løsningene du fant.

* Se vår [Seksjon om å få ekstra støtte](/docs/intro#support) ..
             
###  ERDDAP™ Innhold{#erddap-content} 
3.   [Sett opp `tomcat/innhold/erddap` konfigurasjonsfiler.](#erddap-content) 
På Linux, Mac og Windows, last ned [erddapContent .zip ](https://github.com/ERDDAP/erddapContent/releases/download/content1.0.1/erddapContent.zip) 
og zip det inn i `tomcat` mappe, opprette `tomcat/innhold/erddap` ..

Versjon 1.0.1, 20683 bytes, MD(2005)98a8099e7e674da59fe35e9c96efa7b5, datert 2025-06-02  

#### Andre kataloger{#other-directory} 

For Red Hat Enterprise Linux (RHEL) eller for andre situasjoner der du ikke har lov til å endre Tomcat-katalogen eller hvor du vil / trenger
å sette ERDDAP™ innholdskatalog på et annet sted av en annen grunn (Hvis du for eksempel bruker Jetty i stedet for Tomcat) ,
unzip `erddapContent .zip ` i ønsket katalog (som bare `tomcat` brukeren har tilgang) og satt ` erddapContentDirectory ` system eiendom
 (f.eks. ` erddapContentDirectory  =~tomcat/content/erddap ` ) så ERDDAP™ finner denne nye innholdskatalogen.

### config.xml{#setupxml} 

*  [Les kommentarene i `tomcat/innhold/erddap/setup.xml` ](#setupxml) Gjør de etterspurte endringene. config.xml er filen med alle innstillingene som angir hvordan din ERDDAP™ Opptrer.

For det første oppsettet må du i det minste endre disse innstillingene:
      *  ` <bigParentDirectory> ` 
      *  ` <emailEverythingTo> ` 
      *  ` <baseUrl> ` 
      *  ` <email...> ` innstillinger
      *  ` <admin...> ` innstillinger
      *  ` <baseHttpsUrl> `   (Når du setter opp https ) 

Når du oppretter bigParentDirectory, fra forelderkatalogen til bigParentDirectory:

    * Gjøre `tomcat` bruker eieren av `bigParentDirectory` :)
      ```
      chown -R tomcat bigParentDirectory
      ```
    * Endregroupgruppen" for å være tomcat, ditt brukernavn eller navnet på en liten gruppe som inkluderer tomcat og alle administratorer av Tomcat/ ERDDAP :)
      ```
      chgrp -R yourUserName bigParentDirectory
      ```
    * Endre tillatelser slik at Tomcat og gruppen har lest, skrevet, utført privilegier:
      ```
      chmod -R ug+rwx bigParentDirectory
      ```
    * Fjern andres tillatelser til å lese, skrive eller utføre. Dette er viktig for å hindre å lese mulig sensitiv informasjon
i ERDDAP™ Logge filer og filer med informasjon om private datasett.
      ```
      chmod -R o-rwx bigParentDirectory
      ```

### Miljøvariabler{#environment-variables} 

Begynner med ERDDAP™ v2.13, ERDDAP™ administratorer kan overstyre alle verdier i config.xml ved å angi en miljøvariabel
navngitt ` ERDDAP Verdinavn` Før du kjører ERDDAP™ . For eksempel bruk ` ERDDAP BaseUrl` Overstyrer ` <baseUrl> ` Værdi.
Dette kan være praktisk ved utplassering ERDDAP™ med en beholder som Docker, som du kan sette standardinnstillinger i setup.xml
og deretter gi spesielle innstillinger via miljøvariabler. Hvis du gir hemmelig informasjon til ERDDAP™ gjennom denne metoden,
Sørg for å kontrollere at informasjonen vil forbli hemmelig. ERDDAP™ Leser bare miljøvariabler en gang per oppstart,
i første sekund av oppstart, så en måte å bruke dette på er: sett miljøvariabler, start ERDDAP ,
Vent til ERDDAP™ er i gang, og deretter uroe miljøvariabler.

###  datasets.xml  {#datasetsxml} 

* Les kommentarene i [ **Arbeid med datasets.xml Fil** ](/docs/server-admin/datasets) . Senere, etter du får ERDDAP™ kjører
For første gang (vanligvis med bare standard datasett) , vil du endre XML i `tomcat/innhold/erddap/ datasets.xml ` 
for å angi alle datasettene du vil ha ERDDAP™ å tjene. Det er her du vil tilbringe mesteparten av din tid
mens du konfigurerer ERDDAP™ og senere mens du vedlikeholder din ERDDAP™ ..

Du kan se et eksempel [ datasets.xml på GitHub](https://github.com/ERDDAP/erddap/blob/main/development/jetty/config/datasets.xml) ..
     
*  (Ulikt) Nå eller (Litt mer sannsynlig) i fremtiden, hvis du vil endre Erddaps CSS-fil, kopier
   `tomcat/innhold/erddap/bilder/erddapStart2.css` til `tomcat/innhold/erddap/bilder/erddap2.css` og deretter gjøre endringer i det.
Endringer i `erddap2.css` Bare tre i kraft når ERDDAP™ omstartes og krever ofte også at brukeren fjerner nettleserens cachede filer.
     
 ERDDAP™ vil ikke fungere riktig hvis config.xml eller datasets.xml filen er ikke en velformet XML-fil. Når du har redigert disse filene,
det er en god ide å bekrefte at resultatet er velformet XML ved å lime XML-teksten inn i en XML-sjekker som [xmlvalidering](https://www.xmlvalidation.com/) ..
     
### Installer erddap.war-filen{#install-the-erddapwar-file} 

4. På Linux, Mac og Windows   Last ned [Erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) inn i `tomcat/webapps` :)

Versjon 2.31.5, 722.299.032 bytes, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, datert 2026-12-18 

.war-filen er stor fordi den inneholder høy oppløsning kystlinje, grense og høydedata som trengs for å opprette kart.

Tidligere versjoner er tilgjengelige på [GitHub Utgivelser siden](https://github.com/ERDDAP/erddap/releases) ..

### Konfigurer proxy (bruksspesifikk)  {#proxy} 

 ERDDAP™ er vanligvis plassert bak en webserver omvendt proxy for å tillate det å betjenes på standard HTTP-porter (80 og 443) ..
SSL/TLS-avslutting er ofte hevet på webserverens proxylag. Spesifikasjonene avhenger av kravene til hver utplassering.

#### Apache{#apache} 

1. Sørg for at `mod proxy` og `mod proxy  http ` er lastet:

```
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
```

2. Endre eksisterende ` <VirtualHost> ` Merke (Hvis det finnes en) , eller legg til en på slutten av filen:
```
<VirtualHost *:80>
   ServerName YourDomain.org
   ProxyRequests Off
   ProxyPreserveHost On
   ProxyPass /erddap http://localhost:8080/erddap
   ProxyPassReverse /erddap http://localhost:8080/erddap
</VirtualHost>
```

Hvis ERDDAP™ er på andre veier enn `/erddap` , også satt `X-videreført-prefix` overskrift til
banesegment  før  `/erddap` Denne innstillingen vil være egnet for en ERDDAP™ servert på
 `/subpath/erddap` :)

```
RequestHeader set X-Forwarded-Prefix /subpath
```

3. Start Apache på nytt: `/usr/sbin/apachectl -k graceful`   (Men noen ganger er det i en annen katalog) ..
         
#### NGINX{#nginx} 

I konfigurasjonsfilen for nginx angir du disse overskriftene:
```
proxy_set_header Host              $http_host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header REMOTE_ADDR       $remote_addr;
proxy_set_header HTTP_CLIENT_IP    $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

Hvis ERDDAP™ er på andre veier enn `/erddap` , også satt `X-videreført-prefix` overskrift til
banesegment  før  `/erddap` Denne innstillingen vil være egnet for en ERDDAP™ servert på
 `/subpath/erddap` :)

```
proxy_set_header X-Forwarded-Prefix /subpath
```


For å få NGINX og ERDDAP™ Jobber riktig med https , må du sette følgende snutt i Tomcat serveren.xml ` <Host> ` blokk:
```
<Valve className="org.apache.catalina.valves.RemoteIpValve"
  remoteIpHeader="X-Forwarded-For"
  protocolHeader="X-Forwarded-Proto"
  protocolHeaderHttpsValue="https" />
```
     
### Start Tomcat{#start-tomcat} 

*  (Jeg anbefaler ikke å bruke Tomcat Web Application Manager. Hvis du ikke helt avslutter og starter Tomcat, vil du tidligere eller senere ha problemer med minneproblemene i PermGen.) 
*  (I Linux eller Mac OS, hvis du har opprettet en spesiell bruker å kjøre Tomcat, for eksempel tomcat, huske å gjøre følgende trinn som den brukeren.) 
* Hvis Tomcat allerede kjører, steng Tomcat med (i Linux eller Mac OS)   `tomcat/bin/shutdown.sh` 
eller (i Windows)   `tomcat-bin shutdown.bat ` 

På Linux, bruk `ps-ef | grep tomcat` Før og etter `Shutdown.sh` For å sikre at tomcat prosessen har stoppet.
Prosessen bør listes før avslutningen og til slutt ikke oppført etter avslutningen.
Det kan ta et minutt eller to for ERDDAP™ å stenge helt. Vær tålmodig. Eller hvis det ser ut som det ikke vil stoppe på egen hånd, bruk:
   `kill -9 <processID> ` 
* Start Tomcat med (i Linux eller Mac OS)   `tomcat/bin/startup.sh` eller (i Windows)   `Tomcat\bin\\startup.bat` 

## Er ERDDAP™ Løper?{#is-erddap-running} 

Bruk en nettleser til å prøve å vise http://www.YourServer.org/erddap/status.html.
 
 ERDDAP™ starter uten datasett. Datasett lastes i en bakgrunnstråd og blir dermed tilgjengelige én for én.

### Feilsøking{#troubleshooting} 

* Når en forespørsel fra en bruker kommer inn, går det til Apache (på Linux og Mac OS datamaskiner) Så Tomcat, så ERDDAP™ ..
* Du kan se hva som kommer til Apache (relaterte feil) i Apache loggfiler.
*    [Du](/docs/server-admin/additional-information#tomcat-logs) Se hva som kommer til Tomcat (relaterte feil) 
i Tomcat loggfiler ( `Tomcat/logs/catalina.out` og andre filer i denne katalogen) ..
*    [Du](/docs/server-admin/additional-information#log) kan se hva som kommer til ERDDAP , diagnostiske meldinger fra ERDDAP ,
og feilmeldinger fra ERDDAP i ERDDAP™   ` <bigParentDirectory> /logg/log.txt` fil.
* Tomcat starter ikke ERDDAP™ til Tomcat får en forespørsel ERDDAP™ . Så du kan se i Tomcat loggfiler hvis det
Startet ERDDAP™ eller hvis det er en feilmelding knyttet til dette forsøket.
* Når ERDDAP™ Begynner å omdøpe det gamle ERDDAP™ log.txt-fil ( `loggArchivedAt <CurrentTime> .txt` ) og oppretter en ny log.txt-fil.
Hvis `log.txt` Filen er gammel, det er et tegn på at ERDDAP™ Har ikke nylig startet på nytt. ERDDAP™ skriver logginformasjon til en buffer
og bare skriver bufferen til loggfilen periodisk, men du kan tvinge ERDDAP™ å skrive bufferen til loggfilen ved å besøke
     ` /erddap/status.html ` ..

### Problemer: Gamle versjon av Java  {#trouble-old-version-of-java} 

Hvis du bruker en versjon av Java Det er for gammelt til ERDDAP , ERDDAP™ vil ikke kjøre, og du vil se en feilmelding i Tomcats loggfil som

```
Exception in thread "main" java.lang.UnsupportedClassVersionError:
_some/class/name_: Unsupported major.minor version _someNumber_
```

Løsningen er å oppdatere den siste versjonen av Java Pass på at Tomcat bruker det.

### Problem: Treg oppstart første gang{#trouble-slow-startup-first-time} 

Tomcat må gjøre mye arbeid første gang en søknad som ERDDAP™ er i gang; spesielt må den pakke ut `Erddap.war` fil
 (som er som en .zip fil) . På noen servere, det første forsøket på å vise ERDDAP™ boder (30 sekunder?) til dette arbeidet er ferdig.
På andre servere vil det første forsøket mislykkes umiddelbart. Men hvis du venter 30 sekunder og prøver igjen, vil det lykkes hvis ERDDAP™ ble installert riktig.

Det er ingen løsning på dette. Slik fungerer Tomcat. Men det skjer bare første gang etter at du har installert en ny versjon av ERDDAP™ ..

## Slå av og på nytt{#shut-down-and-restart} 

I fremtiden, å stenge ned (og omstart)   ERDDAP™ Se [Hvordan slå ned og starte Tomcat på nytt og ERDDAP ](/docs/server-admin/additional-information#shut-down-and-restart) ..

## Problemer?{#trouble} 

Problemer med å installere Tomcat eller ERDDAP™ Se vår [Seksjon om å få ekstra støtte](/docs/intro#support) ..

## E-postvarsel om nye versjoner av ERDDAP  {#email-notification-of-new-versions-of-erddap} 

Hvis du vil motta en e-post når en ny versjon av ERDDAP™ er tilgjengelig eller annen viktig ERDDAP™ kunngjøringer,
Du kan bli med i ERDDAP™ annonseringsliste [her](https://groups.google.com/g/erddap-announce) . Denne listen i gjennomsnitt omtrent én e-post hver tredje måned.

## Tilpass{#customize} 

*  [Tilpass din ERDDAP™ å markere organisasjonen din (ikke NOAA   ERD ) ..](#customize) 
* Endre banneren som vises øverst på alle ERDDAP™ .html sider ved å redigere ` <startBodyHtml5> ` Tagge i din ` datasets.xml ` fil.
(Hvis det ikke er én, kopier standard fra ERDDAP™ 's `tomcat/webapps/erddap/WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml` fil
i ` datasets.xml ` og rediger det.) For eksempel kan du:
  * Bruk et annet bilde (Det vil si organisasjonens logo) ..
  * Endre bakgrunnsfarge.
  * Endre " ERDDAP™ " til " YourOrganization  ERDDAP™ "
  * Endre " lettere tilgang til vitenskapelige data" til " lettere tilgang til  YourOrganization s data".
  * Endre "Brought til deg ved" lenker til å være koblinger til organisasjonen din og finansieringskildene.
* Endre informasjonen til venstre på startsiden ved å redigere ` <theShortDescriptionHtml> ` Tagge i din ` datasets.xml ` fil.
(Hvis det ikke er én, kopier standard fra ERDDAP™ 's `tomcat/webapps/erddap/WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml` fil
i ` datasets.xml ` og rediger det.) For eksempel kan du:
  * Beskriv hva din organisasjon og/eller gruppe gjør.
  * Beskriv hvilken type data dette ERDDAP™ Det har det.
  * Hvis du vil endre ikonet som vises på nettleserfanene, legg organisasjonens favicon.ico i `tomcat/innhold/erddap/bilder/` ..
Se https://en.wikipedia.org/wiki/Favicon.
 
