---
sidebar_position: 2
---
# Opdatering
Hvordan man laver en opdatering af en eksisterende ERDDAP™ på din server

## Ændringer{#changes} 
1. Gør de ændringer, der er angivet i [Ændringer](/changes) i afsnittet "Ting ERDDAP™ Administratorer har brug for at vide og gøre "for alle ERDDAP™ versioner siden den version, du brugte.
     
##  Java  {#java} 
2. Hvis du opgraderer fra ERDDAP™ version 2.18 eller nedenfor, skal du skifte til Java 25 (eller nyere) og den beslægtede Tomcat 10. Se den almindelige ERDDAP™ monteringsvejledning for [ Java ](/docs/server-admin/deploy-install#java) og [Tomcat](/docs/server-admin/deploy-install#tomcat) Du bliver også nødt til at kopiere din _tomcat_/content/erddap mappe fra din gamle Tomcat installation til din nye Tomcat installation.

## Download{#download} 
3. Download [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) Jeg vil gerne have, at du kommer ind. `tomcat / webapps` .
     (version 2.31.5, 720,290,032 bytes, SHA256 = a4b70f8084ac099d2b0fa4bacb9ccef28b21d35af8495b6075981adffbd2af4, dateret 2026- 12- 18) 
     
## messages.xml{#messagesxml} 
4. 
    * Almindelig: Hvis du opgraderer fra ERDDAP™ version 1.46 (eller derover) og du bare bruge standardmeddelelser, vil den nye standard messages.xml blive installeret automatisk (blandt .class filer via erddap.war) .
         
    * Sjælden: Hvis du opgraderer fra ERDDAP™ version 1.44 (eller derunder) ,
du SKAL slette den gamle messages.xml fil:
         _tomcat_/content/erddap / messages.xml.
Den nye standard messages.xml vil blive installeret automatisk (blandt .class filer via erddap.war) .
         
    * Sjælden: Hvis du altid foretager ændringer i standardfilen messages.xml (på plads) ,
du skal foretage disse ændringer i den nye messages.xml fil (som er
WEB- INF / classes / gov / noaa / pfel / erddap / util / messages.xml efter erddap.war nedbrydes af Tomcat).
         
    * Sjælden: Hvis du vedligeholder en brugerdefineret messages.xml fil i _tomcat_/content/erddap /,
Du er nødt til at finde ud af (via diff) hvilke ændringer der er foretaget til standard messages.xml (som er i den nye erddap.war som
WEB- INF / classes / gov / noaa / pfel / erddap / util / messages.xml) og ændre din brugerdefinerede messages.xml-fil i overensstemmelse hermed.
         
## Installér{#install} 
5. Installér den nye ERDDAP™ i Tomcat:
Brug ikke Tomcat Manager. Før eller siden vil der være problemer med PermGen hukommelse. Det er bedre at lukke og starte Tomcat.
\\ * Erstat referencer til _ tomcat _ nedenfor med den faktiske Tomcat mappe på din computer.
     
### Linux og Macs{#linux-and-macs} 
1. Nedlukning Tomcat: Fra en kommandolinje, brug: _ tomcat _ / bin / nedluknings.sh
Og brug ps-ef | grep tomcat at se, om / når processen er blevet stoppet. (Det kan tage et minut eller to.) 
2. Fjern det dekomprimerede ERDDAP™ installation: I _ tomcat _ / webapps, brug
rm - rf erddap
3. Slet den gamle erddap.war fil: In _ tomcat _ / webapps, brug rm erddap.war
4. Kopiér den nye erddap.war fil fra den midlertidige mappe til _ tomcat _ / webapps
5. Genstart Tomcat og ERDDAP : use _ tomcat _ / bin / startup.sh
6. Vis ERDDAP™ i din browser for at kontrollere, at genstart lykkedes.
     (Ofte er du nødt til at prøve et par gange og vente et minut, før du ser ERDDAP™ .)   
             
### Vinduer{#windows} 
1. Luk Tomcat ned: Fra en kommandolinje, brug: _ tomcat _\\ bin\\ shutdown.bat 
2. Fjern det dekomprimerede ERDDAP™ installation: I _ tomcat _ / webapps, brug
del / S / Q erddap
3. Slet den gamle erddap.war fil: In _ tomcat _\\ webapps, brug del erddap.war
4. Kopiér den nye erddap.war fil fra den midlertidige mappe til _ tomcat _\\ webapps
5. Genstart Tomcat og ERDDAP : use _ tomcat _\\ bin\\ startup.bat
6. Vis ERDDAP™ i din browser for at kontrollere, at genstart lykkedes.
     (Ofte er du nødt til at prøve et par gange og vente et minut, før du ser ERDDAP™ .) 

Problemer med opdatering ERDDAP Kan du se vores [sektion om at få yderligere støtte](/docs/intro#support) .
