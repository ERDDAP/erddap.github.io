---
sidebar_position: 2
---
# Aggiornamento
Come fare un aggiornamento di un esistente ERDDAP™ sul server

## Cambiamenti{#changes} 
1. Fare le modifiche elencate in [Cambiamenti](/changes) nella sezione intitolata "Pensi ERDDAP™ Gli amministratori devono sapere e fare" per tutti ERDDAP™ versioni dalla versione che stavi usando.
     
##  Java  {#java} 
2. Se si sta aggiornando da ERDDAP™ versione 2.18 o sotto, è necessario passare a Java 25 (o nuovo) e il relativo Tomcat 10. Vedere il regolare ERDDAP™ istruzioni per l'installazione [ Java ](/docs/server-admin/deploy-install#java) e [Tomcat](/docs/server-admin/deploy-install#tomcat) . Dovrai anche copiare il tuo _tomcat_/content/erddap directory dalla tua vecchia installazione Tomcat alla tua nuova installazione Tomcat.

## Scarica{#download} 
3. Scarica [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) D'accordo. `tomcat/webapps` .
     (versione 2.31.5, 720,290,032 byte, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, data 2026-12-18) 
     
## messaggi.xml{#messagesxml} 
4. 
    * Comune: Se si sta aggiornando da ERDDAP™ versione 1.46 (o sopra) e basta usare i messaggi standard, il nuovo standard message.xml verrà installato automaticamente (tra i file .class via erddap.war) .
         
    * Rare: Se si sta aggiornando da ERDDAP™ versione 1.44 (o sotto) ♪
È necessario eliminare il vecchio file message.xml:
         _tomcat_/content/erddap /messages.xml .
I nuovi messaggi standard.xml verranno installati automaticamente (tra i file .class via erddap.war) .
         
    * Rara: Se si apportano sempre modifiche al file standard (in luogo) ♪
è necessario apportare tali modifiche al nuovo file message.xml (che è
WEB-INF/classes/gov/noa/pfel/erddap/util/messages.xml dopo erddap.war è decompresso da Tomcat.
         
    * Rare: Se si mantiene un file di messaggi personalizzati.xml in _tomcat_/content/erddap /
tu devi capire (Via diff) quali modifiche sono state apportate ai messaggi di default.xml (che sono nel nuovo erddap.war come
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml) e modifica il tuo file xml personalizzato.
         
## Installazione{#install} 
5. Installare il nuovo ERDDAP™ in Tomcat:
\\* Non utilizzare Tomcat Manager. Prima o poi ci saranno problemi di memoria di PermGen. E 'meglio chiudere e avviare Tomcat.
\\* Sostituisci i riferimenti a  tomcat  di seguito con l'attuale directory Tomcat sul tuo computer.
     
### Linux e Mac{#linux-and-macs} 
1. Stopdown Tomcat: Da una riga di comando, utilizzare:  tomcat /bin/shutdown.sh
E usare ps -ef | tomcat grep per vedere se / quando il processo è stato interrotto. (Potrebbe volerci un minuto o due.) 
2. Rimuovere i decompressi ERDDAP™ installazione: In  tomcat /webapps, uso
rm -rf erddap
3. Eliminare il vecchio file erddap.war: In  tomcat /webapps, utilizzare rm erddap.war
4. Copiare il nuovo file erddap.war dalla directory temporanea a  tomcat /webapps
5. Riavvia Tomcat e ERDDAP : uso  tomcat /bin/startup.sh
6. Vista ERDDAP™ nel tuo browser per verificare che il riavvio è riuscito.
     (Spesso, devi provare alcune volte e aspettare un minuto prima di vedere ERDDAP™ .)   
             
### Windows{#windows} 
1. Stopdown Tomcat: Da una riga di comando, utilizzare:  tomcat \\bin\\\ shutdown.bat 
2. Rimuovere i decompressi ERDDAP™ installazione: In  tomcat /webapps, uso
del /S/Q erddap
3. Eliminare il vecchio file erddap.war: In  tomcat \\webapps, utilizzare del erddap.war
4. Copiare il nuovo file erddap.war dalla directory temporanea a  tomcat \\webapps
5. Riavvia Tomcat e ERDDAP : uso  tomcat \\bin\\startup.bat
6. Vista ERDDAP™ nel tuo browser per verificare che il riavvio è riuscito.
     (Spesso, devi provare alcune volte e aspettare un minuto prima di vedere ERDDAP™ .) 

Problemi di aggiornamento ERDDAP Vedi la nostra [sezione per ottenere supporto aggiuntivo](/docs/intro#support) .
