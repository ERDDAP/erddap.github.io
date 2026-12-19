---
sidebar_position: 1
---

# Telepítés
Hogyan kell elvégezni a kezdeti beállítás a ERDDAP™ A kiszolgáló

 ERDDAP™ bármilyen támogató kiszolgálón futhat Java és Tomcat (és más alkalmazás szerverek, mint a Jetty, de nem támogatjuk őket) .
 ERDDAP™ letesztelték Linuxon (az Amazon AWS-én is) Mac és Windows számítógépek.

*  **Docker** - Mi biztosítjuk [ ERDDAP™ Dobozkonténerben](https://hub.docker.com/r/erddap/erddap) 
és IOOS most kínál [Gyorsindító útmutató ERDDAP™ Dokkoló konténerben](https://ioos.github.io/erddap-gold-standard/index.html) .
Ez a szabvány. ERDDAP™ beépítés, dokkoló konténerbe.
A Docker Compose-on keresztül könnyű módokat biztosítunk az SSL és a monitoring felállítására, többet olvashatunk ki [Dokkoló dokumentáció](https://github.com/ERDDAP/erddap/blob/main/DOCKER.md) .
Ha már használja Docker, akkor valószínűleg inkább a Docker verzió.
Ha felhőalapú szolgáltatásokat szeretne igénybe venni, valószínűleg a Docker verziót fogja előnyben részesíteni.
*  **Amazon** -- Ha Ön telepít ERDDAP™ az Amazon Web Services EC2 esetről, lásd ezt: [Amazon Web Services Overview](/docs/server-admin/additional-information#amazon) Először.
*  **Linux és Macs** -- ERDDAP™ Jól működik Linux és Mac számítógépeken. Lásd az alábbi utasításokat.
*  **Windows** -- Az ablakok rendben vannak ERDDAP™ és személyes használatra (lásd az alábbi utasításokat) ,
De mi nem javasoljuk, hogy nyilvánosan használjuk. ERDDAP™ Bevetések. Futtatás ERDDAP™ Windows lehet problémák:
különösen, ERDDAP™ nem lehet gyorsan törölni és / vagy átnevezni a fájlokat. Ez valószínűleg az antivírus szoftver miatt van.
   (például, a McAfee és Norton) ami a vírusokra vonatkozó fájlokat ellenőrzi. Ha belefutsz ebbe a problémába
(amely látható hibaüzenetek a [log.txt](/docs/server-admin/additional-information#log) fájl, mint
"Nem sikerült törölni"...), a vírusellenes szoftver beállításainak módosítása részben enyhítheti a problémát. Vagy inkább Linux vagy Mac szerver.

 **A szabvány ERDDAP™ telepítési utasítások Linux, Macs és Windows számítógépek:** 

0. Győződjön meg róla, hogy a függések vannak telepítve. Nem-Windows gépeken (Linux és Mac) Css-re van szükséged.

##  Java  {#java} 

1.  [A ERDDAP™ v2.29.0 +, beállítás Java 25.](#java) 
Biztonsági okokból, szinte mindig a legjobb, hogy a legújabb változata Java 25.
Kérjük, töltse le és telepítse a legújabb verzióját
    [Adoptium 's OpenJDK (Temurin) 25 (LTS) ](https://adoptium.net/temurin/releases/?version=25) .
A létesítmény ellenőrzése érdekében fusson `/ javaJreBinDirectory / java -verzió` például
    `/ usr / local / jdk- 25.0.1 + 8 / jre / bin / java -version` .

    ERDDAP™ a Java más forrásokból, de ajánljuk Adoptium, mert ez a fő, közösség által támogatott,
ingyenes (mint a sör és a beszéd) változat Java 25, amely hosszú távú támogatást nyújt (ingyenes frissítések sok évvel az első kiadás után) .
Biztonsági okokból kérjük, frissítse a ERDDAP a Java rendszeres időközönként, mint új verziók Java 25 db Adoptium-ból válik elérhetővé.

    ERDDAP™ 25-tel tesztelték és használták, nem más változattal. Különböző okok miatt, nem teszteljük és nem támogatjuk más verziók Java .
     
## Gyáva macska{#tomcat} 

2.  [Felszerelés](#tomcat)   [Gyáva macska](https://tomcat.apache.org) . Tomcat a legszélesebb körben használt Java Alkalmazási kiszolgáló,
amely Java az operációs rendszer hálózati szolgáltatásai között álló szoftver és Java szerver szoftver, mint ERDDAP™ .
Ez a szabad és nyílt forráskódú szoftver (FOSS) .

Használhatsz még egyet. Java Alkalmazási kiszolgáló (például, Jetty) De csak Tomcat-tal tesztelünk és támogatjuk.

   * Töltse le a Tomcat-ot és csomagolja ki a szerverére vagy a számítógépére.
Biztonsági okokból, ez szinte mindig a legjobb, hogy a legújabb változata Tomcat 10 (változat nem elfogadható) 
amelyet arra terveztek, hogy Java 25 vagy újabb. Az alábbiakban a Tomcat könyvtár hivatkoznak a `Nincs magyar neve` .

Figyelem&#33; Ha már van egy Tomcat futó más webes alkalmazás (Különösen a THREDDS) , javasoljuk, hogy telepítse ERDDAP™ in
      [egy második Tomcat](/docs/server-admin/additional-information#second-tomcat) , mert ERDDAP™ szüksége van különböző Tomcat beállítások
És nem kellene más memóriaalkalmazásokkal küzdenie.

     * A Linux-on [a "Core" tar letöltése .gz "Tomcat disztribúció](https://tomcat.apache.org/download-10.cgi) és kicsomagolja.
Javasoljuk, hogy csomagolják ki. `/ usr / local` .
     * Egy Mac, Tomcat valószínűleg már telepített `/ Könyvtár / Tomcat` , de frissíteni kell a legújabb változata Tomcat 10.
Ha letöltöd, [a "Core" tar letöltése .gz "Tomcat disztribúció](https://tomcat.apache.org/download-10.cgi) és kipakolni. `/ Könyvtár / Tomcat` .
     * A Windows, akkor [Töltse le a "Core" "zip" Tomcat disztribúciót](https://tomcat.apache.org/download-10.cgi) 
        (ami nem zavarja a Windows regisztert, és amit egy DOS parancssorból irányítunk) és kipakolni egy megfelelő könyvtárba.
        (A fejlesztéshez a "Core" "zip" disztribúciót használjuk. Csinálunk egy `/ programok` Könyvtár és csomagold ki.) 
Vagy letöltheti a "Core" "64- bit Windows zip" disztribúciót, amely több funkciót tartalmaz.
Ha a disztribúció egy Windows telepítő, akkor valószínűleg a Tomcat, például, `/ Program fájlok / apache- tomcat- 10.0.23` .
             
### szerver.xml{#serverxml} 

*  [szerver.xml](#serverxml) - A `tomcat / conf / server.xml` file, van két változtatás, hogy meg kell tennie mind a két ` <Connector> ` Címkék
   (egy: `&lt; Connector port = "8080"` és egy: `&lt; Conector port = "8443"` ) .
   1.  (Ajánlott) A `kapcsolat Időpont` paraméter érték, talán 300000 (milliszekundum, ami 5 perc.) .
   2.  (Ajánlott) Új paraméter hozzáadása: `relaxedQueryChars = "[] | "` . Ez opcionális és kissé kevésbé biztonságos,
de eltávolítja annak szükségességét, hogy a felhasználók titkosítsák ezeket a karaktereket, amikor a paraméterekben a felhasználó kérésének URL.
             
### content.xml{#contentxml} 

* context.xml -- Forrástár - In `tomcat / conf / context.xml` , közvetlenül a ` </Context> ` tag, a Források címke módosítása
   (vagy add hozzá, ha még nincs ott.) a CacheMaxSize paraméter 80000-re állítása:
  ```
  <Resources cachingAllowed="true" cacheMaxSize="80000" />
  ```
Ez elkerüli számos figyelmeztetés catalina.out, hogy minden kezdődik
  ```
  WARNING [main] org.apache.catalina.webresources.Cache.getResource Unable to add the resource at [/WEB-INF/classes/...]
  ```
         
### Apache időszámítás{#apache-timeout} 

* Linux számítógépeken változtasd meg az Apache időkimaradási beállításokat, hogy az időigényes felhasználói kérések ne időzhessenek
   ("Proxy" vagy "Bad Gateway" hibával) . Mint a root felhasználó:
  * Az Apache módosítása ` http d.conf` fájl (általában `/ stb. / http d / conf /` ) :
    * A meglévő változtatás ` <Timeout> ` beállítás (vagy adjon hozzá egyet a fájl végén) 3600-3600 (másodperc) 60 vagy 120 másodperc helyett.
    * A meglévő változtatás ` <ProxyTimeout> ` beállítás (vagy adjon hozzá egyet a fájl végén) 3600-3600 (másodperc) 60 vagy 120 másodperc helyett.
  * Apache újraindítása: `/ usr / sbin / apachectl -k kecses`   (de néha egy másik könyvtárban van.) .

### Biztonság{#security} 
         
* Biztonsági ajánlás: lásd: [Ezek az utasítások](https://tomcat.apache.org/tomcat-10.0-doc/security-howto.html) a
a Tomcat telepítés, különösen a nyilvános szerverek.
         
* a nyilvánosság számára ERDDAP™ installációk Linux és Macs, a legjobb, ha a Tomcat (a program) felhasználóként `Nincs magyar neve` 
   (korlátozott jogosultsággal rendelkező, külön felhasználó, amely [nincs jelszava](https://unix.stackexchange.com/questions/56765/creating-an-user-without-a-password) ) .
Így csak a szuper felhasználó válthat arra, hogy a felhasználó `Nincs magyar neve` . Ez lehetetlenné teszi a hackerek, hogy bejelentkezzen a szerver, mint a felhasználó `Nincs magyar neve` .
És mindenesetre, meg kell tenni, hogy a `Nincs magyar neve` a felhasználó nagyon korlátozott jogosultságokkal rendelkezik a szerver fájlrendszerén (lead + write + equipment jogosultságokat
a következő szövegrész: `apache- tomcat` könyvtárfa és ` <bigParentDirectory> ` és csak olvasási jogosultságokat könyvtárak adatok ERDDAP™ hozzáférést igényel).
  * Létrehozhatod a `Nincs magyar neve` felhasználói fiók (amelynek nincs jelszava) a parancs használatával:
    ```
    sudo useradd tomcat -s /bin/bash -p '*'
    ```
  * Átválthatsz arra, hogy felhasználóként dolgozz. `Nincs magyar neve` a parancs használatával
    ```
    sudo su - tomcat
    ```
     (Kérni fogja a superuser jelszót, hogy engedélyezze ezt.) 
    * A parancs használatával befejezheti a felhasználói tocat munkát
    ```
    exit
    ````
    * A legtöbb a Tomcat és ERDDAP™ beállítási utasítások felhasználóként `Nincs magyar neve` Később, futtasd a `startupsh` és `shutdow.sh` Szkriptek felhasználóként `Nincs magyar neve` 
Így Tomcat jogosult írni a naplójába.
    * Miután kipakolta Tomcat, a szülő a `apache- tomcat` könyvtár:
      * Az apache- tomcat könyvtárfa tulajdonosának megváltoztatása a tomcat felhasználóra.
        ```
        chown -R tomcat apache-tomcat-10.0.23
        ```
         (de helyettesítse a valódi nevét a tomcat könyvtár) .
      * Változtassa meg a "csoport", hogy a tomcat, a felhasználóneved, vagy a nevét egy kis csoport, amely magában foglalja tomcat és az összes adminisztrátor Tomcat / ERDDAP :
        ```
        chgrp -R yourUserName apache-tomcat-10.0.23
        ```
      * Az engedélyek módosítása, hogy a Tomcat és a csoport olvasson, írjon, hajtson végre jogosultságokat:
        ```
        chmod -R ug+rwx apache-tomcat-10.0.23
        ```
      * Távolítsa el "más" felhasználó jogosultságait olvasni, írni vagy végrehajtani:
        ```
        chmod -R o-rwx apache-tomcat-10.0.23
        ```
Ez azért fontos, mert megakadályozza, hogy más felhasználók esetleg érzékeny információkat olvassanak ERDDAP™ beállítási fájlok.

### Memória{#memory} 

A Tomcat környezeti változóinak beállítása

* A Linux és a Macs:
Fájl létrehozása `unit description in lists`   (vagy Red Hat Enterprise Linux \\[ RHEL \\] , szerkesztés `~ tomcat / conf / tomcat10.conf` ) Tomcat környezeti változóinak beállítása.
Ezt a fájlt fogja használni `unit description in lists` és `shutdow.sh` . A fájl tartalmaz valami olyasmit:
  ```
  export JAVA_HOME=/usr/local/jdk-25.0.1+8
  export JAVA_OPTS='-server -Djava.awt.headless=true -Xmx1500M -Xms1500M'
  export TOMCAT_HOME=/usr/local/apache-tomcat-10.0.23
  export CATALINA_HOME=/usr/local/apache-tomcat-10.0.23
  ```
   (de helyettesítse a könyvtárneveket a számítógépéről) .
   (Ha korábban beállított `JRE _ HOME` Azt leveheted.) 
A Macs, valószínűleg nem kell beállítani `JAVA _ HOME` .

* A Windows-on:
Fájl létrehozása `tomcat\\ bin\\ setenv.bat` Tomcat környezeti változóinak beállítása.
Ezt a fájlt fogja használni `tomcat\\ bin\\ startup.bat` és ` shutdown.bat ` .
A fájlnak valami ilyesmit kell tartalmaznia:
  ```
  SET "JAVA_HOME=\\someDirectory\\jdk-25.0.1+8"
  SET "JAVA_OPTS=-server -Xmx1500M -Xms1500M"
  SET "TOMCAT_HOME=\\Program Files\\apache-tomcat-10.0.23"
  SET "CATALINA_HOME=\\Program Files\\apache-tomcat-10.0.23"
  ```
   (de helyettesítse a könyvtárneveket a számítógépéről) .
Ha ez csak helyi tesztelés, távolítsa el a "-server".
   (Ha korábban beállított `JRE _ HOME` Azt leveheted.) 

A `- Xmx` és `- Xms` a memória beállításai fontosak, mert ERDDAP™ Több memóriával jobban működik.
Mindig be van állítva `- Xms` ugyanakkora értékre, mint `- Xmx` .

* 32 bites operációs rendszerek és 32 bites Java :
64 bit Java sokkal jobb, mint 32 bit Java , de 32 bit Java működni fog, amíg a szerver nem igazán elfoglalt.
Minél több fizikai memória a szerver annál jobb: 4 + GB igazán jó, 2 GB rendben van, kevesebb nem ajánlott.
32 bittel Java , még bőséges fizikai memória, Tomcat és Java nem fut, ha megpróbál beállítani `- Xmx` sokkal több mint 1500M (1200M egyes számítógépeken) .
Ha a szerver kevesebb, mint 2GB memória, csökkentse a `- Xmx` érték (in 'M' egaBytes) a számítógép fizikai memóriájának 1 / 2-éig.

* 64 bites operációs rendszerek és 64 bites Java :
64 bit Java csak 64 bites operációs rendszeren működik.
  * A Java 8, hozzá kell adni `- d64` A Tomcat `CATALINA _ OPTS` paraméter `setenv.bat` .
  * A Java 21, te választasz 64 bitet. Java amikor letöltöd a Java 64 bites.

64 bittel Java , Tomcat és Java lehet használni nagyon magas `- Xmx` és `- Xms` beállítások. Minél több fizikai memória van a szerveren, annál jobb.
Egyszerű javaslatként: azt javasoljuk, hogy állítsa be a `- Xmx` és `- Xms` - (in 'M' egaBytes) 1 / 2 (vagy kevesebb) a számítógép fizikai memóriájáról.
Láthatod, ha Tomcat, Java , és ERDDAP™ valóban fut 64 bit módban keres "bit", ERDDAP 'Napi jelentés e-mail
vagy `bigParentDirectory / logs / [log.txt](/docs/server-admin/additional-information#log) ` fájl ( `bigParentDirectory` meg van határozva: [szetup.xml](#setupxml) ) .

#### Szemétgyűjtemény{#garbage-collection} 

* In ERDDAP™ s [log.txt](/docs/server-admin/additional-information#log) file, sok "GC (Kiosztási hiba) "üzenetek.
Ez általában nem probléma. Ez egy gyakori üzenet egy normálisan működő Java Azt mondta, hogy most végzett egy kis szeméttel.
Gyűjtemény, mert elfogyott a hely Edenben (cikk) Java halom nagyon fiatal tárgyak) Általában az üzenet megmutatja
   `memoryUseBefore- &gt; memoryUseAfter` Ha ez a két szám közel van egymáshoz, az azt jelenti, hogy a szemétgyűjtemény nem volt eredményes.
Az üzenet csak a baj jele, ha nagyon gyakori. (másodpercenként) , nem produktív, és a számok nagy, és nem növekszik,
amelyek együttesen jelzik, hogy Java szüksége van több memória, küzd, hogy felszabadítsa memória, és nem képes felszabadítani memória.
Ez történhet egy stresszes időszakban, aztán menj el. De ha ez így marad, az a baj jele.
* Ha látod `java.lang.OutOfMemoryError` sz ERDDAP™ s [log.txt](/docs/server-admin/additional-information#log) fájl,
lásd [OutOfMemoryError](/docs/server-admin/additional-information#outofmemoryerror) tippeket, hogyan diagnosztizálják és megoldani a problémákat.
         
### Jogosultságok{#permissions} 

*  [A Linux és Macs, változtatni a jogosultságokat](#permissions) minden `* .sh` fájlok `Feketegyökér / kuka /` a tulajdonos által végrehajtható:
  ```
  chmod +x *.sh
  ```

### Betűtípusok{#fonts} 

*  [A képek betűtípusai:](#fonts) Erősen szeretjük a szabad [DejaVu betűtípusok](https://dejavu-fonts.github.io/) a másik Java betűtípusok.
Ezek a betűtípusok használata erősen ajánlott, de nem szükséges.

Ha úgy dönt, hogy nem használja a DejaVu betűtípusok, meg kell változtatni a fontFamily beállítás setup.xml ` <fontFamily> SansSerif </fontFamily> ` ,
amely elérhető az összes Java disztribúciók. Ha beállít ` <fontFamily> ` egy nem elérhető betűtípus nevére, ERDDAP™ nem tölt
és kinyomtat egy listát a rendelkezésre álló betűtípusok a `log.txt` akta. Használnod kell az egyik betűtípust.

Ha úgy dönt, hogy használja a DejaVu betűtípusok, kérjük, győződjön meg arról, hogy a ` <fontFamily> ` beállítás setup.xml-ben ` <fontFamily> DejaVu Sans </fontFamily> ` .

A DejaVu betűtípusok telepítéséhez kérjük, töltse le [DejaVuFonts .zip ](/DejaVuFonts.zip)   (5,522,795 bájt, MD5 = 33E1E61FAB06A547851ED308B4FFEF42) 
és húzza ki a betűtípus fájlokat egy ideiglenes könyvtárba.

  * Linux:
    * Linux Adoptium Java disztribúciók, lásd [Ezek az utasítások](https://blog.adoptopenjdk.net/2021/01/prerequisites-for-font-support-in-adoptopenjdk/) .
    * Más Java felosztások: Mint a `Nincs magyar neve` felhasználó, másolja a betűtípus fájlokat `$JAVA _ HOME / lib / betűtípusok` így Java megtalálja a betűtípusokat.
Ne feledje: ha / ha később frissíti egy újabb verziója Java , újra kell telepíteni ezeket a betűtípusokat.
  * Macs: minden betűtípus fájl, kattintson duplán rá, majd kattintson Install Betűtípus.
  * Windows 7 és 10: Windows Explorer, válassza ki az összes betűtípus fájlokat. Jobb klikk. Kattintson az Install gombra.
             
### Test Tomcat{#test-tomcat} 

* Tesztelje a Tomcat telepítés.
  * Linux:
    * A felhasználó "tomcat", fuss `unit description in lists` .
    * Tekintse meg URL + ": 8080 /" a böngészőben (például: [ http://coastwatch.pfeg.noaa.gov:8080/ ](http://coastwatch.pfeg.noaa.gov:8080/) ) .
  * Mac (fut tomcat, mint a rendszergazda felhasználó) :
    * Futás&#33; `unit description in lists` .
    * Tekintse meg URL + ": 8080 /" a böngészőben (például: [ http://coastwatch.pfeg.noaa.gov:8080/ ](http://coastwatch.pfeg.noaa.gov:8080/) ) .
Megjegyzés, hogy alapértelmezés szerint, a Tomcat csak az Ön által elérhető. Nyilvánosan nem hozzáférhető.
  * Windows localhost:
    * Jobb klikk a Tomcat ikon a rendszer tálcán, és válassza "Start szolgáltatás".
    * Nézet [ http://127.0.0.1:8080/ ](http://127.0.0.1:8080/) , vagy talán [ http://localhost:8080/ ](http://localhost:8080/) a böngésződben. Megjegyzés, hogy alapértelmezés szerint, a Tomcat csak az Ön által elérhető. Nyilvánosan nem hozzáférhető.

Látnod kéne a Tomcat "Gratulálunk" oldalt.

Ha baj van, nézze meg a Tomcat naplófájlt `tomcat / log / catalina.out` .

### Problémák a Tomcat telepítés?{#troubles-with-the-tomcat-installation} 

* A Linux és Mac, ha nem tudja elérni Tomcat vagy ERDDAP™   (Vagy talán csak nem tudja elérni őket a tűzfalon kívüli számítógépből.) ,
tesztelheti, ha Tomcat hallgat port 8080, gépeléssel (gyökér) a kiszolgáló parancssorában:

  ```
  netstat -tuplen | grep 8080
  ```

Ez egy mondatot ad vissza:

  ```
  tcp 0 0 :::8080 :::* LISTEN ## ##### ####/java
  ```

   (ahol `#` egy számjegy) a `Jáva` folyamat (Feltehetően Tomcat) "8080" -t hallgat a "tcp" forgalom miatt.
Ha nem adtak vissza vonalakat, ha a visszaadott vonal jelentősen eltér, vagy ha két vagy több sort adtak vissza, akkor probléma lehet a port beállításaival.

* Lásd a Tomcat naplófájlt `tomcat / log / catalina.out` . Tomcat problémák és néhány ERDDAP™ Az indulási problémák szinte mindig jelzik.
Ez gyakori, amikor az első beállítás ERDDAP™ .

* Lásd a [Gyáva macska](https://tomcat.apache.org/) website or search the web for help, but please know us the problems you had and the solutions you found.

* Lásd a [szakasz a kiegészítő támogatás megszerzéséről](/docs/intro#support) .
             
###  ERDDAP™ Tartalom{#erddap-content} 
3.   [A `tomcat / tartalom / erddap` konfigurációs fájlok.](#erddap-content) 
A Linux, Mac és Windows, letöltés [erddapTartalom .zip ](https://github.com/ERDDAP/erddapContent/releases/download/content1.0.1/erddapContent.zip) 
és húzza ki a zip a `Nincs magyar neve` könyvtár létrehozása `tomcat / tartalom / erddap` .

_ _ Version 1.0.1, 20683 bytes, MD5 = 98a8099e7e674da59fe35e9c96e7b5, dated 2025- 06- 02 _ _

#### Más könyvtár{#other-directory} 

Red Hat Enterprise Linux (RHEL) vagy egyéb esetekben, amikor nem lehet módosítani a Tomcat könyvtár, vagy ahol szeretné / szükség
a ERDDAP™ tartalomjegyzék más helyen valamilyen más okból (például, ha a Jetty helyett Tomcat) ,
unzip `erddapTartalom .zip ` a kívánt könyvtárba (amelyhez csak `Nincs magyar neve` a felhasználónak hozzáférése van) és állítsa be a ` erddapContentDirectory ` rendszertulajdon
 (pl. ` erddapContentDirectory  =~tomcat/content/erddap ` ) így ERDDAP™ megtalálja ezt az új tartalomjegyzéket.

### szetup.xml{#setupxml} 

*  [Olvassa el a hozzászólásokat: `tomcat / content / erddap / setup.xml` ](#setupxml) és elvégzi a kért változtatásokat. setup.xml a fájl az összes beállítással, amely meghatározza, hogyan ERDDAP™ Viselkedik.

A kezdeti beállításhoz legalább ezeket a beállításokat meg kell változtatnia:
      *  ` <bigParentDirectory> ` 
      *  ` <emailEverythingTo> ` 
      *  ` <baseUrl> ` 
      *  ` <email...> ` beállítások
      *  ` <admin...> ` beállítások
      *  ` <baseHttpsUrl> `   (Amikor beállítasz https ) 

Amikor létrehozod a bigParentDirectory-t, a BigParentDirectory szülőkönyvtárából:

    * Csináld&#33; `Nincs magyar neve` felhasználó a tulajdonos a `bigParentDirectory` :
      ```
      chown -R tomcat bigParentDirectory
      ```
    * Változtassa meg a "csoport", hogy a tomcat, a felhasználóneved, vagy a nevét egy kis csoport, amely magában foglalja tomcat és az összes adminisztrátor Tomcat / ERDDAP :
      ```
      chgrp -R yourUserName bigParentDirectory
      ```
    * Az engedélyek módosítása, hogy a Tomcat és a csoport olvasson, írjon, hajtson végre jogosultságokat:
      ```
      chmod -R ug+rwx bigParentDirectory
      ```
    * Távolítsa el az "egyéb" felhasználó jogosultságát az olvasásra, írásra vagy végrehajtásra. Ez fontos, hogy megakadályozza az olvasást esetleg érzékeny információk
in ERDDAP™ log fájlok és fájlok információkat a privát adatkészletek.
      ```
      chmod -R o-rwx bigParentDirectory
      ```

### Környezetvédelmi változók{#environment-variables} 

Kezdve ERDDAP™ v2.13, ERDDAP™ Az adminisztrátorok felülbírálhatják a setup.xml értéket környezeti változó megadásával
Név ` ERDDAP _ értéknév` futás előtt ERDDAP™ . Például, használat ` ERDDAP _ baseUrl` felülírja a ` <baseUrl> ` érték.
Ez hasznos lehet, ha a telepítés ERDDAP™ egy konténer, mint a Docker, mivel lehet tenni standard beállításokat setup.xml
majd speciális beállításokat biztosít környezeti változókkal. Ha titkos információkat szolgáltat ERDDAP™ e módszerrel,
ellenőrizni kell, hogy az információ titokban marad-e. ERDDAP™ csak indításonként egyszer olvassa el a környezeti változókat,
az első másodpercben a startup, így az egyik módja ennek: állítsa be a környezeti változók, indul ERDDAP ,
Várj, amíg ERDDAP™ megkezdődött, majd kibontja a környezeti változókat.

###  datasets.xml  {#datasetsxml} 

* Olvassa el a hozzászólásokat: [ **Együttműködés datasets.xml Fájl** ](/docs/server-admin/datasets) - Később, miután ERDDAP™ futó
első alkalommal (általában csak az alapértelmezett adatok) , módosíthatja az XML in `tomcat / tartalom / erddap / datasets.xml ` 
megadni az összes adatot, amit szeretne ERDDAP™ hogy szolgáljak. Itt fogod tölteni az időd nagy részét.
a felállítás alatt ERDDAP™ és később, miközben a ERDDAP™ .

Láthatsz egy példát. [ datasets.xml a GitHub-on](https://github.com/ERDDAP/erddap/blob/main/development/jetty/config/datasets.xml) .
     
*  (Nem valószínű) Most vagy (valamivel valószínűbb) a jövőben, ha módosítani szeretné az erddap CSS fájlt, másolja
   `tomcat / content / erddap / images / erddapStart2.css` - `tomcat / content / erddap / images / erddap2.css` és aztán változtatunk rajta.
Változások `erddap2.css` csak akkor lép hatályba, ha ERDDAP™ újraindul, és gyakran azt is megköveteli a felhasználótól, hogy törölje a böngésző tárolt fájljait.
     
 ERDDAP™ nem működik megfelelően, ha a setup.xml vagy datasets.xml A fájl nem egy jól kialakított XML fájl. Szóval, miután átszerkesztetted ezeket a fájlokat,
Ez egy jó ötlet, hogy ellenőrizze, hogy az eredmény jól alakult XML azáltal, hogy az XML szöveg egy XML ellenőrző, mint [xmlvalidation](https://www.xmlvalidation.com/) .
     
### Telepítsd az erddap.war fájlt{#install-the-erddapwar-file} 

4. On Linux, Mac, and Windows, _ _ letöltés [Erddap. War](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) - Nem. `tomcat / webalkalmazás` :

_ _ Version 2.31.5, 720,290,032 bytes, SHA256 = a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, dated 2026- 12- 18 _ _ _

A .war fájl nagy, mert tartalmaz nagy felbontású partvonal, határ, és magassági adatok szükségesek a térképek létrehozásához.

Előző verziók a [GitHub Kiadások oldal](https://github.com/ERDDAP/erddap/releases) .

### A proxy beállítása (telepítési specifikus)  {#proxy} 

 ERDDAP™ jellemzően a webszerver fordított proxyja mögött telepítik, hogy azt a standard HTTP portokon lehessen kiszolgálni (80 és 443) .
SSL / TLS terminál gyakran a webszerver proxy réteg is. A specifikációk az egyes telepítések követelményeitől függenek.

#### Apache{#apache} 

1. Annak biztosítása, hogy `mod _ proxy` és `mod _ proxy _ http ` betöltve:

```
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
```

2. A meglévő ` <VirtualHost> ` tag (ha van) vagy a fájl végén adjon hozzá egyet:
```
<VirtualHost *:80>
   ServerName YourDomain.org
   ProxyRequests Off
   ProxyPreserveHost On
   ProxyPass /erddap http://localhost:8080/erddap
   ProxyPassReverse /erddap http://localhost:8080/erddap
</VirtualHost>
```

Ha ERDDAP™ nem `/ erddap` , szintén be `X- Forwarded- Prefix` fejléc a
Útvonal szegmens _ előtt _ `/ erddap` . Ez a beállítás lenne megfelelő egy ERDDAP™ kézbesítve:
 `/ subpath / erddap` :

```
RequestHeader set X-Forwarded-Prefix /subpath
```

3. Akkor indítsa újra az Apache-t: `/ usr / sbin / apachectl -k kecses`   (de néha egy másik könyvtárban van.) .
         
#### NGINX{#nginx} 

Az nginx config fájlban állítsa be ezeket a fejléceket:
```
proxy_set_header Host              $http_host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header REMOTE_ADDR       $remote_addr;
proxy_set_header HTTP_CLIENT_IP    $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

Ha ERDDAP™ nem `/ erddap` , szintén be `X- Forwarded- Prefix` fejléc a
Útvonal szegmens _ előtt _ `/ erddap` . Ez a beállítás lenne megfelelő egy ERDDAP™ kézbesítve:
 `/ subpath / erddap` :

```
proxy_set_header X-Forwarded-Prefix /subpath
```


Annak érdekében, hogy az NGINX és ERDDAP™ megfelelően működik https , meg kell tenni a következő snippet a Tomcat server.xml ` <Host> ` blokk:
```
<Valve className="org.apache.catalina.valves.RemoteIpValve"
  remoteIpHeader="X-Forwarded-For"
  protocolHeader="X-Forwarded-Proto"
  protocolHeaderHttpsValue="https" />
```
     
### A Tomcat indítása{#start-tomcat} 

*  (Nem ajánlom, hogy a Tomcat Webes Alkalmazási Menedzsert használd. Ha nem teljesen leáll és indul Tomcat, előbb vagy utóbb lesz PermGen memória problémák.) 
*  (Linuxban vagy Mac OS-ban, ha létrehoztál egy speciális felhasználót a Tomcat futtatására, pl., tomcat, ne feledd megtenni a következő lépéseket, mint a felhasználó.) 
* Ha Tomcat már fut, állítsa le Tomcat (Linux vagy Mac OS)   `unit description in lists` 
vagy (Windows)   `tomcat\\ bin\\ shutdown.bat ` 

Linux, használat `ps-ef | grep tomcat` előtt és után `shutdow.sh` hogy megbizonyosodjon arról, hogy a macskafolyamat leállt.
A folyamatot a leállítás előtt kell felsorolni, és végül a leállítás után nem.
Eltarthat egy-két percig. ERDDAP™ hogy teljesen bezárják. Légy türelmes. Vagy ha úgy tűnik, nem áll meg magától, használd:
   `kill -9 <processID> ` 
* Kezdje Tomcat (Linux vagy Mac OS)   `unit description in lists` vagy (Windows)   `tomcat\\ bin\\ startup.bat` 

## Is ERDDAP™ Futni?{#is-erddap-running} 

A böngésző segítségével próbálja megtekinteni http://www.YourServer.org/erddap/status.html.
 
 ERDDAP™ Az adatok betöltése nélkül indul. Az adatbázisok háttérszálba vannak betöltve, így elérhetőkké válnak.

### Hibaelhárítás{#troubleshooting} 

* Ha egy felhasználó kéri, az Apache-ba megy. (a Linux és Mac OS számítógépeken) aztán Tomcat, akkor ERDDAP™ .
* Látod, mi jön Apache-ba. (és kapcsolódó hibák) az Apache naplófájlokban.
*    [Te&#33;](/docs/server-admin/additional-information#tomcat-logs) Látod mi jön Tomcat-ba (és kapcsolódó hibák) 
a Tomcat naplófájlokban ( `tomcat / log / catalina.out` és egyéb fájlok abban a könyvtárban) .
*    [Te&#33;](/docs/server-admin/additional-information#log) látni, hogy mi jön ERDDAP , diagnosztikai üzenetek ERDDAP ,
és hibaüzenetek ERDDAP , a ERDDAP™   ` <bigParentDirectory> / naplók / log.txt` akta.
* Tomcat nem indul ERDDAP™ amíg Tomcat nem kap egy kérelmet ERDDAP™ . Így láthatja a Tomcat naplófájlok, ha
indítás ERDDAP™ vagy ha a kísérlethez hibaüzenet kapcsolódik.
* Mikor ERDDAP™ start up, it renas the old ERDDAP™ log.txt fájl ( `logArchivedA <CurrentTime> .txt` ) és létrehoz egy új log.txt fájlt.
Tehát, ha `log.txt` A fájl régi, ez egy jel, hogy ERDDAP™ nem kezdte újra. ERDDAP™ naplóadatokat ír egy pufferbe
és csak írja a pufferet a naplófájl rendszeres, de lehet kényszeríteni ERDDAP™ a puffernek a naplófájlba történő írásához
     ` /erddap/status.html ` .

### Probléma: régi változata Java  {#trouble-old-version-of-java} 

Ha a Java Ez túl öreg ahhoz, hogy ERDDAP , ERDDAP™ nem fut, és látni fogsz egy hibaüzenetet Tomcat naplófájljában, mint

```
Exception in thread "main" java.lang.UnsupportedClassVersionError:
_some/class/name_: Unsupported major.minor version _someNumber_
```

A megoldás az, hogy frissítse a legújabb változata a Java és győződjön meg róla, hogy Tomcat használja.

### Probléma: az első lassú beállítás{#trouble-slow-startup-first-time} 

Tomcat kell csinálni egy csomó munkát az első alkalommal egy alkalmazás, mint ERDDAP™ megkezdődött, nevezetesen ki kell csomagolnia `Erddap. War` fájl
 (ami olyan, mint a .zip fájl) . Egyes szervereken, az első kísérlet, hogy megtekintse ERDDAP™ standok (30 másodperc?) Amíg ez a munka be nem fejeződik.
Más szervereken az első kísérlet azonnal megbukik. De ha vársz 30 másodpercet, és újra megpróbálod, sikerülni fog, ha ERDDAP™ helyesen szerelték fel.

Erre nincs megoldás. Egyszerűen így működik a Tomcat. De ez csak akkor fordul elő az első alkalommal, miután telepít egy új változata ERDDAP™ .

## Kapcsold le és indítsd újra.{#shut-down-and-restart} 

A jövőben, hogy bezárják (és újraindítás)   ERDDAP™ Látod? [Hogyan lehet bezárni és visszaállítani Tomcat és ERDDAP ](/docs/server-admin/additional-information#shut-down-and-restart) .

## Baj van?{#trouble} 

Problémák telepítése Tomcat vagy ERDDAP™ # See our [szakasz a kiegészítő támogatás megszerzéséről](/docs/intro#support) .

## Új verziók e-mail bejelentése ERDDAP  {#email-notification-of-new-versions-of-erddap} 

Ha szeretne kapni egy e-mailt, amikor egy új változata ERDDAP™ rendelkezésre áll vagy más fontos ERDDAP™ bejelentések,
csatlakozhat a ERDDAP™ A bejelentések listája [Tessék.](https://groups.google.com/g/erddap-announce) . Ez a lista átlagosan egy e-mail háromhavonta.

## Egyéni{#customize} 

*  [Testreszabása ERDDAP™ hogy kiemelje a szervezet (nem NOAA   ERD ) .](#customize) 
* Változtassa meg a zászlót, hogy megjelenik a tetején az összes ERDDAP™ html oldalak szerkesztésével ` <startBodyHtml5> ` Címke a ` datasets.xml ` akta.
(Ha nincs, másolja az alapértelmezett ERDDAP™ s `tomcat / webapps / erddap / WEB- INF / class / gov / noaa / pfel / erddap / util / messages.xml` fájl
be ` datasets.xml ` és szerkeszteni.) Például:
  * Más kép használata (azaz a szervezet logója) .
  * Változtasd meg a háttér színét.
  * Változás " ERDDAP™ "to" _ YourOrganization _ 's ERDDAP™ "
  * A tudományos adatokhoz való könnyebb hozzáférés módosítása a _ YourOrganization _ 'adataihoz való könnyebb hozzáférés felé.
  * Változtassa meg a "által hozott" linkeket, hogy linkek a szervezet és a finanszírozási források.
* A honlap bal oldalán található információk módosítása a ` <theShortDescriptionHtml> ` Címke a ` datasets.xml ` akta.
(Ha nincs, másolja az alapértelmezett ERDDAP™ s `tomcat / webapps / erddap / WEB- INF / class / gov / noaa / pfel / erddap / util / messages.xml` fájl
be ` datasets.xml ` és szerkeszteni.) Például:
  * Írja le, mit csinál a szervezet és / vagy csoport.
  * Írja le, milyen adatok ERDDAP™ Van.
  * Ahhoz, hogy változtassa meg az ikon jelenik meg a böngésző fülek, tegye a szervezet favicon.ico `tomcat / content / erddap / images /` .
Lásd: https://en.wikipedia.org/wiki/Favicon.
 
