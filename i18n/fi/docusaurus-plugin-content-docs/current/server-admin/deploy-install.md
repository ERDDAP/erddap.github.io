---
sidebar_position: 1
---

# Asenna
Miten tehdä ensimmäinen asetukset ERDDAP™ Palvelimen

 ERDDAP™ voi suorittaa millä tahansa palvelimella, joka tukee Java ja Tomcat (ja muut sovelluspalvelimet kuten Jetty, mutta emme tue niitä) .
 ERDDAP™ on testattu Linuxilla (Myös Amazonin AWS:ssä) , Mac, ja Windows tietokoneet.

*  **Docker** -- Tarjoamme [ ERDDAP™ Docker-säiliössä](https://hub.docker.com/r/erddap/erddap) 
ja IOOS tarjoaa nyt [Pikakäynnistysopas ERDDAP™ Docker-kontissa](https://ioos.github.io/erddap-gold-standard/index.html) .
Se on standardi. ERDDAP™ Asennus Docker-säiliössä.
Docker Compose tarjoaa helppoja tapoja perustaa ssl ja seuranta, Lue lisää ulos [Docker-asiakirjat](https://github.com/ERDDAP/erddap/blob/main/DOCKER.md) .
Jos käytät jo Docker, luultavasti mieluummin Docker versio.
Jos etsit ajaa pilvipalvelut luultavasti mieluummin Docker versio.
*  **Amazon** -- Jos asennat ERDDAP™ Amazon Web Services EC2:n instanssista, katso tämä [Amazonin verkkosivujen yleiskatsaus](/docs/server-admin/additional-information#amazon) Ensin.
*  **Linux ja Macs** -- ERDDAP™ toimii hyvin Linux ja Mac tietokoneita. Katso alla olevat ohjeet.
*  **Ikkunat** -- Windows sopii testaus ERDDAP™ ja henkilökohtaiseen käyttöön (Katso alla olevat ohjeet) ,
mutta emme suosittele käyttää sitä julkisesti ERDDAP™ Läsnäolo. Suoritetaan ERDDAP™ Windows voi olla ongelmia:
erityisesti ERDDAP™ tiedostoja ei voida poistaa ja/tai nimetä uudelleen nopeasti. Tämä johtuu todennäköisesti antivirus ohjelmisto
   (Esimerkiksi, McAfee ja Norton) Joka tutkii virusten tiedostoja. Jos törmäät tähän ongelmaan
(jota voi nähdä virheilmoituksilla [log.txt](/docs/server-admin/additional-information#log) tiedosto kuten
"Ei voitu poistaa ...," virustorjuntaohjelmiston asetusten muuttaminen voi osittain lievittää ongelmaa. Tai harkitse Linux- tai Mac-palvelimen käyttöä.

 **Standardi ERDDAP™ Linux-, Mac- ja Windows-tietokoneiden asennusohjeet ovat:** 

0. Varmista, että kaikki riippuvuudet on asennettu. muut kuin Windows-koneet (Linux ja Mac) Tarvitset Csh:tä.

##  Java  {#java} 

1.  [For ERDDAP™ v2.29.0+, asennettu Java 25.](#java) 
Turvallisuussyistä on lähes aina parasta käyttää uusimman version Java 25.
Lataa ja asenna uusin versio
    [Adoptium's OpenJDK (Temuriini) 25 (LTS) ](https://adoptium.net/temurin/releases/?version=25) .
Asennuksen todentamiseksi suorita `/javaJreBinHakemisto/java -versio` , esimerkiksi
    `/usr/local/jdk-25.0.1+8/jre/bin/java -versio` .

    ERDDAP™ toimii Java muista lähteistä, mutta suosittelemme Adoptium koska se on tärkein, yhteisön tukema,
vapaa (kuten olut ja puhe) versio Java 25, joka tarjoaa pitkäaikaista tukea (ilmainen päivityksiä monta vuotta viimeisen alkuperäisen julkaisun) .
Turvallisuussyistä voit päivittää ERDDAP ' s versio Java säännöllisesti uusina versioina Java 25 tulee saataville Adoptiumista.

    ERDDAP™ on testattu ja käytetty laajasti 25, ei muita versioita. Eri syistä emme testaa eikä tue muita versioita Java .
     
## Tomcat{#tomcat} 

2.  [Perustaminen](#tomcat)   [Tomcat](https://tomcat.apache.org) . Tomcat on yleisimmin käytetty Java Sovelluspalvelin
joka on Java käyttöjärjestelmän verkkopalvelujen ja Java palvelinohjelmisto, kuten ERDDAP™ .
Se on ilmainen ja avoin lähdekoodi ohjelmisto (FOSS) .

Voit käyttää toista Java Sovelluspalvelin (esim.) Mutta testaamme vain Tomcatia.

   * Lataa Tomcat ja pura se palvelimelle tai tietokoneelle.
Turvallisuussyistä on lähes aina parasta käyttää Tomcat 10:n viimeisintä versiota. (versio 9 ja alla ei voida hyväksyä) 
joka on suunniteltu toimimaan Java 25 tai uudempi. Seuraavassa Tomcat-hakemistossa käytetään nimeä `tomcat` .

Varoitus&#33; Jos sinulla on jo Tomcat jonkin muun verkkosovelluksen parissa (erityisesti THREDDIT) , suosittelemme, että asennat ERDDAP™ in
      [toinen Tomcat](/docs/server-admin/additional-information#second-tomcat) , koska ERDDAP™ tarvitsee erilaisia Tomcat-asetuksia
eikä pitäisi joutua kamppailemaan muiden muistisovellusten kanssa.

     * Linuxissa... [lataa "Core" "tähti .gz " Tomcat distribution](https://tomcat.apache.org/download-10.cgi) Ja pura se.
Suosittelemme purkamaan sen. `/usr/paikallinen` .
     * On Mac, Tomcat on luultavasti jo asennettu `Kirjasto/Tomcat` , mutta pitäisi päivittää se uusimpaan versioon Tomcat 10.
Jos lataat sen, [lataa "Core" "tähti .gz " Tomcat distribution](https://tomcat.apache.org/download-10.cgi) ja purkaa sen `Kirjasto/Tomcat` .
     * Windowsissa voit [lataa "Core" "zip" Tomcat jakelu](https://tomcat.apache.org/download-10.cgi) 
        (joka ei sotke Windowsin rekisteriä ja jota ohjaat DOS-komentoriviltä) ja purkaa sen asianmukaiseen hakemistoon.
        (Kehitys, käytämme "Core" "zip" jakelu. Teemme... `/ohjelmat` hakemisto ja purkaa se siellä.) 
Tai voit ladata "Core" "64-bittinen Windows zip" jakelun, joka sisältää enemmän ominaisuuksia.
Jos jakelu on Windows asentaja, se todennäköisesti laittaa Tomcat esimerkiksi, `/Ohjelmatiedostot/apache-tomcat-10.0.23` .
             
### server.xml{#serverxml} 

*  [server.xml](#serverxml) - `tomcat/conf/server.xml` tiedosto, on kaksi muutosta, jotka sinun pitäisi tehdä kuhunkin kahdesta ` <Connector> ` tunnisteet
   (yksi `&lt;Connector port="8080"` ja yksi `&lt;Conector port="8443"` ) .
   1.  (Suositeltava) Lisää `yhteys Aikakatkaisu` parametriarvo, ehkä 300000 (millisekuntia, eli 5 minuuttia) .
   2.  (Suositeltava) Lisää uusi parametri: `rento QueryChars="[] | "` . Tämä on valinnainen ja hieman vähemmän turvallinen,
mutta poistaa tarvetta käyttäjien prosent-encode nämä merkit, kun ne esiintyvät parametrit käyttäjän pyynnön URL.
             
### sisältö.xml{#contentxml} 

* context.xml -- Resources Cache - In `tomcat/conf/context.xml` , juuri ennen ` </Context> ` tunniste, vaihda resurssitagia
   (tai lisää se, jos se ei ole jo olemassa) asettaa välimuistiMaxSize parametri 80000:
  ```
  <Resources cachingAllowed="true" cacheMaxSize="80000" />
  ```
Tämä välttää lukuisia varoituksia Catalina.out, että kaikki alkaa
  ```
  WARNING [main] org.apache.catalina.webresources.Cache.getResource Unable to add the resource at [/WEB-INF/classes/...]
  ```
         
### Apache aikakatkaisu{#apache-timeout} 

* Linuxin tietokoneilla, vaihda Apache aikakatkaisuasetukset niin, että aikaa vievät käyttäjäpyynnöt eivät aikakatkaisu
   (ja mikä usein näyttää "Proxy" tai "Bad Gateway" virhe) . Kuten juurikäyttäjä:
  * Muokkaa apassia ` http d.conf` tiedosto (yleensä `/ecc http d/conf/` ) :
    * Muuta nykyistä ` <Timeout> ` asetus (tai lisää yksi tiedoston loppuun) 3600 (sekuntia) , sijasta oletus 60 tai 120 sekuntia.
    * Muuta nykyistä ` <ProxyTimeout> ` asetus (tai lisää yksi tiedoston loppuun) 3600 (sekuntia) , sijasta oletus 60 tai 120 sekuntia.
  * Käynnistä apassi uudelleen: `/usr/sbin/apachectl -k sulokas`   (mutta joskus se on eri hakemistossa) .

### Turvallisuus{#security} 
         
* Turvallisuussuositus: ks. [nämä ohjeet](https://tomcat.apache.org/tomcat-10.0-doc/security-howto.html) parantaa
Tomcat asennus, erityisesti julkisille palvelimille.
         
* Julkinen ERDDAP™ installaatiot Linux ja Macs, on parasta perustaa Tomcat (ohjelma) käyttäjäksi `tomcat` 
   (erillinen käyttäjä, jolla on rajoitetut oikeudet ja [ei salasanaa](https://unix.stackexchange.com/questions/56765/creating-an-user-without-a-password) ) .
Näin ollen vain super käyttäjä voi siirtyä toimimaan käyttäjän `tomcat` . Tämä tekee hakkerit mahdotonta kirjautua palvelimeen käyttäjänä `tomcat` .
Ja joka tapauksessa, sinun pitäisi tehdä siitä niin, että `tomcat` käyttäjällä on erittäin rajalliset oikeudet palvelimen tiedostojärjestelmässä (lue+write+execute-oikeudet
(DE-III) `apache-tomcat` kansiopuu ja ` <bigParentDirectory> ` ja luku-vain oikeudet hakemistot kanssa tietoja ERDDAP™ on saatava käyttöönsä).
  * Voit luoda `tomcat` käyttäjätili (jolla ei ole salasanaa) käyttämällä komentoa:
    ```
    sudo useradd tomcat -s /bin/bash -p '*'
    ```
  * Voit siirtyä käyttäjäksi töihin `tomcat` käyttämällä komentoa
    ```
    sudo su - tomcat
    ```
     (Se pyytää sinulta superkäyttäjän salasanan luvan tehdä tämän.) 
    * Voit lopettaa työskentelyn käyttäjänä tomcat komennolla
    ```
    exit
    ````
    * Tehkää loput Tomcat ja ERDDAP™ käyttöohjeet `tomcat` . Myöhemmin, ajaa `startup.sh` sekä `Sammutus.sh` skriptit käyttäjänä `tomcat` 
jotta Tomcatilla on lupa kirjoittaa lokitiedostoihinsa.
    * Purettuaan Tomcatin, `apache-tomcat` kansio:
      * Vaihda apache-tomcat-hakemistopuun omistus tomcat-käyttäjäksi.
        ```
        chown -R tomcat apache-tomcat-10.0.23
        ```
         (mutta korvata todellinen nimi Tomcat hakemiston) .
      * Muuta "ryhmä" tomcatiksi, käyttäjätunnukseksesi tai pienen ryhmän nimeksi, johon kuuluu tomcat ja kaikki Tomcat/ ERDDAP :
        ```
        chgrp -R yourUserName apache-tomcat-10.0.23
        ```
      * Muuta oikeuksia niin, että Tomcat ja ryhmä ovat lukeneet, kirjoittaneet, suorittaneet oikeudet:
        ```
        chmod -R ug+rwx apache-tomcat-10.0.23
        ```
      * Poista "toisen" käyttäjän oikeudet lukea, kirjoittaa tai suorittaa:
        ```
        chmod -R o-rwx apache-tomcat-10.0.23
        ```
Tämä on tärkeää, koska se estää muita käyttäjiä lukemasta mahdollisesti arkaluonteisia tietoja ERDDAP™ Aseta tiedostot.

### Muisti{#memory} 

Aseta Tomcatin ympäristömuuttujat

* Linuxissa ja Macissa:
Luo tiedosto `tomcat/bin/setenv.sh`   (tai Red Hat Enterprise Linuxissa \\[ RHEL \\] , muokkaa `~tomcat/conf/tomcat10.conf` ) asettaa Tomcat'n ympäristömuuttujat.
Tätä tiedostoa käytetään `tomcat/bin/startup.sh` sekä `Sammutus.sh` . Tiedoston pitäisi sisältää jotain:
  ```
  export JAVA_HOME=/usr/local/jdk-25.0.1+8
  export JAVA_OPTS='-server -Djava.awt.headless=true -Xmx1500M -Xms1500M'
  export TOMCAT_HOME=/usr/local/apache-tomcat-10.0.23
  export CATALINA_HOME=/usr/local/apache-tomcat-10.0.23
  ```
   (mutta korvata hakemiston nimet tietokoneen) .
   (Jos olet aiemmin valinnut `JRE HOME` Voit poistaa sen.) 
Macsissa ei varmaan tarvitse asettaa. `JAVA HOME` .

* Windowsissa:
Luo tiedosto `tomcat\bin\\setenv.bat` asettaa Tomcat'n ympäristömuuttujat.
Tätä tiedostoa käytetään `tomcat\bin\\ startup.bat` sekä ` shutdown.bat ` .
Tiedoston tulee sisältää jotain:
  ```
  SET "JAVA_HOME=\\someDirectory\\jdk-25.0.1+8"
  SET "JAVA_OPTS=-server -Xmx1500M -Xms1500M"
  SET "TOMCAT_HOME=\\Program Files\\apache-tomcat-10.0.23"
  SET "CATALINA_HOME=\\Program Files\\apache-tomcat-10.0.23"
  ```
   (mutta korvata hakemiston nimet tietokoneen) .
Jos tämä on vain paikalliseen testaukseen, poista "-palvelin."
   (Jos olet aiemmin valinnut `JRE HOME` Voit poistaa sen.) 

• `- Xmx` sekä `- Xms` muistiasetukset ovat tärkeitä, koska ERDDAP™ Toimii paremmin enemmän muistia.
Aseta aina `- Xms` samaan arvoon kuin `- Xmx` .

* 32 bittisille käyttöjärjestelmille ja 32 bittisille Java :
64 bittiä Java on paljon parempi kuin 32 bittiä Java , mutta 32 bittiä Java toimii niin kauan kuin palvelimella ei ole kiire.
Mitä enemmän fyysistä muistia palvelimella, sitä parempi: 4+ GB on todella hyvä, 2 GB on kunnossa, vähemmän ei suositella.
32-bittisellä Java , vaikka runsaasti fyysistä muistia, Tomcat ja Java Ei juokse, jos yrität asettaa `- Xmx` paljon yli 1500 M (1200M joissakin tietokoneissa) .
Jos palvelimellasi on alle 2GB muistia, vähennä `- Xmx` arvo (in 'M'egaBytes) 1/2 tietokoneen fyysisestä muistista.

* 64-bittisille käyttöjärjestelmille ja 64-bittisille Java :
64 bittiä Java toimii vain 64-bittisessä käyttöjärjestelmässä.
  * Kun Java 8, sinun täytyy lisätä `- d64` Tomcatille `CATALINA OPTS` parametri `setenv.bat` .
  * Kun Java 21, valitse 64 bittiä Java kun lataat version Java merkintä "64 bittiä."

64-bittisellä Java , Tomcat ja Java voi käyttää hyvin korkea `- Xmx` sekä `- Xms` asetukset. Mitä fyysisempi muisti palvelimella, sen parempi.
Yksinkertaistettu ehdotus: suosittelemme asettaa `- Xmx` sekä `- Xms` - (in 'M'egaBytes) 1/2 (tai vähemmän) tietokoneen fyysisen muistin.
Katsotaan, onko Tomcat... Java ja ERDDAP™ ovat todellakin käynnissä 64 bitin tilassa etsimällä "bittiä," in ERDDAP 's Daily Report email
tai `bigPentDirectory/logs/ [log.txt](/docs/server-admin/additional-information#log) ` tiedosto ( `bigPentDirectory` on määritelty [setup.xml](#setupxml) ) .

#### Roskakokoelma{#garbage-collection} 

* In ERDDAP™ 's [log.txt](/docs/server-admin/additional-information#log) tiedosto, näet monia "GC (Kohdentaminen) "Viestit.
Tämä ei yleensä ole ongelma. Se on usein viesti normaalisti toimivalta Java Sanotaan, että se juuri lopetti pienen roskan.
kokoelma koska se loppui tila Eeden (komission Java kasa hyvin nuoria esineitä) Yleensä viesti näyttää sinulle
   `MuistiKäytäEnnen-&gt;muistin käyttöä jälkeen` Jos nuo numerot ovat lähellä toisiaan, roskakokoelma ei ollut tuottoisa.
Viesti on vain merkki ongelmista, jos se on hyvin usein (muutaman sekunnin välein) , ei tuottava, ja määrä ovat suuria ja ei kasva,
jotka yhdessä osoittavat, että Java tarvitsee enemmän muistia, kamppailee vapauttaakseen muistia, eikä pysty vapauttamaan muistia.
Tämä voi tapahtua aikana stressaavaa aikaa, sitten mennä pois. Mutta jos se jatkuu, se on merkki ongelmista.
* Jos näet `Java.lang.OutMuistiError` pa ERDDAP™ 's [log.txt](/docs/server-admin/additional-information#log) tiedosto,
Katso [OutOfMemoryError](/docs/server-admin/additional-information#outofmemoryerror) vinkkejä siitä, miten diagnosoida ja ratkaista ongelmia.
         
### Lupa{#permissions} 

*  [Linux ja Macs, vaihda oikeudet](#permissions) kaikista `*.sh` tiedostot `tomcat/bin/` omistajan suoritettavaksi:
  ```
  chmod +x *.sh
  ```

### Kirjasimet{#fonts} 

*  [Kuvien kirjasimet:](#fonts) Pidämme enemmän vapaista [DejaVu-fontit](https://dejavu-fonts.github.io/) toiselle Java Fontteja.
Näiden fonttien käyttäminen on erittäin suositeltavaa, mutta sitä ei tarvita.

Jos et käytä DejaVu-fontteja, sinun on vaihdettava fonttiFamily-asetukset setup.xml:iin ` <fontFamily> SansSerif </fontFamily> ` ,
joka on saatavilla kaikkien Java jakelu. Jos valitset ` <fontFamily> ` sellaisen kirjasimen nimeen, joka ei ole käytettävissä, ERDDAP™ ei lataa
ja tulostaa listan saatavilla olevista kirjasimista `log.txt` Tiedosto. Sinun täytyy käyttää yhtä niistä fonteista.

Jos haluat käyttää DejaVu-fontteja, varmista ` <fontFamily> ` asetus setup.xml on ` <fontFamily> DejaVu Sans </fontFamily> ` .

Asenna DejaVu-fontit lataamalla [DejaVuFontit .zip ](/DejaVuFonts.zip)   (5,522,795 tavua, MD5=33E1E61FAB06A547851ED308B4FFEF42) 
ja avaa kirjasintiedostot väliaikaiseen hakemistoon.

  * Linuxissa:
    * Linux Adoptium Java jakelut, ks. [nämä ohjeet](https://blog.adoptopenjdk.net/2021/01/prerequisites-for-font-support-in-adoptopenjdk/) .
    * Muut Java jakelut: Kuten `tomcat` käyttäjä, kopioi kirjasintiedostot `$JAVA HOME/lib/fontit` Niin Java Löydät fontit.
Muista: jos/kun myöhemmin päivittää uudempaan versioon Java Sinun täytyy asentaa fontit uudelleen.
  * Macs: jokaista kirjasintiedostoa varten kaksoisnapsauta sitä ja napsauta sitten Install Font.
  * Windows 7 ja 10: Windows Explorer, valitse kaikki kirjasintiedostot. Klikkaa oikealle. Klikkaa Asenna.
             
### Testi Tomcat{#test-tomcat} 

* Testaa Tomcatin asennusta.
  * Linux:
    * Käyttäjänä "Tomcat," suorita `tomcat/bin/startup.sh` .
    * Näytä verkko- osoite + ":8080/" selaimessasi (esim. [ http://coastwatch.pfeg.noaa.gov:8080/ ](http://coastwatch.pfeg.noaa.gov:8080/) ) .
  * Mac (Suorita tomcat järjestelmän hallinnoijana) :
    * Juokse `tomcat/bin/startup.sh` .
    * Näytä verkko- osoite + ":8080/" selaimessasi (esim. [ http://coastwatch.pfeg.noaa.gov:8080/ ](http://coastwatch.pfeg.noaa.gov:8080/) ) .
Huomaa, että Tomcat on oletusarvoisesti vain sinun käytettävissäsi. Se ei ole julkisesti saatavilla.
  * Windows localhost:
    * Klikkaa Tomcat-kuvaketta oikealla painikkeella ja valitse "Käynnistä palvelu."
    * Näytä [ http://127.0.0.1:8080/ ](http://127.0.0.1:8080/) , tai ehkä [ http://localhost:8080/ ](http://localhost:8080/) Selaimessasi. Huomaa, että Tomcat on oletusarvoisesti vain sinun käytettävissäsi. Se ei ole julkisesti saatavilla.

Näkisitpä Tomcat-sivun.

Jos tulee ongelmia, katso Tomcat-lokitiedostoa osoitteessa `tomcat/logs/catalina.out` .

### Ongelmia Tomcatin kanssa?{#troubles-with-the-tomcat-installation} 

* Linuxissa ja Macissa, jos et tavoita Tomcatia tai ERDDAP™   (Tai ehkä et tavoita heitä tietokoneelta palomuurin ulkopuolelta.) ,
Voit testata, kuunteleeko Tomcat porttia 8080 kirjoittamalla (juurina) palvelimen komentorivillä:

  ```
  netstat -tuplen | grep 8080
  ```

Sen pitäisi palauttaa yksi rivi jollain:

  ```
  tcp 0 0 :::8080 :::* LISTEN ## ##### ####/java
  ```

   (jossa `#` on jokin numero) , joka osoittaa, että `Java` prosessi (Oletettavasti Tomcat) Kuuntelee satamaa "8080" tcp-liikenteessä.
Jos mitään linjoja ei palautettu, jos linja on merkittävästi erilainen tai jos kaksi tai useampia linjoja palautettiin, voi olla ongelma porttiasetuksissa.

* Katso Tomcat-lokitiedosto `tomcat/logs/catalina.out` . Tomcat ongelmia ja joitakin ERDDAP™ Käynnistysongelmat ovat lähes aina siellä.
Tämä on yleistä, kun aloitat ERDDAP™ .

* Katso [Tomcat](https://tomcat.apache.org/) sivusto tai etsiä web apua, mutta kerro meille ongelmista oli ja ratkaisuja löysit.

* Katso [jakso lisätuen saamisesta](/docs/intro#support) .
             
###  ERDDAP™ Sisältö{#erddap-content} 
3.   [Perusta `tomcat/pitoisuus/erddap` asetustiedostot.](#erddap-content) 
Lataa Linuxista, Macista ja Windowsista [erddapContent .zip ](https://github.com/ERDDAP/erddapContent/releases/download/content1.0.1/erddapContent.zip) 
ja avaa se sisään `tomcat` kansio, luonti `tomcat/pitoisuus/erddap` .

Versio 1.01, 20683 tavua, MD5=98a8099e7e674da59fe35e9c96efa7b5, päivätty 2025-06-02   

#### Muu kansio{#other-directory} 

Red Hat Enterprise Linuxille (RHEL) tai muissa tilanteissa, joissa et saa muokata Tomcat-hakemistoa tai missä haluat/tarpeesi
Laittaa ERDDAP™ sisältöhakemisto jossain muussa paikassa jostain muusta syystä (Esimerkiksi, jos käytät Jetty sijasta Tomcat) ,
unzip `erddapContent .zip ` haluttuun kansioon (joista ainoastaan `tomcat` käyttäjällä on pääsy) ja asettaa ` erddapContentDirectory ` järjestelmän omaisuus
 (esim. ` erddapContentDirectory  =~tomcat/content/erddap ` ) Niin ERDDAP™ löytää tämän uuden sisältöhakemiston.

### setup.xml{#setupxml} 

*  [Lue kommentit `tomcat/content/erddap/setup.xml` ](#setupxml) ja tehdä pyydetyt muutokset. setup.xml on tiedosto kaikki asetukset, jotka määrittävät miten ERDDAP™ Käyttäydy kunnolla.

Alun asetukset:
      *  ` <bigParentDirectory> ` 
      *  ` <emailEverythingTo> ` 
      *  ` <baseUrl> ` 
      *  ` <email...> ` asetukset
      *  ` <admin...> ` asetukset
      *  ` <baseHttpsUrl> `   (Kun olet valmis https ) 

Kun luot bigPentDirectory, bigPentDirectory:

    * Tee `tomcat` käyttäjä omistaja `bigPentDirectory` :
      ```
      chown -R tomcat bigParentDirectory
      ```
    * Muuta "ryhmä" tomcatiksi, käyttäjätunnukseksesi tai pienen ryhmän nimeksi, johon kuuluu tomcat ja kaikki Tomcat/ ERDDAP :
      ```
      chgrp -R yourUserName bigParentDirectory
      ```
    * Muuta oikeuksia niin, että Tomcat ja ryhmä ovat lukeneet, kirjoittaneet, suorittaneet oikeudet:
      ```
      chmod -R ug+rwx bigParentDirectory
      ```
    * Poista "toisen" käyttäjän oikeudet lukea, kirjoittaa tai suorittaa. Tämä on tärkeää, jotta voidaan estää lukemasta mahdollisesti arkaluonteisia tietoja
in ERDDAP™ lokitiedostoja ja tiedostoja, joissa on tietoa yksityisistä tiedostoista.
      ```
      chmod -R o-rwx bigParentDirectory
      ```

### Ympäristömuuttujat{#environment-variables} 

alkaen ERDDAP™ v2.13 ERDDAP™ ylläpitäjät voivat ohittaa minkä tahansa arvon setup.xml määrittelemällä ympäristömuuttuja
nimetty ` ERDDAP Nimi` ennen juoksemista ERDDAP™ . Esimerkiksi käyttö ` ERDDAP BaseUrl` Ohittaa ` <baseUrl> ` arvo.
Tämä voi olla kätevää käytettäessä ERDDAP™ Kanssa säiliö kuten Docker, koska voit laittaa vakioasetukset setup.xml
ja toimittaa sitten erityisasetukset ympäristömuuttujien kautta. Jos annat salaisia tietoja ERDDAP™ tämän menetelmän avulla
Varmista, että tiedot pysyvät salaisina. ERDDAP™ lukee ympäristömuuttujia vain kerran alusta kohti,
ensimmäinen sekunti startup, joten yksi tapa käyttää tätä on: asettaa ympäristömuuttujat, aloittaa ERDDAP ,
Odota ERDDAP™ Aloitetaan ja poistetaan ympäristömuuttujat.

###  datasets.xml  {#datasetsxml} 

* Lue kommentit [ **Yhteistyö datasets.xml Tiedosto** ](/docs/server-admin/datasets) Myöhemmin, kun olet saanut ERDDAP™ käynnissä
ensimmäistä kertaa (yleensä vain oletustiedostot) , voit muokata XML in `tomcat/sisältö/erddap/ datasets.xml ` 
määrittää kaikki tiedostot haluat oman ERDDAP™ Palvella. Täällä vietät suurimman osan ajastasi.
kun ERDDAP™ ja myöhemmin ERDDAP™ .

Voit nähdä esimerkin [ datasets.xml GitHubista](https://github.com/ERDDAP/erddap/blob/main/development/jetty/config/datasets.xml) .
     
*  (Epätodennäköistä.) Nyt tai (hieman todennäköisemmin) tulevaisuudessa, jos haluat muokata erddapin CSS-tiedostoa, kopioi
   `tomcat/content/erddap/images/erddapStart2.css` - `tomcat/content/erddap/images/erddap2.css` ja sitten tehdä muutoksia siihen.
Muutokset `erddap2.css` tulee voimaan vain, kun ERDDAP™ Käynnistetään uudelleen ja vaaditaan usein myös käyttäjää tyhjentämään selaimen välimuistitiedostot.
     
 ERDDAP™ ei toimi oikein, jos setup.xml tai datasets.xml tiedosto ei ole hyvin muotoiltu XML-tiedosto. Kun olet editoinut näitä tiedostoja,
On hyvä ajatus tarkistaa, että tulos on hyvin muotoiltu XML liittämällä XML-teksti XML-tarkistuslaite kuten [xmlvalidointi](https://www.xmlvalidation.com/) .
     
### Asenna erddap.war-tiedosto{#install-the-erddapwar-file} 

4. Linuxissa, Macissa ja Windowsissa   lataa [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)  `tomcat/webaps` :

Versio 2.31.5, 720,290,032 tavua, SHA256=a4b70f8084ac099d2b0fa4baccb9ccef28b21dd35af8495b6075981adffbd2af4, päivätty 2026-12-18  

.war tiedosto on suuri, koska se sisältää korkean resoluution rannikkoviiva, raja, ja korkeus merenpinnasta tietoja tarvitaan karttojen luomiseen.

Edelliset versiot ovat saatavilla osoitteessa [GitHub Julkaisut sivu](https://github.com/ERDDAP/erddap/releases) .

### Määrittele välityspalvelin (Käyttö)  {#proxy} 

 ERDDAP™ käytetään tyypillisesti webserver käänteisen välityspalvelimen takana, jotta sitä voidaan palvella vakio-HTTP-porteissa (80 ja 443) .
SSL/TLS terminointi on usein handed webserver välityspalvelin kerros samoin. Yksityiskohdat riippuvat kunkin käyttöönoton vaatimuksista.

#### Apassi{#apache} 

1. Varmista, että `mod proxy` sekä `mod proxy  http ` on lastattu:

```
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
```

2. Muokkaa nykyistä ` <VirtualHost> ` tunniste (jos) , tai lisätä yksi lopussa tiedoston:
```
<VirtualHost *:80>
   ServerName YourDomain.org
   ProxyRequests Off
   ProxyPreserveHost On
   ProxyPass /erddap http://localhost:8080/erddap
   ProxyPassReverse /erddap http://localhost:8080/erddap
</VirtualHost>
```

Jos ERDDAP™ palvelee muulla kuin polulla `/erddap` , asettaa myös `X-etuliite` otsikko
polkusegmentti  ennen  `/erddap` . ERDDAP™ Palveltiin
 `/subpath/erddap` :

```
RequestHeader set X-Forwarded-Prefix /subpath
```

3. Käynnistä apassi uudelleen: `/usr/sbin/apachectl -k sulokas`   (mutta joskus se on eri hakemistossa) .
         
#### NGINX{#nginx} 

Aseta nginx config-tiedostossa otsikot:
```
proxy_set_header Host              $http_host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header REMOTE_ADDR       $remote_addr;
proxy_set_header HTTP_CLIENT_IP    $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

Jos ERDDAP™ palvelee muulla kuin polulla `/erddap` , asettaa myös `X-etuliite` otsikko
polkusegmentti  ennen  `/erddap` . ERDDAP™ Palveltiin
 `/subpath/erddap` :

```
proxy_set_header X-Forwarded-Prefix /subpath
```


Saadakseen NGINX ja ERDDAP™ toimii oikein https , sinun täytyy laittaa seuraava snippet sisällä Tomcat palvelimen.xml ` <Host> ` lohko:
```
<Valve className="org.apache.catalina.valves.RemoteIpValve"
  remoteIpHeader="X-Forwarded-For"
  protocolHeader="X-Forwarded-Proto"
  protocolHeaderHttpsValue="https" />
```
     
### Käynnistä Tomcat{#start-tomcat} 

*  (En suosittele Tomcat Web -sovelluspäällikköä. Jos et täysin sammuta ja käynnistä Tomcatia, sinulla on ennemmin tai myöhemmin PermGen-muistiongelmia.) 
*  (Linuxissa tai Mac OS:ssä, jos olet luonut erityisen käyttäjän Tomcatia varten, esim. Tomcat, muista tehdä seuraavat vaiheet käyttäjänä.) 
* Jos Tomcat on jo käynnissä, sulje Tomcat (Linux tai Mac OS)   `tomcat/bin/shutdown.sh` 
tai (Windowsissa)   `tomcat\bin\\ shutdown.bat ` 

Linuxiin, käytä `ps-ef | grep tomcat` ennen ja jälkeen `Sammutus.sh` Varmistan, että Tomcat-prosessi on loppunut.
Prosessi olisi lueteltava ennen sulkemista, eikä sitä lopulta luetella sulkemisen jälkeen.
Se voi kestää hetken tai pari ERDDAP™ lopettaa kokonaan. Ole kärsivällinen. Tai jos näyttää siltä, ettei se pysähdy yksin, käytä:
   `tappaa -9 <processID> ` 
* Aloita Tomcat (Linux tai Mac OS)   `tomcat/bin/startup.sh` tai (Windowsissa)   `tomcat\bin\\ startup.bat` 

## On ERDDAP™ Pakenet?{#is-erddap-running} 

Käytä selainta nähdäksesi http://www.YourServer.org/erddap/status.html.
 
 ERDDAP™ aloittaa ilman mitään tiedostoja ladattu. Dataset on ladattu taustalankaan, joten se tulee saataville yksitellen.

### Vianmääritys{#troubleshooting} 

* Kun pyyntö käyttäjältä tulee, se menee Apache (Linux ja Mac OS -tietokoneista) Sitten Tomcat. ERDDAP™ .
* Näet, mitä Apassille tapahtuu. (ja siihen liittyvät virheet) Apache-lokitiedostoissa.
*    [Sinä.](/docs/server-admin/additional-information#tomcat-logs) voi nähdä mitä tulee Tomcat (ja siihen liittyvät virheet) 
Tomcat-lokitiedostoissa ( `tomcat/logs/catalina.out` ja muita tiedostoja tässä hakemistossa) .
*    [Sinä.](/docs/server-admin/additional-information#log) voi nähdä mitä tulee ERDDAP , diagnostisia viestejä osoitteesta ERDDAP ,
ja virheviestejä ERDDAP , vuonna ERDDAP™   ` <bigParentDirectory> /logs/log.txt` Tiedosto.
* Tomcat ei ala. ERDDAP™ kunnes Tomcat saa pyynnön ERDDAP™ . Joten näet Tomcat lokitiedostoja jos se
alkoi ERDDAP™ tai jos yritykseen liittyy virheilmoitus.
* Milloin ERDDAP™ aloittaa, se nimeää vanhan ERDDAP™ log.txt-tiedosto ( `logArchivedAt <CurrentTime> .txt` ) ja luo uuden log.txt-tiedoston.
Jos `log.txt` tiedosto on vanha, se on merkki siitä, että ERDDAP™ Se ei ole käynnistynyt hiljattain. ERDDAP™ kirjoittaa lokitiedot puskuriin
ja vain kirjoittaa puskurin lokitiedostoon ajoittain, mutta voit pakottaa ERDDAP™ kirjoittaa puskuri lokitiedostoon vierailemalla
     ` /erddap/status.html ` .

### Ongelma: Vanha versio Java  {#trouble-old-version-of-java} 

Jos käytät versiota Java Se on liian vanha. ERDDAP , ERDDAP™ ei toimi ja näet virheviestin Tomcatin lokitiedostossa kuten

```
Exception in thread "main" java.lang.UnsupportedClassVersionError:
_some/class/name_: Unsupported major.minor version _someNumber_
```

Ratkaisu on päivittää uusimpaan versioon Java Ja varmista, että Tomcat käyttää sitä.

### Ongelma: Hidas käynnistys ensimmäisellä kerralla{#trouble-slow-startup-first-time} 

Tomcatin on tehtävä paljon töitä ensimmäisellä kerralla. ERDDAP™ on aloitettu; erityisesti sen on purettava pakkaus `erddap.war` tiedosto
 (Joka on kuin .zip tiedosto) . Joillakin palvelimilla, ensimmäinen yritys tarkastella ERDDAP™ kojut (30 sekuntia?) Kunnes tämä työ on tehty.
Muilla palvelimilla ensimmäinen yritys epäonnistuu välittömästi. Mutta jos odotat 30 sekuntia ja yritä uudelleen, se onnistuu jos ERDDAP™ on asennettu oikein.

Tähän ei ole ratkaisua. Näin Tomcat toimii. Mutta se tapahtuu vasta ensimmäisen kerran sen jälkeen, kun asennat uuden version ERDDAP™ .

## Sammuta ja käynnistä uudelleen{#shut-down-and-restart} 

Tulevaisuudessa, lopettaa (ja käynnistä)   ERDDAP™ , katso [Miten sammuttaa ja käynnistää Tomcat ja ERDDAP ](/docs/server-admin/additional-information#shut-down-and-restart) .

## Ongelmia?{#trouble} 

Ongelmia Tomcatin asentamisessa tai ERDDAP™ Näettekö meidät? [jakso lisätuen saamisesta](/docs/intro#support) .

## Sähköposti Ilmoitus uusista versioista ERDDAP  {#email-notification-of-new-versions-of-erddap} 

Jos haluat vastaanottaa sähköpostin aina kun uusi versio ERDDAP™ on saatavilla tai muu tärkeä ERDDAP™ ilmoitukset,
Voit liittyä ERDDAP™ Ilmoitusluettelo [Tässä.](https://groups.google.com/g/erddap-announce) Tämä luettelo on keskimäärin noin yksi sähköposti joka kolmas kuukausi.

## Oma{#customize} 

*  [Mukauta ERDDAP™ korostaa organisaatiosi (ei NOAA   ERD ) .](#customize) 
* Muuta kaikkien huipulla näkyvää banneria ERDDAP™ .html sivut muokkaamalla ` <startBodyHtml5> ` tunniste ` datasets.xml ` Tiedosto.
(Jos sellaista ei ole, kopioi oletus ERDDAP™ 's `tomcat/webapps/erddap/WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml` tiedosto
osaksi ` datasets.xml ` ja muokata sitä.) Esimerkiksi:
  * Käytä toista kuvaa (eli organisaatiosi logo) .
  * Vaihda taustaväriä.
  * Muutos " ERDDAP™ " to " YourOrganization s ERDDAP™ "
  * Muuta "Helpompi pääsy tieteelliseen tietoon" muotoon " Helpompi pääsy  Organization in tietoihin."
  * Muuta "Brought to you by"-linkkejä linkeiksi organisaatioosi ja rahoituslähteisiin.
* Muuta tietoja kotisivun vasemmalla puolella editoimalla ` <theShortDescriptionHtml> ` tunniste ` datasets.xml ` Tiedosto.
(Jos sellaista ei ole, kopioi oletus ERDDAP™ 's `tomcat/webapps/erddap/WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml` tiedosto
osaksi ` datasets.xml ` ja muokata sitä.) Esimerkiksi:
  * Kuvaile mitä organisaatiosi ja/tai ryhmäsi tekee.
  * Kuvailkaa, millaiset tiedot tämä ERDDAP™ on.
  * Voit muuttaa kuvaketta, joka näkyy selaimen välilehdet, laita organisaatiosi favicon.ico `tomcat/content/erddap/images/` .
Katso https://en.wikipedia.org/wiki/Favicon.
 
