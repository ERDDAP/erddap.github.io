---
sidebar_position: 2
---
# Päivitä
Miten tehdä päivitys olemassa olevasta ERDDAP™ Palvelimen

## Muutokset{#changes} 
1. Tee listatut muutokset [Muutokset](/changes) jaksossa "Asiat ERDDAP™ Hallintovirkamiesten täytyy tietää ja tehdä" kaikkien ERDDAP™ versioita, koska versio käytät.
     
##  Java  {#java} 
2. Jos olet päivittämässä ERDDAP™ versio 2.18 tai alla, sinun täytyy vaihtaa Java 25 (tai uudempi) ja siihen liittyvä Tomcat 10. Katso ERDDAP™ asennusohjeet [ Java ](/docs/server-admin/deploy-install#java) sekä [Tomcat](/docs/server-admin/deploy-install#tomcat) Sinun täytyy myös kopioida oman _tomcat_/content/erddap vanhasta Tomcat-installaatiosta uuteen Tomcat-installaatioosi.

## Lataa{#download} 
3. Lataa [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)  `tomcat/webaps` .
     (versio 2.31.5, 720,290,032 tavua, SHA256=a4b70f8084ac099d2b0fa4baccb9ccef28b21dd35af8495b6075981adffbd2af4, päivätty 2026-12-18) 
     
## viestit.xml{#messagesxml} 
4. 
    * Yleinen: Jos olet päivittämässä ERDDAP™ versio 1.46 (tai yli) ja käytät vain standardiviestejä, uusia standardiviestejä.xml asennetaan automaattisesti (joukossa . luokan tiedostoja kautta erddap.war) .
         
    * Harvinainen: ERDDAP™ versio 1.44 (tai alla) ,
Sinun täytyy poistaa vanhat viestit.xml-tiedosto:
         _tomcat_/content/erddap /viestit.xml .
Uudet vakioviestit.xml asennetaan automaattisesti (joukossa . luokan tiedostoja kautta erddap.war) .
         
    * Harvinainen: Jos teet aina muutoksia standardiviestejä.xml-tiedosto (käytössä) ,
sinun täytyy tehdä nämä muutokset uusiin viesteihin.xml tiedosto (joka on
WEB-INF/luokat/gov/noaa/pfel/erddap/util/messages.xml erddap.warin jälkeen Tomcat puristaa.
         
    * Harvinainen: Jos ylläpitää mukautettuja viestejä.xml tiedosto _tomcat_/content/erddap /
Sinun täytyy selvittää. (diff:n kautta) mitä muutoksia on tehty oletusviesteihin.xml (jotka ovat uudessa erddap.war
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml) ja muokata mukautettuja viestejä.xml tiedosto vastaavasti.
         
## Asenna{#install} 
5. Asenna uusi ERDDAP™ Tomcatissa:
Älä käytä Tomcat Manageria. Ennemmin tai myöhemmin on PermGen muistiongelmia. On parempi sulkea ja käynnistää Tomcat.
\\* Korvaa alla olevat viittaukset  tomcat -hakemistoon tietokoneellasi.
     
### Linux ja Macs{#linux-and-macs} 
1. Sammuta Tomcat: Käytä komentoriviltä:  tomcat /bin/shutdown.sh
Ja käytä ps-ef | grep tomcat, jotta nähdään, onko prosessi pysäytetty. (Siihen voi mennä hetki.) 
2. Poista puristettu ERDDAP™ asennus: In  tomcat /webaps, use
rm-rf erddap
3. Poista vanha erddap.war-tiedosto: In  tomcat /webaps, käytä rm erddap.war
4. Kopioi uusi erddap.war-tiedosto tilapäisestä kansiosta  tomcat /webappsiin
5. Käynnistä Tomcat ja ERDDAP : use  tomcat /bin/startup.sh
6. Näytä ERDDAP™ selaimessasi tarkistaaksesi, että uudelleenkäynnistys onnistui.
     (Usein sinun täytyy yrittää muutaman kerran ja odota hetki ennen kuin näet ERDDAP™ .)   
             
### Ikkunat{#windows} 
1. Sammuta Tomcat: Käytä komentoriviltä:  tomcat \\bin\\\ shutdown.bat 
2. Poista puristettu ERDDAP™ asennus: In  tomcat /webaps, use
del/S/Q erddap
3. Poista vanha erddap.war-tiedosto: In  tomcat \\webapps, use del erddap.war
4. Kopioi uusi erddap.war-tiedosto tilapäisestä kansiosta  tomcat \\webappsiin
5. Käynnistä Tomcat ja ERDDAP Käytä  tomcat \\bin\\startup.bat
6. Näytä ERDDAP™ selaimessasi tarkistaaksesi, että uudelleenkäynnistys onnistui.
     (Usein sinun täytyy yrittää muutaman kerran ja odota hetki ennen kuin näet ERDDAP™ .) 

Päivitysongelmat ERDDAP Näettekö meidät? [jakso lisätuen saamisesta](/docs/intro#support) .
