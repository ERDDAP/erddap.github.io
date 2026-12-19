---
sidebar_position: 1
---

# Installér
Sådan laver du den indledende opsætning af ERDDAP™ på din server

 ERDDAP™ kan køre på enhver server, der understøtter Java og Tomcat (og andre programservere som Jetty, men vi støtter dem ikke) .
 ERDDAP™ er blevet testet på Linux (herunder på Amazon 's AWS) Mac, og Windows-computere.

*  **Docker** -- Vi leverer [ ERDDAP™ i en Docker container](https://hub.docker.com/r/erddap/erddap) 
og IOOS tilbyder nu en [Hurtigstartvejledning til ERDDAP™ i en Docker Container](https://ioos.github.io/erddap-gold-standard/index.html) .
Det er standarden. ERDDAP™ installation, i en Docker container.
Gennem Docker Compose tilbyder vi nemme måder at oprette ssl og overvågning, læse mere i [Dokumentation af læger](https://github.com/ERDDAP/erddap/blob/main/DOCKER.md) .
Hvis du allerede bruger Docker, vil du sandsynligvis foretrække den Docker version.
Hvis du er på udkig efter at køre på cloud-tjenester, vil du sandsynligvis foretrække den Docker-version.
*  **Amazon** -- Hvis du installerer ERDDAP™ på en Amazon Web Services EC2 instans, se dette [Amazon Web Services Oversigt](/docs/server-admin/additional-information#amazon) Først.
*  **Linux og Macs** -- ERDDAP™ fungerer godt på Linux og Mac computere. Se vejledningen nedenfor.
*  **Vinduer** -- Windows er fint til test ERDDAP™ og til personlig brug (se instruktionerne nedenfor) ,
men vi anbefaler ikke at bruge det til offentligheden ERDDAP™ deployeringer. Kører ERDDAP™ på Windows kan have problemer:
navnlig ERDDAP™ kan være ude af stand til at slette og / eller omdøbe filer hurtigt. Dette skyldes sandsynligvis antivirus software
   (F.eks. fra McAfee og Norton) som kontrollerer filerne for virus. Hvis du løber ind i dette problem
(som kan ses af fejlmeddelelser i [log.txt](/docs/server-admin/additional-information#log) fil som
"Kan ikke slette"...), ændre antivirus-software indstillinger kan delvist afhjælpe problemet. Eller overveje at bruge en Linux eller Mac server i stedet.

 **Standard ERDDAP™ installationsinstruktioner til Linux, Macs og Windows-computere er:** 

0. Sørg for, at eventuelle afhængigheder er installeret. På ikke-Windows-maskiner (Linux og Mac) Du har brug for Csh.

##  Java  {#java} 

1.  [For ERDDAP™ v2.29.0 +, oprettet Java 25.](#java) 
Af sikkerhedsgrunde er det næsten altid bedst at bruge den nyeste version af Java 25.
Download og installer den nyeste version af
    [Adoptiums OpenJDK (Temurin) 25 (LTS) ](https://adoptium.net/temurin/releases/?version=25) .
For at verificere installationen, køre `/ javaJreBinDirectory / java - version` f.eks.
    `/ usr / local / jdk- 25.0.1 + 8 / jre / bin / java - version` .

    ERDDAP™ arbejder med Java fra andre kilder, men vi anbefaler Adoptium, fordi det er den vigtigste, communitysunderstøttet,
fri (som i øl og tale) version af Java 25 der tilbyder langsigtet støtte (gratis opgraderinger i mange år tidligere den oprindelige udgivelse) .
Af sikkerhedsgrunde bedes du opdatere din ERDDAP 's version af Java regelmæssigt som nye versioner af Java 25 få adgang fra Adoptium.

    ERDDAP™ er blevet testet og anvendt i udstrakt grad med 25, ikke andre versioner. Af forskellige grunde, vi ikke teste med eller støtte andre versioner af Java .
     
## Tomcat{#tomcat} 

2.  [Opsætning](#tomcat)   [Tomcat](https://tomcat.apache.org) Tomcat er den mest udbredte Java programserver
som er Java software, der står mellem operativsystemets netværkstjenester og Java server software som ERDDAP™ .
Det er fri og åben kilde software (FOSS) .

Du kan bruge en anden Java Programserver (F.eks. Jetty) Men vi tester kun med og støtter Tomcat.

   * Download Tomcat og pak det ud på din server eller PC.
Af sikkerhedsgrunde er det næsten altid bedst at bruge den nyeste version af Tomcat 10 (version 9 og derunder er ikke acceptable) 
som er konstrueret til at arbejde med Java 25 eller nyere. Nedenfor vil Tomcat mappen blive omtalt som `tomcat` .

Advarsel&#33; Selv om du allerede har en Tomcat kører nogle anden web ansøgning (Især trekanter) , anbefaler vi at du installerer ERDDAP™ til
      [en anden Tomcat](/docs/server-admin/additional-information#second-tomcat) , fordi ERDDAP™ har brug for forskellige Tomcat indstillinger
og burde ikke skulle kæmpe med andre applikationer til hukommelse.

     * På Linux, [download "Core" tjære .gz "Tomcat distribution](https://tomcat.apache.org/download-10.cgi) Og pakke ud.
Vi anbefaler at pakke det ud i `/ usr / local` .
     * På en Mac, Tomcat er sandsynligvis allerede installeret i `/ Bibliotek / Tomcat` , men bør opdatere det til den nyeste version af Tomcat 10.
Hvis du downloader det, [download "Core" tjære .gz "Tomcat distribution](https://tomcat.apache.org/download-10.cgi) og pak det ind `/ Bibliotek / Tomcat` .
     * På Windows, kan du [download "Core" "zip" Tomcat distribution](https://tomcat.apache.org/download-10.cgi) 
        (som ikke roder med Windows registreringsdatabasen, og som du styrer fra en DOS kommandolinje) og pakke det ud i en passende mappe.
        (Til udvikling, bruger vi "Core" "zip" distribution. Vi laver en `/ programmer` mappe og pakke det ud der.) 
Eller du kan downloade "Core" "64-bit Windows zip" distribution, som indeholder flere funktioner.
Hvis distributionen er en Windows installer, vil det sandsynligvis sætte Tomcat i, for eksempel, `/ Programfiler / apache- tomcat- 10. 0. 23` .
             
### server.xml{#serverxml} 

*  [server.xml](#serverxml) - I `tomcat / conf / server.xml` fil, der er to ændringer, som du skal gøre til hver af de to ` <Connector> ` mærker
   (1 til `&lt; Connector port = "8080"` og en for `&lt; Conector port = "8443"` ) .
   1.  (Anbefalet) Forøg `forbindelse Tidsudløb` Parameterværdi, måske til 300000 (millisekunder, som er 5 minutter) .
   2.  (Anbefalet) Tilføj en ny parameter: `relakedQueryChars = "[] | "` Dette er valgfrit og lidt mindre sikkert
men fjerner behovet for brugerne til at indkode disse tegn, når de forekommer i parametrene for en brugers anmodning URL.
             
### contect.xml{#contentxml} 

* contekt.xml -- Resources Cache - In `tomcat / conf / concect.xml` , lige før ` </Context> ` tag, ændre Resources tag
   (eller tilføje det, hvis det ikke allerede er der) for at indstille CacheMaxSize-parameteren til 80000:
  ```
  <Resources cachingAllowed="true" cacheMaxSize="80000" />
  ```
Dette undgår mange advarsler i catalina.out, at alle starter med
  ```
  WARNING [main] org.apache.catalina.webresources.Cache.getResource Unable to add the resource at [/WEB-INF/classes/...]
  ```
         
### Apache Timeout{#apache-timeout} 

* På Linux-computere, ændre Apache timeout indstillinger, så tidskrævende brugeranmodninger ikke timeout
   (med hvad der ofte vises som en "Proxy" eller "Bad Gateway" fejl) Som root-bruger:
  * Ændr apacherne ` http d.conf` fil (er `/ etc / http d / conf /` ) :
    * Ændr eksisterende ` <Timeout> ` indstilling (eller tilføje en i slutningen af filen) til 3600 (sekunder) , i stedet for standard 60 eller 120 sekunder.
    * Ændr eksisterende ` <ProxyTimeout> ` indstilling (eller tilføje en i slutningen af filen) til 3600 (sekunder) , i stedet for standard 60 eller 120 sekunder.
  * Genstart apache: `/ usr / sbin / apachectl -k yndefuld`   (men nogle gange er det i en anden mappe) .

### Sikkerhed{#security} 
         
* Sikkerhedsanbefaling: se [disse instruktioner](https://tomcat.apache.org/tomcat-10.0-doc/security-howto.html) at øge sikkerheden af
din Tomcat installation, især for offentlige servere.
         
* Til offentligheden ERDDAP™ installationer på Linux og Macs, er det bedst at oprette Tomcat (programmet) som tilhører brugeren `tomcat` 
   (en separat bruger med begrænsede tilladelser, og som [har ingen adgangskode](https://unix.stackexchange.com/questions/56765/creating-an-user-without-a-password) ) .
Således kan kun super-brugeren skifte til at fungere som bruger `tomcat` Dette gør det umuligt for hackere at logge ind på din server som bruger `tomcat` .
Og under alle omstændigheder bør du gøre det, så `tomcat` bruger har meget begrænsede tilladelser på serverens filsystem (read + write + execution privilegier
for `apache- tomcat` mappetræ og ` <bigParentDirectory> ` og read- only privilegier for mapper med data, der ERDDAP™ ).
  * Du kan oprette `tomcat` brugerkonto (som ikke har nogen adgangskode) ved at bruge kommandoen:
    ```
    sudo useradd tomcat -s /bin/bash -p '*'
    ```
  * Du kan skifte til at arbejde som bruger `tomcat` ved at bruge kommandoen
    ```
    sudo su - tomcat
    ```
     (Det vil bede dig om superuser password for tilladelse til at gøre dette.) 
    * Du kan stoppe med at arbejde som bruger tomcat ved hjælp af kommandoen
    ```
    exit
    ````
    * Gør det meste af resten af Tomcat og ERDDAP™ opsætningsinstruktioner som bruger `tomcat` Senere, køre `startup.sh` og `nedluknings.sh` scripts som bruger `tomcat` 
så Tomcat har tilladelse til at skrive til sine logfiler.
    * Efter udpakning Tomcat, fra forælderen af `apache- tomcat` mappe:
      * Skift ejerskab af apache- tomcat mappe træ til tomcat bruger.
        ```
        chown -R tomcat apache-tomcat-10.0.23
        ```
         (men erstatte det faktiske navn på din tomcat mappe) .
      * Ændre "gruppe" at være tomcat, dit brugernavn, eller navnet på en lille gruppe, der omfatter tomcat og alle administratorer af Tomcat / ERDDAP :
        ```
        chgrp -R yourUserName apache-tomcat-10.0.23
        ```
      * Ændre tilladelser, så tomcat og gruppen har læst, skrive, udføre privilegier:
        ```
        chmod -R ug+rwx apache-tomcat-10.0.23
        ```
      * Fjern "anden" brugers tilladelser til at læse, skrive eller udføre:
        ```
        chmod -R o-rwx apache-tomcat-10.0.23
        ```
Dette er vigtigt, fordi det forhindrer andre brugere i at læse muligvis følsomme oplysninger i ERDDAP™ opsætningsfiler.

### Hukommelse{#memory} 

Sæt Tomcats miljøvariabler

* På Linux og Macs:
Opret en fil `tomcat / bin / setenv.sh`   (eller i Red Hat Enterprise Linux \\[ RHEL \\] , rediger `~ tomcat / conf / tomcat10.conf` ) at indstille Tomcats miljøvariabler.
Denne fil vil blive brugt af `tomcat / bin / startup.sh` og `nedluknings.sh` Filen skal indeholde noget i retning af:
  ```
  export JAVA_HOME=/usr/local/jdk-25.0.1+8
  export JAVA_OPTS='-server -Djava.awt.headless=true -Xmx1500M -Xms1500M'
  export TOMCAT_HOME=/usr/local/apache-tomcat-10.0.23
  export CATALINA_HOME=/usr/local/apache-tomcat-10.0.23
  ```
   (men erstatte mappenavne fra din computer) .
   (Hvis du tidligere har indstillet `JRE _ HOME` Du kan fjerne det.) 
På Macs, behøver du nok ikke at sætte `JAVA _ HOME` .

* På Windows:
Opret en fil `tomcat\\ bin\\ setenv.bat` at indstille Tomcats miljøvariabler.
Denne fil vil blive brugt af `tomcat\\ bin\\ startup.bat` og ` shutdown.bat ` .
Filen skal indeholde noget som:
  ```
  SET "JAVA_HOME=\\someDirectory\\jdk-25.0.1+8"
  SET "JAVA_OPTS=-server -Xmx1500M -Xms1500M"
  SET "TOMCAT_HOME=\\Program Files\\apache-tomcat-10.0.23"
  SET "CATALINA_HOME=\\Program Files\\apache-tomcat-10.0.23"
  ```
   (men erstatte mappenavne fra din computer) .
Hvis dette er bare for lokal test, fjerne "-server".
   (Hvis du tidligere har indstillet `JRE _ HOME` Du kan fjerne det.) 

Den `- Xmx` og `- Xms` hukommelse indstillinger er vigtige, fordi ERDDAP™ fungerer bedre med mere hukommelse.
Altid indstillet `- Xms` til samme værdi som `- Xmx` .

* Til 32 bit Operativsystemer og 32 bit Java :
64 bit Java er meget bedre end 32 bit Java , men 32 bit Java vil arbejde, så længe serveren er ikke rigtig travlt.
Jo mere fysisk hukommelse i serveren jo bedre: 4 + GB er virkelig god, 2 GB er okay, mindre anbefales ikke.
Med 32 bit Java , selv med rigelige fysiske hukommelse, Tomcat og Java vil ikke køre hvis du prøver at indstille `- Xmx` meget over 1500M (1200M på nogle computere) .
Hvis din server har mindre end 2GB hukommelse, reducere `- Xmx` værdi (in 'M' egaBytes) til 1 / 2 af computerens fysiske hukommelse.

* For 64 bit Operativsystemer og 64 bit Java :
64 bit Java vil kun arbejde på en 64 bit operativsystem.
  * Med Java 8, du skal tilføje `- d64` til Tomcat `KATALINA _ OPTS` parameter i `setenv.bat` .
  * Med Java 21, du vælger 64 bit Java når du downloader en version af Java Mærket "64 bit".

Med 64 bit Java , Tomcat og Java kan bruge meget høj `- Xmx` og `- Xms` indstillinger. Jo mere fysisk hukommelse i serveren jo bedre.
Som et forenklet forslag: Vi anbefaler, at du sætter `- Xmx` og `- Xms` til (in 'M' egaBytes) til 1 / 2 (eller mindre) af computerens fysiske hukommelse.
Du kan se om Tomcat, Java , og ERDDAP™ kører i 64 bit tilstand ved at søge efter "bit", i ERDDAP 's Daily Report email
eller i `bigParentDirectory / logs / [log.txt](/docs/server-admin/additional-information#log) ` fil ( `Big ParentDirectory` er specificeret i [setup.xml](#setupxml) ) .

#### Affaldsindsamling{#garbage-collection} 

* I ERDDAP™ s [log.txt](/docs/server-admin/additional-information#log) fil, vil du se mange "GC (Tildelingsfejl) "beskeder.
Det er normalt ikke et problem. Det er en hyppig besked fra en normalt fungerende Java at sige, at den lige er færdig med et mindre skrald
samling, fordi det løb tør for plads i Eden (den del af Java bunker til meget unge objekter) Normalt viser beskeden dig
   `memoryUseBefore- &gt; memoryUseAfter` Hvis de to tal er tæt på hinanden, betyder det, at affaldssamlingen ikke var produktiv.
Budskabet er kun et tegn på problemer, hvis det er meget hyppigt (hvert par sekunder) , ikke produktive, og tallene er store og ikke vokser,
som tilsammen angiver Java har brug for mere hukommelse, kæmper for at frigøre hukommelse, og er ude af stand til at frigøre hukommelse.
Dette kan ske i en stressende tid, så gå væk. Men hvis det fortsætter, er det et tegn på problemer.
* Hvis du ser `java.lang.OutOfMemoryError` s ERDDAP™ s [log.txt](/docs/server-admin/additional-information#log) fil
Se [OutOfMemoryError](/docs/server-admin/additional-information#outofmemoryerror) for tips til hvordan man diagnosticerer og løser problemerne.
         
### Tilladelser{#permissions} 

*  [På Linux og Macs, ændre tilladelser](#permissions) af alle `* .sh` filer i `tomcat / bin /` skal kunne udføres af ejeren:
  ```
  chmod +x *.sh
  ```

### Skrifttyper{#fonts} 

*  [Skrifttyper til billeder:](#fonts) Vi foretrækker det frie [DejaVu skrifttyper](https://dejavu-fonts.github.io/) til det andet Java skrifttyper.
Brug af disse skrifttyper anbefales kraftigt, men ikke påkrævet.

Hvis du vælger ikke at bruge DejaVu skrifttyper, skal du ændre fontFamily indstilling i setup.xml til ` <fontFamily> SansSerif </fontFamily> ` ,
som er tilgængelig med alle Java distributioner. Hvis du sætter ` <fontFamily> ` til navnet på en skrifttype, der ikke er tilgængelig ERDDAP™ vil ikke indlæse
og vil udskrive en liste over tilgængelige skrifttyper i `log.txt` fil. Du skal bruge en af disse skrifttyper.

Hvis du vælger at bruge DejaVu skrifttyper, skal du sørge for ` <fontFamily> ` indstilling i setup.xml er ` <fontFamily> DejaVu Sans </fontFamily> ` .

For at installere DejaVu skrifttyper, skal du downloade [DejaVuFonts .zip ](/DejaVuFonts.zip)   (5,522,795 bytes, MD5 = 33E1E61FAB06A547851ED308B4FFEF42) 
og zip skrifttypefilerne ud til en midlertidig mappe.

  * På Linux:
    * For Linux Adoptium Java distributioner, se [disse instruktioner](https://blog.adoptopenjdk.net/2021/01/prerequisites-for-font-support-in-adoptopenjdk/) .
    * Med andet Java distributioner: Som `tomcat` bruger, kopiere skrifttypefiler i `$JAVA _ HOME / lib / fonts` så Java kan finde skrifttyperne.
Husk: hvis / når du senere opgraderer til en nyere version af Java Du skal geninstallere disse skrifttyper.
  * På Macs: for hver skrifttype fil, dobbeltklik på den og klik derefter på Installer skrifttype.
  * På Windows 7 og 10: i Windows Stifinder, skal du vælge alle de skrifttype filer. Højreklik. Klik på Installer.
             
### Test af tomat{#test-tomcat} 

* Test din Tomcat installation.
  * Linux:
    * Som bruger "tomcat", køre `tomcat / bin / startup.sh` .
    * Se din URL + ": 8080 /" i din browser (F.eks. [ http://coastwatch.pfeg.noaa.gov:8080/ ](http://coastwatch.pfeg.noaa.gov:8080/) ) .
  * Mac (køre tomcat som systemadministrator bruger) :
    * Kør `tomcat / bin / startup.sh` .
    * Se din URL + ": 8080 /" i din browser (F.eks. [ http://coastwatch.pfeg.noaa.gov:8080/ ](http://coastwatch.pfeg.noaa.gov:8080/) ) .
Bemærk, at som standard, din Tomcat er kun tilgængelig for dig. Det er ikke offentligt tilgængeligt.
  * Windows localhost:
    * Højreklik på Tomcat ikonet i systembakken, og vælg "Start service".
    * Vis [ http://127.0.0.1:8080/ ](http://127.0.0.1:8080/) , eller måske [ http://localhost:8080/ ](http://localhost:8080/) , i din browser. Bemærk, at som standard, din Tomcat er kun tilgængelig for dig. Det er ikke offentligt tilgængeligt.

Du skulle se Tomcat "Tillykke" siden.

Hvis der er problemer, se Tomcat logfilen på `tomcat / logs / catalina.out` .

### Problemer med Tomcats installation?{#troubles-with-the-tomcat-installation} 

* På Linux og Mac, hvis du ikke kan nå Tomcat eller ERDDAP™   (eller måske kan du bare ikke nå dem fra en computer uden for din firewall) ,
du kan teste hvis Tomcat lytter til port 8080, ved at skrive (som rod) på en kommandolinje på serveren:

  ```
  netstat -tuplen | grep 8080
  ```

Det burde vende tilbage en linje med noget i retning af:

  ```
  tcp 0 0 :::8080 :::* LISTEN ## ##### ####/java
  ```

   (hvor `#` er noget ciffer) , der angiver, at en `java` proces (Formentlig Tomcat) lytter på havnen "8080" for "tcp" trafik.
Hvis ingen linjer blev returneret, hvis linjen returneret er betydeligt anderledes, eller hvis to eller flere linjer blev returneret, så kan der være et problem med portindstillingerne.

* Se Tomcat logfilen `tomcat / logs / catalina.out` . Tomcat problemer og nogle ERDDAP™ opstart problemer er næsten altid angivet der.
Dette er almindeligt, når du er første opsætning ERDDAP™ .

* Se [Tomcat](https://tomcat.apache.org/) hjemmeside eller søge på nettet efter hjælp, men lad os vide de problemer, du havde, og de løsninger, du fandt.

* Se vores [sektion om at få yderligere støtte](/docs/intro#support) .
             
###  ERDDAP™ Indhold{#erddap-content} 
3.   [Sæt `tomcat / content / erddap` konfigurationsfiler.](#erddap-content) 
På Linux, Mac og Windows, download [erddapContent .zip ](https://github.com/ERDDAP/erddapContent/releases/download/content1.0.1/erddapContent.zip) 
og zip det ind i `tomcat` mappe, oprettelse `tomcat / content / erddap` .

_ _ Version 1.0.1, 20683 bytes, MD5 = 98a8099e7e674da59fe35e9c96efa7b5, dateret 2025- 06- 02 _ _

#### Andet register{#other-directory} 

For Red Hat Enterprise Linux (RHEL) eller til andre situationer, hvor du ikke har tilladelse til at ændre Tomcat-mappen, eller hvor du ønsker / har brug for
at sætte ERDDAP™ indholdsmappe i et andet sted af en anden grund (For eksempel, hvis du bruger Jetty i stedet for Tomcat) ,
unzip `erddapContent .zip ` ind i den ønskede mappe (For hvilke kun `tomcat` brugeren har adgang) og sæt ` erddapContentDirectory ` systemegenskaber
 (F.eks. ` erddapContentDirectory  =~tomcat/content/erddap ` ) så ERDDAP™ kan finde denne nye indholdsmappe.

### setup.xml{#setupxml} 

*  [Læs kommentarerne i `tomcat / content / erddap / setup.xml` ](#setupxml) og foretage de ønskede ændringer. setup.xml er filen med alle de indstillinger, der angiver, hvordan din ERDDAP™ Opfør dig ordentligt.

For den indledende indstilling, skal du mindst ændre disse indstillinger:
      *  ` <bigParentDirectory> ` 
      *  ` <emailEverythingTo> ` 
      *  ` <baseUrl> ` 
      *  ` <email...> ` indstillinger
      *  ` <admin...> ` indstillinger
      *  ` <baseHttpsUrl> `   (når du sætter op https ) 

Når du opretter den store ParentDirectory, fra forælder mappe af store ParentDirectory:

    * Lav `tomcat` bruger ejeren af `Big ParentDirectory` :
      ```
      chown -R tomcat bigParentDirectory
      ```
    * Ændre "gruppe" at være tomcat, dit brugernavn, eller navnet på en lille gruppe, der omfatter tomcat og alle administratorer af Tomcat / ERDDAP :
      ```
      chgrp -R yourUserName bigParentDirectory
      ```
    * Ændre tilladelser, så tomcat og gruppen har læst, skrive, udføre privilegier:
      ```
      chmod -R ug+rwx bigParentDirectory
      ```
    * Fjern "andre" brugerens tilladelser til at læse, skrive eller udføre. Dette er vigtigt for at forhindre læsning muligvis følsomme oplysninger
til ERDDAP™ log filer og filer med information om private datasæt.
      ```
      chmod -R o-rwx bigParentDirectory
      ```

### Miljøvariabler{#environment-variables} 

Start med ERDDAP™ v2.13 ERDDAP™ administratorer kan tilsidesætte enhver værdi i setup.xml ved at angive en miljøvariabel
navngivet ` ERDDAP _ valueName` før kørsel ERDDAP™ For eksempel, brug ` ERDDAP _ baseUrl` tilsidesætter ` <baseUrl> ` værdi.
Dette kan være praktisk, når du installerer ERDDAP™ med en beholder som Docker, som du kan sætte standard indstillinger i setup.xml
og derefter levere særlige indstillinger via miljøvariabler. Hvis du leverer hemmelige oplysninger til ERDDAP™ efter denne metode
Sørg for at kontrollere, at oplysningerne forbliver hemmelige. ERDDAP™ læser kun miljøvariabler én gang pr. opstart,
i første sekund af opstart, så en måde at bruge dette er: indstille miljøvariabler, starte ERDDAP ,
Vent til ERDDAP™ startes, og derefter frakobles miljøvariablerne.

###  datasets.xml  {#datasetsxml} 

* Læs kommentarerne i [ **Arbejde med datasets.xml Fil** ](/docs/server-admin/datasets) Senere, efter du får ERDDAP™ kører
for første gang (normalt med bare standard datasæt) , vil du ændre XML i `tomcat / content / erddap / datasets.xml ` 
at angive alle de datasæt, du ønsker din ERDDAP™ at tjene. Det er her, du vil tilbringe størstedelen af din tid
under opsætning ERDDAP™ og senere, mens du vedligeholder din ERDDAP™ .

Du kan se et eksempel [ datasets.xml om GitHub](https://github.com/ERDDAP/erddap/blob/main/development/jetty/config/datasets.xml) .
     
*  (Usandsynligt) Nu eller (lidt mere sandsynligt) i fremtiden, hvis du ønsker at ændre erddaps CSS-fil, kopiere
   `tomcat / content / erddap / images / erddapStart2.css` til `tomcat / content / erddap / images / erddap2.css` og derefter foretage ændringer i det.
Ændringer til `erddap2.css` træder kun i kraft, når ERDDAP™ er genstartet og ofte også kræver, at brugeren til at rydde browserens cache filer.
     
 ERDDAP™ virker ikke korrekt, hvis setup.xml eller datasets.xml filen er ikke en velformet XML-fil. Så, når du har redigeret disse filer,
det er en god idé at kontrollere, at resultatet er velformet XML ved at indsætte XML tekst i en XML-checker som [xmlvalidation](https://www.xmlvalidation.com/) .
     
### Installér erddap.war-filen{#install-the-erddapwar-file} 

4. På Linux, Mac og Windows, _ _ download [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) Jeg vil gerne have, at du kommer ind. `tomcat / webapps` :

_ _ Version 2.31.5, 720,290,032 bytes, SHA256 = a4b70f8084ac099d2b0fa4bacb9ccef28b21d35af8495b60075981adffbd2af4, dateret 2026- 12- 18 _ _ _

Den .war fil er stor, fordi det indeholder høj opløsning kystlinje, grænse, og elevation data er nødvendige for at skabe kort.

Tidligere versioner er tilgængelige på [GitHub Udgivelser side](https://github.com/ERDDAP/erddap/releases) .

### Indstil proxy (implementeringsspecifik)  {#proxy} 

 ERDDAP™ er typisk indsat bag en webserver reverse proxy for at gøre det muligt at blive serveret på standard HTTP-porte (80 og 443) .
SSL / TLS afslutning er ofte hængt på webserverens proxylag så godt. Specifikationerne afhænger af kravene til hver deployering.

#### Apache{#apache} 

1. Sørg for, at `mod _ proxy` og `mod _ proxy _ http ` er indlæst:

```
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
```

2. Ændr eksisterende ` <VirtualHost> ` tag (hvis der er en) , eller tilføje en i slutningen af filen:
```
<VirtualHost *:80>
   ServerName YourDomain.org
   ProxyRequests Off
   ProxyPreserveHost On
   ProxyPass /erddap http://localhost:8080/erddap
   ProxyPassReverse /erddap http://localhost:8080/erddap
</VirtualHost>
```

Hvis ERDDAP™ er serveret på en anden sti end `/ erddap` , også sætte `X-Forwarded-Prefix` overskrift til
sti segment _ før _ `/ erddap` Denne indstilling ville være passende for en ERDDAP™ forkyndt for
 `/ subpath / erddap` :

```
RequestHeader set X-Forwarded-Prefix /subpath
```

3. Så genstart Apache: `/ usr / sbin / apachectl -k yndefuld`   (men nogle gange er det i en anden mappe) .
         
#### NGINX{#nginx} 

I nginx config fil, indstille disse overskrifter:
```
proxy_set_header Host              $http_host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header REMOTE_ADDR       $remote_addr;
proxy_set_header HTTP_CLIENT_IP    $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

Hvis ERDDAP™ er serveret på en anden sti end `/ erddap` , også sætte `X-Forwarded-Prefix` overskrift til
sti segment _ før _ `/ erddap` Denne indstilling ville være passende for en ERDDAP™ forkyndt for
 `/ subpath / erddap` :

```
proxy_set_header X-Forwarded-Prefix /subpath
```


For at få NGINX og ERDDAP™ arbejde korrekt med https , Du er nødt til at sætte følgende snuppet inde i Tomcat server.xml ` <Host> ` blok:
```
<Valve className="org.apache.catalina.valves.RemoteIpValve"
  remoteIpHeader="X-Forwarded-For"
  protocolHeader="X-Forwarded-Proto"
  protocolHeaderHttpsValue="https" />
```
     
### Start tomcat{#start-tomcat} 

*  (Jeg anbefaler ikke at bruge Tomcat Web Application Manager. Hvis du ikke helt nedlukning og opstart Tomcat, før eller senere vil du have PermGen hukommelse problemer.) 
*  (I Linux eller Mac OS, hvis du har oprettet en særlig bruger til at køre Tomcat, fx tomcat, huske at gøre følgende trin som denne bruger.) 
* Hvis Tomcat er allerede kører, lukke ned Tomcat med (i Linux eller Mac OS)   `tomcat / bin / shortdown.sh` 
eller (i Windows)   `tomcat\\ bin\\ shutdown.bat ` 

Brug på Linux `p-ef | grøn tomat` før og efter `nedluknings.sh` at sikre, at tomcat processen er stoppet.
Processen skal angives før nedlukning og i sidste ende ikke anført efter nedlukning.
Det kan tage et minut eller to for ERDDAP™ At lukke ned. Vær tålmodig. Eller hvis det ser ud, som om det ikke stopper alene, så brug:
   `kill -9 <processID> ` 
* Start Tomcat med (i Linux eller Mac OS)   `tomcat / bin / startup.sh` eller (i Windows)   `tomcat\\ bin\\ startup.bat` 

## Er ERDDAP™ Løb?{#is-erddap-running} 

Brug en browser til at prøve at se http://www.YourServer.org/erddap/status.html.
 
 ERDDAP™ starter op uden nogen datasæt indlæst. Datasættene er indlæst i en baggrundstråd og bliver således tilgængelige en-by-one.

### Fejlfinding{#troubleshooting} 

* Når en anmodning fra en bruger kommer ind, det går til Apache (på Linux og Mac OS-computere) , så Tomcat, så ERDDAP™ .
* Du kan se, hvad der kommer til apache (og tilhørende fejl) i Apache logfilerne.
*    [Dig](/docs/server-admin/additional-information#tomcat-logs) kan se, hvad der kommer til Tomcat (og tilhørende fejl) 
i Tomcat logfiler ( `tomcat / logs / catalina.out` og andre filer i denne mappe) .
*    [Dig](/docs/server-admin/additional-information#log) kan se hvad der kommer til ERDDAP , diagnostiske meddelelser fra ERDDAP ,
og fejlmeddelelser fra ERDDAP , i ERDDAP™   ` <bigParentDirectory> / logs / log.txt` fil.
* Tomcat starter ikke ERDDAP™ indtil Tomcat får en anmodning om ERDDAP™ Så du kan se i Tomcat logfiler, hvis det
startet ERDDAP™ eller hvis der er en fejlmeddelelse relateret til dette forsøg.
* Hvornår ERDDAP™ starter op, det omdøber den gamle ERDDAP™ log.txt-fil ( `logArchivedat <CurrentTime> .txt` ) og opretter en ny log.txt fil.
Så hvis `log.txt` fil er gammel, det er et tegn på, at ERDDAP™ er ikke for nylig genstartet. ERDDAP™ skriver log info til en buffer
og kun skriver buffer til logfilen regelmæssigt, men du kan tvinge ERDDAP™ at skrive bufferen til logfilen ved at besøge
     ` /erddap/status.html ` .

### Problemer: Gamle version af Java  {#trouble-old-version-of-java} 

Hvis du bruger en version af Java der er for gammel til ERDDAP , ERDDAP™ vil ikke køre, og du vil se en fejlmeddelelse i Tomcats logfil som

```
Exception in thread "main" java.lang.UnsupportedClassVersionError:
_some/class/name_: Unsupported major.minor version _someNumber_
```

Løsningen er at opdatere til den seneste version af Java Og sørg for, at Tomcat bruger den.

### Problemer: langsom start første gang{#trouble-slow-startup-first-time} 

Tomcat skal gøre en masse arbejde første gang en ansøgning som ERDDAP™ er startet; især skal det udpakke `erddap.war` fil
 (hvilket er som en .zip fil) På nogle servere, det første forsøg på at se ERDDAP™ Boder (30 sekunder?) indtil arbejdet er færdigt.
På andre servere vil det første forsøg mislykkes med det samme. Men hvis du venter 30 sekunder og prøve igen, vil det lykkes, hvis ERDDAP™ blev installeret korrekt.

Der er ingen løsning. Sådan fungerer Tomcat. Men det sker kun første gang efter du installerer en ny version af ERDDAP™ .

## Luk ned og genstart{#shut-down-and-restart} 

I fremtiden, at lukke ned (og genstart)   ERDDAP™ , se [Sådan lukker ned og genstarte Tomcat og ERDDAP ](/docs/server-admin/additional-information#shut-down-and-restart) .

## Problemer?{#trouble} 

Problemer med at installere Tomcat eller ERDDAP™ Kan du se vores [sektion om at få yderligere støtte](/docs/intro#support) .

## E-mail meddelelse om nye versioner af ERDDAP  {#email-notification-of-new-versions-of-erddap} 

Hvis du ønsker at modtage en e-mail, når en ny version af ERDDAP™ er tilgængelig eller andre vigtige ERDDAP™ meddelelser
du kan deltage i ERDDAP™ Meddelelsesliste [her](https://groups.google.com/g/erddap-announce) Denne liste gennemsnit omkring en e-mail hver tredje måned.

## Tilpas{#customize} 

*  [Tilpas din ERDDAP™ at fremhæve din organisation (ikke NOAA   ERD ) .](#customize) 
* Skift banner, der vises øverst på alle ERDDAP™ html sider ved at redigere ` <startBodyHtml5> ` tag i din ` datasets.xml ` fil.
(Hvis der ikke er en, kopiere standarden fra ERDDAP™ s `tomcat / webapps / erddap / WEB- INF / classes / gov / noaa / pfel / erddap / util / messages.xml` fil
til ` datasets.xml ` og redigere det.) For eksempel kan du:
  * Brug et andet billede (Dvs. din organisations logo) .
  * Ændr baggrundsfarven.
  * Ændr " ERDDAP™ "to" _ YourOrganisation _ 's ERDDAP™ "
  * Skift "Nemmere adgang til videnskabelige data" til "Nemmere adgang til _ YourOrganization _ s data".
  * Ændre "Bragt til dig af" links til at være links til din organisation og finansiering kilder.
* Ændre oplysningerne på venstre side af hjemmesiden ved at redigere ` <theShortDescriptionHtml> ` tag i din ` datasets.xml ` fil.
(Hvis der ikke er en, kopiere standarden fra ERDDAP™ s `tomcat / webapps / erddap / WEB- INF / classes / gov / noaa / pfel / erddap / util / messages.xml` fil
til ` datasets.xml ` og redigere det.) For eksempel kan du:
  * Beskriv, hvad din organisation og / eller gruppe gør.
  * Beskriv hvilken slags data dette ERDDAP™ Har.
  * For at ændre ikonet, der vises på browserfaneblade, sætte din organisations facicon.ico i `tomcat / indhold / erddap / billeder /` .
Se https://en.wikipedia.org/wiki/Favicon.
 
