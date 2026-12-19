---
sidebar_position: 2
---
# Bijwerken
Hoe een Update van een Bestaande ERDDAP™ op uw server

## Wijzigingen{#changes} 
1. Maak de wijzigingen vermeld in [Wijzigingen](/changes) in de rubriek "Dingen" ERDDAP™ Beheerders moeten weten en doen" voor alle van de ERDDAP™ versies sinds de versie die u gebruikte.
     
##  Java  {#java} 
2. Als u upgraden van ERDDAP™ versie 2.18 of hieronder, u moet overschakelen naar Java 25 (of nieuwer) en de bijbehorende Tomcat 10. Zie de reguliere ERDDAP™ installatie-instructies voor [ Java ](/docs/server-admin/deploy-install#java) en [Tomcat](/docs/server-admin/deploy-install#tomcat) . U zult ook uw _tomcat_/content/erddap directory van je oude Tomcat installatie naar je nieuwe Tomcat installatie.

## Downloaden{#download} 
3. Downloaden [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) Naar binnen `tomcat/webapps` .
     (versie 2.31,5, 720,290,032 bytes, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, gedateerd 2026-12-18) 
     
## messages.xml{#messagesxml} 
4. 
    * Vaak: Als u upgraden van ERDDAP™ versie 1.46 (of hoger) en je gebruikt gewoon de standaard berichten, de nieuwe standaard berichten.xml zal automatisch worden geïnstalleerd (onder de .class bestanden via erddap.war) .
         
    * Zelden: Als u upgrade van ERDDAP™ versie 1.44 (of lager) ,
U MOET het oude messages.xml bestand verwijderen:
         _tomcat_/content/erddap /messages.xml .
De nieuwe standaard messages.xml wordt automatisch geïnstalleerd (onder de .class bestanden via erddap.war) .
         
    * Zelden: Als u altijd wijzigingen aanbrengt in het standaard messages.xml bestand (Plaats) ,
je moet deze wijzigingen aan te brengen in het nieuwe messages.xml bestand (dat is
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml na erddap.war wordt gedecomprimeerd door Tomcat).
         
    * Zelden: Als u een aangepaste berichten.xml bestand in _tomcat_/content/erddap /,
Je moet het uitzoeken. (via diff) welke wijzigingen zijn aangebracht in de standaard messages.xml (die in de nieuwe erddap.war staan als
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml) en wijzig uw aangepaste berichten.xml bestand dienovereenkomstig.
         
## Installeren{#install} 
5. Installeer de nieuwe ERDDAP™ in Tomcat:
\\* Gebruik Tomcat Manager niet. Vroeg of laat zullen er PermGen geheugenproblemen zijn. Het is beter om echt afsluiten en opstarten Tomcat.
\\* Vervang verwijzingen naar  tomcat  hieronder met de werkelijke Tomcat directory op uw computer.
     
### Linux en Macs{#linux-and-macs} 
1. Tomcat afsluiten: Gebruik vanaf een opdrachtregel:  tomcat /bin/shutdown.sh
En gebruik ps -ef | grep Tomcat om te zien of/wanneer het proces is gestopt. (Het kan even duren.) 
2. Verwijder de gedecomprimeerde ERDDAP™ installatie: Gebruik in  tomcat /webapps
rm -rf erddap
3. Verwijder het oude erddap.war bestand: Gebruik in  tomcat /webapps rm erddap.war
4. Kopieer het nieuwe erddap.war bestand van de tijdelijke map naar  tomcat /webapps
5. Herstart Tomcat en ERDDAP : gebruik  tomcat /bin/startup.sh
6. Beeld ERDDAP™ in uw browser om te controleren of de herstart geslaagd is.
     (Vaak moet je proberen een paar keer en wacht een minuut voordat je ziet ERDDAP™ .)   
             
### Vensters{#windows} 
1. Tomcat afsluiten: Gebruik vanaf een opdrachtregel:  tomcat \\bin\\ shutdown.bat 
2. Verwijder de gedecomprimeerde ERDDAP™ installatie: Gebruik in  tomcat /webapps
del /S/Q erddap
3. Verwijder het oude erddap.war bestand: Gebruik in  tomcat \\webapps del erddap.war
4. Kopieer het nieuwe erddap.war bestand van de tijdelijke map naar  tomcat \\webapps
5. Herstart Tomcat en ERDDAP : gebruik  tomcat \\bin\\startup.bat
6. Beeld ERDDAP™ in uw browser om te controleren of de herstart geslaagd is.
     (Vaak moet je proberen een paar keer en wacht een minuut voordat je ziet ERDDAP™ .) 

Problemen met bijwerken ERDDAP ♪ Zie onze [sectie over het krijgen van extra ondersteuning](/docs/intro#support) .
