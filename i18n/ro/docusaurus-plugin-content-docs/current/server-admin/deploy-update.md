---
sidebar_position: 2
---
# Actualizează
Cum se face o actualizare a unei existenţe ERDDAP™ pe serverul dumneavoastră

## Modificări{#changes} 
1. Face modificările enumerate în [Modificări](/changes) în secțiunea intitulată "Lucruri ERDDAP™ Administratorii trebuie să știe și să facă "pentru toate ERDDAP™ versiuni de la versiunea pe care o foloseai.
     
##  Java  {#java} 
2. Dacă sunteți actualizarea de la ERDDAP™ versiunea 2.18 sau mai jos, trebuie să comutați la Java 25 (sau mai nou) şi Tomcat 10. A se vedea regulat ERDDAP™ instrucțiuni de instalare pentru [ Java ](/docs/server-admin/deploy-install#java) şi [Tomcat](/docs/server-admin/deploy-install#tomcat) Va trebui, de asemenea, să copieze dvs. _tomcat_/content/erddap director de la vechea ta instalare Tomcat la noua ta instalare Tomcat.

## Descărcare{#download} 
3. Descărcare [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)   în `Tomcat/Webapps` .
     (Versiunea 2.31.5, 720290,032 bytes, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, datată 2026-12-18) 
     
## message.xml{#messagesxml} 
4. 
    * Frecvente: Dacă sunteți actualizarea de la ERDDAP™ versiunea 1.46 (sau mai sus) și utilizați doar mesajele standard, noile mesaje standard.xml vor fi instalate automat (printre fișierele .class prin erddap.war) .
         
    * Rare: Dacă sunteți upgrade de la ERDDAP™ versiunea 1.44 (sau mai jos) ,
TREBUIE să ștergeți fișierul vechi.xml:
         _tomcat_/content/erddap /mesaje.xml.
Noile mesaje standard.xml vor fi instalate automat (printre fișierele .class prin erddap.war) .
         
    * Rare: Dacă faceţi întotdeauna modificări la fişierul standard.xml (în loc) ,
aveți nevoie pentru a face aceste modificări la noul fișier mesaje.xml (care este
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml after erddap.war is decompressed by Tomcat).
         
    * Rare: Dacă mențineți un mesaj personalizat.xml fișier în _tomcat_/content/erddap /,
Trebuie să-ţi dai seama (prin diff) ce modificări au fost aduse mesajelor implicite.xml (care sunt în noul erddap.war ca
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml) și modificați fișierul dvs. personalizat.xml în consecință.
         
## Instalează{#install} 
5. Instalați noul ERDDAP™ în Tomcat:
Nu folosi Tomcat Manager. Mai devreme sau mai târziu vor exista probleme de memorie PermGen. E mai bine să-l oprim pe Tomcat.
\\* Înlocuiți referințele la  tomcat  de mai jos cu directorul Tomcat real de pe computer.
     
### Linux și Macs{#linux-and-macs} 
1. Închide Tomcat: De la o linie de comandă, utilizați:  tomcat /bin/shutdown.sh
Și de a folosi ps -ef | Grep tomcat pentru a vedea dacă / atunci când procesul a fost oprit. (Poate dura un minut sau două.) 
2. Elimină decomprimatul ERDDAP™ instalare: În  tomcat /webapps, utilizare
rm -rf erddap
3. Ștergeți fișierul vechi erddap.war: În  tomcat /webapps, utilizați rm erddap.war
4. Copiază noul fișier erddap.war din dosarul temporar la  tomcat /webapps
5. Reporniţi Tomcat şi ERDDAP : utilizați  tomcat /bin/startup.sh
6. Vizualizare ERDDAP™ în browser pentru a verifica dacă repornirea a reușit.
     (De multe ori, trebuie să încercați de câteva ori și așteptați un minut înainte de a vedea ERDDAP™ .)   
             
### Ferestre{#windows} 
1. Tomcat: De la o linie de comandă, utilizați:  tomcat \\bin\\\ shutdown.bat 
2. Elimină decomprimatul ERDDAP™ instalare: În  tomcat /webapps, utilizare
del/S/Q erddap
3. Ștergeți fișierul vechi erddap.war: În  tomcat \\webapps, utilizați del erddap.war
4. Copiază noul fișier erddap.war din directorul temporar la  tomcat \\webapps
5. Reporniţi Tomcat şi ERDDAP : utilizați  tomcat \\bin\\startup.bat
6. Vizualizare ERDDAP™ în browser pentru a verifica dacă repornirea a reușit.
     (De multe ori, trebuie să încercați de câteva ori și așteptați un minut înainte de a vedea ERDDAP™ .) 

Probleme la actualizare ERDDAP ♪ vedea noastre [secțiunea privind obținerea de sprijin suplimentar](/docs/intro#support) .
