---
sidebar_position: 2
---
# Aktualizovat
Jak udělat aktualizaci existujícího ERDDAP™ na Vašem serveru

## Změny{#changes} 
1. Provést změny uvedené v [Změny](/changes) v oddíle s názvem "Věci ERDDAP™ Administrátoři potřebují vědět a udělat "pro všechny ERDDAP™ verze od verze, kterou používáte.
     
##  Java  {#java} 
2. Pokud jste upgrade z ERDDAP™ verze 2.18 nebo nižší, musíte přejít na Java 25 (nebo novější) a související Tomcat 10. Viz pravidelně ERDDAP™ návod k montáži [ Java ](/docs/server-admin/deploy-install#java) a [Tomcat](/docs/server-admin/deploy-install#tomcat) Budete muset také zkopírovat _tomcat_/content/erddap adresář z vaší staré instalace Tomcat do vaší nové instalace Tomcat.

## Stáhnout{#download} 
3. Stáhnout [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) _ _ `tomcat / webové aplikace` .
     (verze 2.31.5, 720,290,032 bytes, SHA256 = a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, dat. 2026-12-18) 
     
## messages.xml{#messagesxml} 
4. 
    * Časté: Pokud jste upgrade z ERDDAP™ verze 1.46 (nebo výše) a stačí použít standardní zprávy, nové standardní messages.xml bude nainstalován automaticky (mezi .class soubory prostřednictvím erddap.war) .
         
    * Vzácné: Pokud jste upgrade z ERDDAP™ verze 1.44 (nebo níže) ,
Musíte smazat starý messages.xml soubor:
         _tomcat_/content/erddap / messages.xml.
Nový standardní messages.xml bude instalován automaticky (mezi .class soubory prostřednictvím erddap.war) .
         
    * Vzácné: Pokud vždy provedete změny ve standardním messages.xml souboru (na místě) ,
musíte provést tyto změny nového messages.xml souboru (což je
WEB-INF / class / gov / noaa / pfel / erddap / util / messages.xml po erddap.war je rozkládán Tomcat).
         
    * Vzácné: Pokud si udržíte vlastní messages.xml soubor v _tomcat_/content/erddap /,
Musíš přijít na to, (via diff) jaké změny byly provedeny v výchozí messages.xml (které jsou v nové erddap.war jako
WEB- INF / classes / gov / noaa / pfel / erddap / util / messages.xml) a odpovídajícím způsobem upravit Váš vlastní messages.xml soubor.
         
## Instalovat{#install} 
5. Instalovat nové ERDDAP™ v Tomcat:
\\ * Nepoužívejte Tomcat Manager. Dříve nebo později budou problémy s pamětí PermGen. Je lepší opravdu vypnout a nastartovat Tomcat.
\\ * Nahraďte odkazy na _ tomcat _ níže s aktuálním adresářem Tomcat ve vašem počítači.
     
### Linux a Mac{#linux-and-macs} 
1. Vypnutí Tomcat: Z příkazové řádky použijte: _ tomcat _ / bin / shutdow.sh
A používat p-ef | Grep tomcat zjistit, zda / kdy byl proces zastaven. (Může to trvat minutu nebo dvě.) 
2. Odstranit dekompresi ERDDAP™ instalace: In _ tomcat _ / webapps, použití
rm-rf erddap
3. Smazat starý soubor erddap.war: In _ tomcat _ / webapps, použijte rm erddap.war
4. Kopírovat nový soubor erddap.war z dočasného adresáře do _ tomcat _ / webapps
5. Restartovat Tomcat a ERDDAP : use _ tomcat _ / bin / startup.sh
6. Pohled ERDDAP™ ve vašem prohlížeči zkontrolovat, zda restart uspěl.
     (Často, musíte zkusit několikrát a počkat minutu, než uvidíte ERDDAP™ .)   
             
### Okna{#windows} 
1. Vypnutí Tomcat: Z příkazového řádku použijte: _ tomcat _\\ bin\\\ shutdown.bat 
2. Odstranit dekompresi ERDDAP™ instalace: In _ tomcat _ / webapps, použití
del / S / Q erddap
3. Smazat starý soubor erddap.war: In _ tomcat _\\ webapps, použijte del erddap.war
4. Kopírovat nový soubor erddap.war z dočasného adresáře do _ tomcat _\\ webapps
5. Restartovat Tomcat a ERDDAP : use _ tomcat _\\ bin\\ startup.bat
6. Pohled ERDDAP™ ve vašem prohlížeči zkontrolovat, zda restart uspěl.
     (Často, musíte zkusit několikrát a počkat minutu, než uvidíte ERDDAP™ .) 

Aktualizace problémů ERDDAP ? Vidět naše [část o získání další podpory](/docs/intro#support) .
