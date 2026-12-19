---
sidebar_position: 2
---
# Update
Kung Paano Gagawin ang Isang Update ng Pag - iral ERDDAP™ sa Iyong Server

## Mga pagbabago{#changes} 
1. Gawin ang mga pagbabagong nakatala sa [Mga pagbabago](/changes) sa seksiyong pinamagatang "Mga Bagay na Mahalaga ERDDAP™ Kailangang Malaman at Gawin ng mga Administrador" para sa lahat ng mga ERDDAP™ na mula pa noong bersyong ginagamit mo.
     
##  Java  {#java} 
2. Kung ikaw ay lumalayo ERDDAP™ bersyon 2.18 o sa ibaba, kailangan mong lumipat Java 25 (o mas bago) at ang kaugnay na Tomcat 10. Tingnan ang regular ERDDAP™ maglagay ng mga tagubilin para sa [ Java ](/docs/server-admin/deploy-install#java) at [Tomcat](/docs/server-admin/deploy-install#tomcat) . Kailangan mo ring tularan ang iyong sarili _tomcat_/content/erddap directory mula sa iyong lumang instalasyon ng Tomcat sa iyong bagong instalasyon ng Tomcat.

## Ibaba{#download} 
3. Ibaba [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)  ilagay `tomcat/webapps` .
     (bersyon 2.31.5, 720,290,032 bytes, SHA256=a4b70F808444ac099d2b0fa4bac9ccef28b21d35af8495b6075981adffbd2af4, may petsang 2026-12-18) 
     
## .xml{#messagesxml} 
4. 
    * Karaniwan: Kung ikaw ay lumalayo ERDDAP™ bersyon 1.46 (o sa itaas) at gagamitin mo lamang ang pamantayang mga mensahe, ang bagong pamantayang mga mensahe.xml ay kusang iluluklok (Kabilang ang mga talaksang .class sa pamamagitan ng erddap.war) .
         
    * Pambihira: Kung ikaw ay lumalayo ERDDAP™ bersyon 1.44 (o sa ibaba) ,
Kayo ang mag - aalis ng lumang mga mensahe.
         _tomcat_/content/erddap /messages.xml .
Ang mga bagong pamantayang mensahe.xml ay awtomatikong iluluklok (Kabilang ang mga talaksang .class sa pamamagitan ng erddap.war) .
         
    * Pambihira: Kung lagi kang gumagawa ng mga pagbabago sa pamantayang mga mensahe. (kahalili) ,
kailangan mong gawin ang mga pagbabagong iyon sa bagong mga mensahe.
WEB-INF/class/gov/noa/pfel/erddap/util/messages.xml pagkatapos ng erddap.war ay decompressed sa pamamagitan ng Tomcat).
         
    * Pambihira: Kung pananatilihin mo ang isang mensahe ng kaugalian. _tomcat_/content/erddap /,
kailangan mong malaman (sa pamamagitan ng diff) kung anong mga pagbabago ang ginawa sa mga default na mensahe.xml (na nasa bagong erddap.war bilang bagong erddap.
WEB-INF/class/gov/noa/pfel/erddap/util/messages.xml) at baguhin ang iyong mga mensaheng pang-ugali.xml file alinsunod dito.
         
## Iluklok{#install} 
5. Iluklok ang bago ERDDAP™ sa Tomcat:
\\* Huwag gamitin ang Tomcat Maler. Sa malao't madali ay magkakaroon ng mga isyu sa memorya sa PermGen. Mas mabuti na aktuwal na alisin at simulan ang Tomcat.
\\* Palitan ang mga reperensiya sa  tomcat  sa ibaba ng aktuwal na Tomcat directory sa iyong computer.
     
### Linux at Macs{#linux-and-macs} 
1. Shutdown Tomcat: Mula sa command line, gamitin:  tomcat /bin/shutdown.sh
At gumamit ng ps -ef | Mag-rep tomcat upang tingnan kung/kapag nahinto na ang proseso. (Maaaring kumuha ng isa o dalawang minuto.) 
2. Alisin ang decompressed ERDDAP™ pagluluklok: Sa  tomcat /webapps, gamitin
erddap ng rm -rf
3. Delete ang lumang erddap.war file: In  tomcat /webapps, gumamit ng rm erddap.war
4. Kopyahin ang bagong erddap.war file mula sa temporary directory hanggang  tomcat /webapps
5. Restart Tomcat at ERDDAP : gamitin ang  tomcat /bin/startup.sh
6. Pangmalas ERDDAP™ sa inyong browser upang tiyakin na ang natitirang bahagi ay nagtagumpay.
     (Kadalasan, kailangan mong subukan nang ilang beses at maghintay ng isang minuto bago mo makita ERDDAP™ .)   
             
### Windows{#windows} 
1. Shutdown Tomcat: Mula sa command line, gamitin ang:  Tomcat \bin\\ shutdown.bat 
2. Alisin ang decompressed ERDDAP™ pagluluklok: Sa  tomcat /webapps, gamitin
del /S/Q erddap
3. Delete ang lumang erddap.war file: In  tomcat \\webapps, gamitin ang del erddap.war
4. Kopyahin ang bagong erddap.war file mula sa temporary directory hanggang  tomcat \\webapps
5. Restart Tomcat at ERDDAP : gamitin ang  tomcat \bin\\startup.bat
6. Pangmalas ERDDAP™ sa inyong browser upang tiyakin na ang natitirang bahagi ay nagtagumpay.
     (Kadalasan, kailangan mong subukan nang ilang beses at maghintay ng isang minuto bago mo makita ERDDAP™ .) 

Ang mga Suliranin ay Nagdudulot ng Problema ERDDAP ? Tingnan ang ating ? [sa pagkuha ng karagdagang suporta](/docs/intro#support) .
