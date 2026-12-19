---
sidebar_position: 2
---
# Frissítés
Hogyan lehet frissíteni egy meglévő ERDDAP™ A kiszolgáló

## Változások{#changes} 
1. A felsorolt módosítások [Változások](/changes) "Dolgok ERDDAP™ Administrators Need to know and Do "az összes ERDDAP™ verziók óta a verzió használt.
     
##  Java  {#java} 
2. Ha Ön frissíti a ERDDAP™ 2.18-as verzió vagy az alábbi, át kell váltanod Java 25 (vagy újabb) és a kapcsolódó Tomcat 10. Lásd a reguláris ERDDAP™ telepítési utasítások: [ Java ](/docs/server-admin/deploy-install#java) és [Gyáva macska](/docs/server-admin/deploy-install#tomcat) . Akkor is kell másolni a _tomcat_/content/erddap könyvtár a régi Tomcat telepítés az új Tomcat telepítés.

## Letöltés{#download} 
3. Letöltés [Erddap. War](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) - Nem. `tomcat / webalkalmazás` .
     (2.31.5, 720,290,032 bájt, SHA256 = a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, 2026- 12- 18) 
     
## messages.xml{#messagesxml} 
4. 
    * Gyakori: Ha Ön frissíti a ERDDAP™ változat (vagy magasabb) és csak használja a standard üzenetek, az új standard üzenet.xml lesz telepítve automatikusan (a .class fájlok között az erddap.war keresztül) .
         
    * Ritka: ERDDAP™ változat (vagy alatta) ,
Törölje a régi üzenetet.
         _tomcat_/content/erddap / üzenet.xml.
Az új standard üzenet.xml lesz telepítve automatikusan (a .class fájlok között az erddap.war keresztül) .
         
    * Ritka: Ha mindig változtatsz a standard üzenetfájlon (a helyén) ,
meg kell tennie ezeket a változtatásokat az új messages.xml fájl (ami
WEB- INF / osztályok / gov / noaa / pfel / erddap / util / messages.xml után erddap.war is decompressed by Tomcat).
         
    * Ritka: Ha egy egyedi üzenetet tart. _tomcat_/content/erddap /
Ki kell találnod valamit. (diff) milyen változások történtek az alapértelmezett üzenetekben.xml (amelyek az új erddap.war, mint
WEB- INF / class / gov / noaa / pfel / erddap / util / messages.xml) és ennek megfelelően módosítsa az egyedi messages.xml fájlt.
         
## Telepítés{#install} 
5. Telepítse az új ERDDAP™ in Tomcat:
Ne használd a Tomcat Managert. Előbb vagy utóbb lesznek PermGen memória problémák. Jobb, ha kikapcsoljuk és elkezdjük Tomcat-ot.
\\ * Utalás a _ tomcat _ lenti könyvtárra az aktuális Tomcat könyvtárra a számítógépen.
     
### Linux és Macs{#linux-and-macs} 
1. Shutdown Tomcat: Egy parancssorból: _ tomcat _ / bin / shutdow.sh
És használja a p-f | grep tomcat látni, ha / amikor a folyamat leállt. (Eltarthat egy-két percig.) 
2. Távolítsa el a dekompressziót ERDDAP™ installáció: In _ tomcat _ / webapps, használat
rm - rf erddap
3. Törölje a régi erddap.war fájlt: In _ tomcat _ / webapps, használja rm erddap.war
4. Másold le az új erddap.war fájlt az ideiglenes könyvtárból a _ tomcat _ / webalkalmazásokra
5. Visszaállítás Tomcat és ERDDAP : use _ tomcat _ / bin / startupsh
6. Nézet ERDDAP™ a böngészőben, hogy ellenőrizze, hogy az újraindítás sikerült.
     (Gyakran, meg kell próbálni egy párszor, és várjon egy percet, mielőtt meglátja ERDDAP™ .)   
             
### Windows{#windows} 
1. Shutdown Tomcat: Egy parancssorból: _ tomcat _\\ bin\\ shutdown.bat 
2. Távolítsa el a dekompressziót ERDDAP™ installáció: In _ tomcat _ / webapps, használat
del / S / Q erddap
3. Törölje a régi erddap.war fájlt: In _ tomcat _\\ webapps, használja del erddap.war
4. Másolja le az új erddap .war fájlt az ideiglenes könyvtárból a _ tomcat _\\ webapps könyvtárba
5. Visszaállítás Tomcat és ERDDAP : use _ tomcat _\\ bin\\ startup.bat
6. Nézet ERDDAP™ a böngészőben, hogy ellenőrizze, hogy az újraindítás sikerült.
     (Gyakran, meg kell próbálni egy párszor, és várjon egy percet, mielőtt meglátja ERDDAP™ .) 

Problémák frissítése ERDDAP # See our [szakasz a kiegészítő támogatás megszerzéséről](/docs/intro#support) .
