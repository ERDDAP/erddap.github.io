---
title: "ERDDAP™ Documentation"
---
## Letzte ERDDAP™ Version{#latest-erddap-version} 

2.31.5, siehe die [Änderung der Dokumentation](/changes/v2.31.5) und [Download it](https://github.com/ERDDAP/erddap/releases/tag/v2.31.5) .

##  ERDDAP™ Informationen{#erddap-information} 

 ERDDAP™ ist ein wissenschaftlicher Datenserver, der Benutzern eine einfache, konsistente Möglichkeit zum Herunterladen von Teilmengen von
gerasterte und tabellarische wissenschaftliche Datensätze in gängigen Dateiformaten und erstellen Grafiken und Karten.
 ERDDAP™ ist eine freie und Open Source (Apache und Apache-like)   Java Servlet aus NOAA   NMFS   SWFSC Abteilung Umweltforschung ( ERD ) .

* Um zu sehen / verwenden ein ERDDAP™ Anlage: [ https://coastwatch.pfeg.noaa.gov/erddap/index.html ](https://coastwatch.pfeg.noaa.gov/erddap/index.html) 
* Um mit einer Installation Read zu beginnen [Der Deployment Install Guide](/docs/server-admin/deploy-install) .
* Um Code beizutragen siehe [Programmierleitfaden](/docs/contributing/programmer-guide) .


Nachfolgend finden Sie relevante Links zum Stellen von Fragen und zum Beitragen.
* Überprüfen Sie Gespräche und stellen Sie Fragen an [ https://groups.google.com/g/erddap ](https://groups.google.com/g/erddap) oder bei [ https://github.com/erddap/erddap/discussions ](https://github.com/erddap/erddap/discussions) 
* Überprüfung und Einreichung von Themen an [ https://github.com/erddap/erddap/issues ](https://github.com/erddap/erddap/issues) 
* Um Feature Requests vorzuschlagen, befolgen Sie diese Anleitung: [ ERDDAP Diskussionen #93 (Kommentar) ](https://github.com/ERDDAP/erddap/discussions/93#discussion-4920427) 


## Mehrere Suchanfragen ERDDAP™ s
Es gibt zwei Möglichkeiten, mehrere zu suchen ERDDAP™ s für Datensätze: [Mehrere Suchanfragen ERDDAP™ s](/SearchMultipleERDDAPs.html) und [ ERDDAP™ Dataset Discovery](http://erddap.com/) .


## Setzen Sie Ihr eigenes ERDDAP™  {#set-up-your-own-erddap} 

 ERDDAP™ ist eine [Freie und Open Source](https://en.wikipedia.org/wiki/Free_and_open-source_software) , All- Java   (Servo) Webanwendung, die in einem Webanwendungsserver ausgeführt wird (Zum Beispiel Tomcat (empfohlen) oder Jetty (es funktioniert, aber wir unterstützen es nicht) ) Diese Webseite ist hauptsächlich für Menschen („ ERDDAP™ Administratoren) Wer will seine eigenen ERDDAP™ Installation auf der eigenen Website.

Um mit einer Installation Read zu beginnen [Der Deployment Install Guide](/docs/server-admin/deploy-install) .

### Warum verwenden ERDDAP™ um Ihre Daten zu verbreiten?{#why-use-erddap-to-distribute-your-data} 

Weil der kleine Aufwand zur Einrichtung ERDDAP™ bringt viele Vorteile.

* Wenn Sie bereits einen Webservice für die Verteilung Ihrer Daten haben,
Sie können einrichten ERDDAP™ Zugriff auf Ihre Daten über den bestehenden Dienst.
Oder Sie können einrichten ERDDAP™ Zugriff auf Ihre Daten direkt aus lokalen Dateien.
* Für jeden Datensatz müssen Sie nur einen kleinen Teil von XML schreiben, um zu sagen ERDDAP™ wie man auf den Datensatz zugreift.
* Sobald Sie haben ERDDAP™ Bereitstellung Ihrer Daten, Endbenutzer können:
    * Fordern Sie die Daten auf verschiedene Weise an ( DAP , WMS und mehr in der Zukunft) .
    * Holen Sie sich die Datenantwort in verschiedenen Dateiformaten. (Das ist wahrscheinlich der größte Grund&#33;) 
    * Erstellen Sie Grafiken und Karten. (Jeder mag schöne Bilder.) 
    * Bauen Sie andere nützliche und interessante Dinge oben auf ERDDAP Webservices - siehe [ Awesome ERDDAP TM](https://github.com/IrishMarineInstitute/awesome-erddap) Liste der fantastischen ERDDAP -bezogene Projekte.

Sie können [Customized](/docs/server-admin/deploy-install#customize) Ihr ERDDAP 's Aussehen so ERDDAP™ spiegelt Ihre Organisation wider und passt zum Rest Ihrer Website.

## Ist der Installationsvorgang schwierig? Kann ich es tun?{#is-the-installation-procedure-hard-can-i-do-it} 

Die erste Installation dauert einige Zeit, aber es ist nicht sehr schwer. Sie können es tun. Wenn Sie stecken bleiben, senden Sie mir eine E-Mail an erd dot data at noaa dot gov Ich werde Ihnen helfen.
Oder Sie können dem [ ERDDAP™ Google Group / Mailingliste](https://groups.google.com/g/erddap) und poste deine Frage dort.

## Wer verwendet ERDDAP™  {#who-uses-erddap} 

 ERDDAP™ wurde von etwa 100 Organisationen in mindestens 17 Ländern installiert

 (Australien, Belgien, Kanada, China, Frankreich, Indien, Irland, Italien, Neuseeland, Russland, Südafrika, Spanien, Sri Lanka, Schweden, Thailand, UK, USA) , einschließlich:

*    [APDRC](https://apdrc.soest.hawaii.edu/erddap/index.html)   (Datenforschungszentrum Asien-Pazifik, International Pacific Research Center) an der Universität von Hawaii (UH)  
*    [BCO-DMO bei WHOI](https://erddap.bco-dmo.org/erddap/index.html)   (Biologische und chemische Ozeanographie Datenmanagement Büro bei Woods Hole Oceanographic Institution)  
*    [CanWIN ERDDAP™ ](https://canwinerddap.ad.umanitoba.ca/erddap/index.html)   (Kanadisches Watershed Information Network) im Zentrum für Erdbeobachtungswissenschaft (BZB) , Universität Manitoba
*    [CDIP](https://erddap.cdip.ucsd.edu/erddap/index.html)   (Coastal Data Information Programm bei UCSD)  
*    [CNR-ISP](https://data.iadc.cnr.it/erddap/index.html)   (Nationaler Forschungsrat Italiens, Institut für Polarwissenschaften)  
* CSIRO und IMOS (Australiens Commonwealth Scientific and Industrial Research Organisation und das Integrated Marine Observing System) 
*    [DIVER ( NOAA ORR) ](https://pub-data.diver.orr.noaa.gov/erddap/index.html)   ( NOAA Büro für Reaktion und Restaurierung)  
*    [EMODnet Physik](https://erddap.emodnet-physics.eu/erddap/index.html)   (Europäisches Meeresbeobachtungs- und Datennetz - Physik)  
*    [GoMRI](https://erddap.griidc.org/erddap/index.html)   (Forschungsinitiative Golf von Mexiko)  
*    [Hakai-Institut](https://catalogue.hakai.org/erddap/index.html)   (Das Hakai-Institut an der Central Coast von British Columbia, Kanada) 
*    [High School Technologiedienstleistungen](https://myhsts.org) , die Codierung und Technologie-Training für Studenten und Erwachsene bietet
*    [ICHEC](https://erddap.ichec.ie/erddap/index.html)   (Irish Centre for High-End Computing) 
*    [I NCO IS](https://erddap.incois.gov.in/erddap/index.html)   (Indisches Nationales Zentrum für Ozeaninformationsdienste)  
* IHR (Institut de Recherche pour le Développement, Frankreich)   
CNRS (Centre National de la Recherche Scientifique, Frankreich)   
UPMC (Université Pierre et Marie CURIE, Paris, Frankreich)   
UCAD (Universität Cheikh Anta Diop de Dakar, Sénégal)   
UGB (Université Gaston Berger — Saint-Louis du Sénégal)   
UFHB (Université Félix HOUPHOUËT-BOIGNY, Abidjan, Côte d'Ivoire)   
IPSL (Institut Pierre Simon Laplace des sciences de l'environnement, Paris, Frankreich)   
LMI-ECLAIRS (Laboratoire Mixte International «Etude du Climat en Afrique de l’Ouest et de ses Interactions avec l’Environnement Régional, et appui aux services climatiques») 
* GFS (Europäische Kommission - Gemeinsame Forschungsstelle, Europäische Union) 
*    [Das Marine Institute](https://erddap.marine.ie/erddap/index.html)   (Irland)  
* Marine Instruments S.A. (Spanien) 
* NCI (Australiens nationale Computerinfrastruktur) 
*    [ NOAA Coastwatch](https://coastwatch.noaa.gov/erddap/index.html)   (Zentrale)  
*    [ NOAA CoastWatch CGOM](https://cwcgom.aoml.noaa.gov/erddap/index.html)   (Karibik / Golf von Mexiko Node)  
*    [ NOAA CoastWatch GLERL](https://coastwatch.glerl.noaa.gov/erddap/index.html)   (Great Lakes Node)  
*    [ NOAA Coastwatch West Coast](https://coastwatch.pfeg.noaa.gov/erddap/index.html) die co-lokalisiert ist und arbeitet mit
     [ NOAA   ERD ](https://coastwatch.pfeg.noaa.gov/erddap/index.html)   (Umweltforschungsabteilung SWFSC von NMFS ) 
*    [ NOAA IOOS-Sensoren](https://erddap.sensors.ioos.us/erddap/index.html)   (Integriertes Ozeanbeobachtungssystem)  
*    [ NOAA IOOS Ce NCO OS](https://erddap.axiomdatascience.com/erddap/index.html)   (Central and Northern California Ocean Observing System, betrieben von Axiom Data Science)  
*    [ NOAA IOOS GCOOS Atmosphärische und ozeanographische Daten: Beobachtungssystem](https://erddap.gcoos.org/erddap/index.html)   
     [ NOAA IOOS GCOOS atmosphärische und ozeanographische Daten: Historische Sammlungen](https://gcoos5.geos.tamu.edu/erddap/index.html)   
     [ NOAA IOOS GCOOS Biologische und Sozioökonomie](https://gcoos4.tamu.edu/erddap/index.html)   (Beobachtungssystem der Golfküste) 
*    [ NOAA IOOS NERACOOS](http://www.neracoos.org/erddap/index.html)   (Nordöstlicher Regionalverband der Küsten- und Ozeanbeobachtungssysteme)  
*    [ NOAA IOOS NGDAC](https://data.ioos.us/gliders/erddap/index.html)   (National Glider Data Assembly Center)  
*    NOAA IOOS NANOOS (Northwest Association of Networked Ocean Observation Systems (Deutsche Übersetzung)) 
*    [ NOAA IOOS-PacIOOS](https://pae-paha.pacioos.hawaii.edu/erddap/index.html)   (Pazifikinseln Ozeanbeobachtungssystem) an der Universität von Hawaii (UH)  
*    NOAA IOOS SCCOOS (South California Coastal Ocean Beobachtungssystem) 
*    [ NOAA IOOS SECOORA](https://erddap.secoora.org/erddap/index.html)   (Südöstliche Küstenmeer Beobachtung Regional Association)  
*    [ NOAA NCEI](https://www.ncei.noaa.gov/erddap/index.html)   (Nationale Zentren für Umweltinformationen)    
*    NOAA NGDC STP (National Geophysical Data Center, Solar - Terrestrische Physik) 
*    NOAA   NMFS NEFSC (Nordost-Fischerei Science Center) 
*    [ NOAA NOS CO-OPs](https://opendap.co-ops.nos.noaa.gov/erddap/index.html)   (Zentrum für operative ozeanographische Produkte und Dienstleistungen)  
*    [ NOAA ROZ](http://osmc.noaa.gov/erddap/index.html)   (Beobachtungssystemüberwachungsstelle)  
*    [ NOAA PIFSC](https://oceanwatch.pifsc.noaa.gov/erddap/index.html)   (Pazifische Inseln Fischerei Science Center)  
*    [ NOAA PMEL](https://data.pmel.noaa.gov/pmel/erddap/index.html) 
*    [ NOAA Polarwatch](https://polarwatch.noaa.gov/erddap/index.html) 
*    [ NOAA UAF](https://upwell.pfeg.noaa.gov/erddap/index.html)   (Unified Access Framework)  
*    [Ocean Networks Kanada](http://dap.onc.uvic.ca/erddap/index.html)  
*    [Ocean Tracking Network](https://members.oceantrack.org/erddap/index.html)  
*    [OOI / Alle Daten](https://erddap-goldcopy.dataexplorer.oceanobservatories.org/erddap/index.html)   (Initiative Ozeanobservatorien)   
OOI / Uncabled Data
* Princeton, Hydrometeorologie Forschungsgruppe
* R.Tech Engineering, Frankreich
*    [Rutgers University, Abteilung für Meeres- und Küstenwissenschaften](https://tds.marine.rutgers.edu/erddap/index.html)   
* San Francisco Estuary Institut
*    [Scripps Institution für Ozeanographie, Spray Unterwassergleiter](https://spraydata.ucsd.edu/erddap/index.html)  
*    [Smart Atlantic](https://www.smartatlantic.ca/erddap/index.html) Memorial Universität von Neufundland
* Südafrikanisches Umweltbeobachtungsnetzwerk
* Spyglastechnologien
* Stanford University, Hopkins Marine Station
*    [UNESCO-IODE](https://erddap.oa.iode.org/erddap/index.html)   (Internationaler Austausch von ozeanographischen und Informationsdaten)  
*    [Universität von British Columbia, Abteilung für Erd-, Ozean- und Atmosphärenwissenschaften](https://salishsea.eos.ubc.ca/erddap/index.html)  
*    [Universität von Kalifornien in Davis, Bodega Marine Laboratory](http://bmlsc.ucdavis.edu:8080/erddap/index.html)  
*    [Universität von Delaware, Satellitenempfangsstation](https://basin.ceoe.udel.edu/erddap/index.html)  
* Universität von Washington, Applied Physics Laboratory
*    [USGS CMGP](https://geoport.usgs.esipfed.org/erddap/index.html)   (Küsten- und Meeresgeologieprogramm)  
*    [VOTO](https://erddap.observations.voiceoftheocean.org/erddap/index.html)   (Stimme des Ozeans, Schweden)  

Dies ist eine Liste von nur einigen der Organisationen, in denen ERDDAP™ wurde von einer Einzelperson oder einer Gruppe installiert. Es bedeutet nicht, dass die Person, die Gruppe oder die Organisation empfiehlt oder unterstützt ERDDAP .

###  ERDDAP™ wird empfohlen innerhalb NOAA und CNRS{#erddap-is-recommended-within-noaa-and-cnrs} 
 [ NOAA Verfahrensrichtlinie für den Datenzugang](https://www.ngdc.noaa.gov/wiki/index.php/Data_Access_Technical_Recommendations#Software_implementations) umfasst ERDDAP™ in der Liste der empfohlenen Datenserver zur Verwendung durch Gruppen innerhalb NOAA . ERDDAP™ wird in Abschnitt 4.2.3 des
[Guide de bonnes pratiques sur la gestion des données de la recherche]
 (Research Data Management Best Practices Guide) ] ( https://mi-gt-donnees.pages.math.unistra.fr/guide/04-traiter.html#deposer-et-structurer-dans-des-plateformes-de-gestion-de-donnees-locales ) des Centre National de la Recherche Scientifique (CNRS) in Frankreich.

## Slide Shows{#slide-shows} 

Hier sind einige PowerPoint Diashows und Dokumente, die Bob Simons im Zusammenhang mit erstellt hat ERDDAP .

 **DISCLAIMER: Der Inhalt und die Meinungen, die in diesen Dokumenten zum Ausdruck kommen, sind die persönlichen Meinungen von Bob Simons und spiegeln nicht unbedingt irgendeine Position der Regierung oder der National Oceanic and Atmospheric Administration .** 

Die vier Hauptdokumente:

*    [Die Haupteinführung in ERDDAP™   (Version 5) ](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/erddapTalk5.pptx) .
Sie können auch [Sehen Sie sich dieses Video von Bob an, der diesen Vortrag hält![YouTube](/img/youtube.png)](https://www.youtube.com/watch?v=H541G1XXZrU&t=4) .
*    [Eine Seite Beschreibung von ERDDAP™   (.pdf) ](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/ERDDAP_OnePage.pdf) 
*    [ ERDDAP Schwere Lasten, Netze, Cluster, Föderationen und Cloud Computing](/docs/server-admin/scaling) 
*    [Bobs Richtlinien für Datenverteilungssysteme](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/erdData.html) 

Sonstige Darstellungen:

*    [2020 EDM: Neue Features in ERDDAP™ v2.10](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/ErddapFeatures2.10.pptx) 
*    [2020-05-19 DMIT: Datenaufnahme](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/ErddapDataIngest.pptx)   (oder [Sehen Sie sich dieses Video von Bob an, der diesen Vortrag hält](https://www.youtube.com/watch?v=9ArYxgwON2k) .) 
*    [2019 IOOS DMAC: Neue Features in ERDDAP™ v2.0](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/Erddapv2Features.pptx) 
*    [2018 Sommer ESIP: Subsetting In ERDDAP™ ](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/SimonsErddapSubset2018.pptx) 
*    [2018 Sommer ESIP: JSON Support In ERDDAP™ ](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/SimonsErddapJson2018.pptx) 
*    [2018 EDM: Ein verteiltes System von Web Services (Schneller, einfacher, weniger teuer)   (Oder warum ich vor 4 jahren glücklich war.) ](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/10P.04_Simons_DistributedWebServices2018.pptx) 
*    [2018 EDM: ERDDAP™ 2018](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/7A4_Simons_ErddapSession2018.pptx) 
*    [2018 EDM: Neue Features in ERDDAP™ für Bild-, Audio- und Videodaten](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/4D4_Simons_ErddapMediaFiles2018.pptx) 
*    [2018 EDM: UAF und ERDDAP™ Lösungen für die Datenintegration](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/3D3_Simons_DataIntegration2018.pptx) 
*    [2017 EDM: Eine schnelle Einführung in ERDDAP ](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/ErddapIntro.pptx) 
*    [2017 EDM und 2017 IOOS: Neu oder wenig bekannt ERDDAP™ Merkmale (für Nutzer) ](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/ErddapUserFeatures2017.pptx) 
*    [2017 EDM und 2017 IOOS: Neu oder wenig bekannt ERDDAP™ Merkmale (für Administratoren) ](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/ErddapAdminFeatures2017.pptx) 
*    [2017 EDM: EML, KNB und ERDDAP ](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/eml_knb_erddap.pptx) 
*    [2017 EDM: Wie gelangen Daten von der Quelle zum Endbenutzer? Alte Schule gegen Neue Schule](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/OldSchoolNewSchool.pptx) 
*    [2016 Sommer ESIP: Das große Bild: PARR, OPeNDAP , ERDDAP™ , und Datenverteilung](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/TheBigPicture.pptx) 
*    [2016 EDM: One And Done](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/OneAndDone.pptx) 
*    [2016 Gov API: Next Generation Data Servers](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/NextGeneration.pptx) 
*    [2015 Sommer ESIP: Tabellenaggregation](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/TabularAggregation.pptx) 
*    [2014 EDM: Bobs Do's und Don't für tabellarische Daten](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/SimonsDosDontsTabular.pptx) 
*    [2014 EDM: Die ideale Benutzeroberfläche](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/TheIdealUserInterface.pptx) 
*    [2014 Sommer ESIP: Tabellendaten](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/TabularData.pptx) 
*    [2013: Behandeln Sie In-Situ- und Tabellendaten nicht wie Gridded Data](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/TablesAndGrids.html) 
*    [2013 EDM: Mehr mit weniger tun](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/DoMoreWithLess.ppt) 
*    [2012 EDM: Richtlinien für Datenverteilungssysteme](https://coastwatch.pfeg.noaa.gov/erddap/images/erddapTalk/guidelines3.ppt) 

Präsentationen von anderen Personen:

*    [Ein FAIR-basiertes Tool zur Verbesserung des globalen Datenaustauschs![YouTube](/img/youtube.png)](https://www.youtube.com/watch?v=kdBTgNEp5TA&ab_channel=GOOSIOC)   
von Kevin O'Brien beim Global Ocean Observing System (ZIEGEN) Webinar / Beobachtungskoordinierungsgruppe (OCG) Serie / 1, 12. November 2020.
*    [Erstellen Sie Ihre eigene Wetter-App mit NOAA Open Data und Jupyter Notebooks![YouTube](/img/youtube.png)](https://www.youtube.com/watch?v=MF-WH01Qw0g)   
von Filipe Fernandes und Rich Signell auf der SciPy 2018, 13. Juli 2018.
*    [Verwendung der OOI ERDDAP ![YouTube](/img/youtube.png)](https://www.youtube.com/watch?v=tj4M9hodTG0)   
von Rich Signell, Februar 2018.
*    [ESIP Tech Dive: " ERDDAP Blitzgespräche![YouTube](/img/youtube.png)](https://youtu.be/2-ydBByYB0M?t=160)   
Acht 5-Minuten-Gespräche über interessante Dinge, mit denen Menschen tun ERDDAP von Jenn Sevadjian, Jim Potemra, Conor Delaney, Kevin O'Brien, John Kerfoot, Stephanie Petillo, Charles Carleton und Eli Hunter präsentiert als ESIP Tech Dive am 31. August 2017.
*    [Verwendung ERDDAP™ Zugriff auf tabellarische Daten![YouTube](/img/youtube.png)](https://www.youtube.com/watch?v=_BwMHRh7CS8)   
von Rich Signell, August 2015.
*    [Test mit ERDDAP™ für Blue Carbon Data![YouTube](/img/youtube.png)](https://www.youtube.com/watch?v=TbOhElC_-qU)   
von Rich Signell, August 2015.
*    [Verwendung von Daten aus ERDDAP™ in NOAA s GNOME Software![YouTube](/img/youtube.png)](https://www.youtube.com/watch?v=18xZoXu1USM) .
In diesem Video lädt Rich Signell Ozeanströmungen Vorhersagedaten von ERDDAP™ Modellieren einer giftigen Verschmutzung im Ozean mit [ NOAA s GNOME Software](https://response.restoration.noaa.gov/oil-and-chemical-spills/oil-spills/response-tools/gnome.html)   (In 5 Minuten&#33;) . (Ein kleiner Fehler im Video: Wenn Sie nach Datensätzen suchen, verwenden Sie nicht UND zwischen Suchbegriffen. Es ist implizit.) Von Rich Signell, 8. April 2011.
