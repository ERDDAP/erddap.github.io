---
sidebar_position: 2
---
# Déan Teagmháil Linn
Conas a dhéanamh Nuashonrú de atá ann cheana ERDDAP™ ar do Freastalaí

## Amharc ar gach eolas{#changes} 
1. Déan na hathruithe atá liostaithe in [Amharc ar gach eolas](/changes) sa roinn dar teideal "Things ERDDAP™ Riarthóirí An riachtanas is gá a fhios agus a dhéanamh" do gach ceann de na ERDDAP™ leaganacha ó na leagan a bhí tú ag baint úsáide as.
     
##  Java  {#java} 
2. Má tá tú ag uasghrádú ó ERDDAP™ leagan 2.18 nó thíos, ní mór duit a athrú go Java 25 - 25 (nó newer) agus Tomcat 10. Féach an rialta ERDDAP™ treoracha a shuiteáil [ Java ](/docs/server-admin/deploy-install#java) agus [cliceáil grianghraf a mhéadú](/docs/server-admin/deploy-install#tomcat) . Beidh ort freisin a chóipeáil do _tomcat_/content/erddap eolaire ó do shuiteáil Tomcat d'aois le do shuiteáil Tomcat nua.

## Íoslódáil{#download} 
3. Íoslódáil [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)  isteach `riachtanais uisce: measartha` .
     (leagan 2.31.5, 720,290,032 bytes, SHA256 = a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, dátaithe 2026-12-18) 
     
## teachtaireachtaí.xml{#messagesxml} 
4. 
    * Coiteann: Má tá tú ag uasghrádú ó ERDDAP™ leagan 1.46 (nó os a chionn) agus a úsáideann tú ach na teachtaireachtaí caighdeánacha, beidh na teachtaireachtaí caighdeánacha nua a shuiteáil go huathoibríoch (i measc na comhaid rang trí erddap.war) .
         
    * Uathúla: Má tá tú ag uasghrádú ó ERDDAP™ leagan 1.44 (nó thíos) ,
MUST tú scriosadh an comhad teachtaireachtaí d'aois.xml:
         _tomcat_/content/erddap / téamaí.xml .
Beidh na teachtaireachtaí caighdeánacha nua a shuiteáil go huathoibríoch (i measc na comhaid rang trí erddap.war) .
         
    * Uathúla: Má dhéanann tú i gcónaí athruithe ar an gcomhad teachtaireachtaí caighdeánacha.xml (i bhfeidhm) ,
is gá duit a dhéanamh ar na hathruithe ar an comhad teachtaireachtaí nua.xml (a bhfuil
WEB-INF / Ranganna/gov/noaaa/pfel / erddap / util/messages.xml tar éis erddap.war Tá decompressed ag Tomcat).
         
    * Uathúla: Má choinníonn tú comhad teachtaireachtaí saincheaptha.xml i _tomcat_/content/erddap /,
ní mór duit a figiúr amach (trí diff) cad iad na hathruithe a rinneadh ar na teachtaireachtaí réamhshocraithe.xml (atá sa erddap.war nua mar
WEB-INF / ranganna/gov/noaaa/pfel / erddap / util/messages.xml) agus a mhodhnú do teachtaireachtaí saincheaptha.xml comhad dá réir.
         
## Suiteáil{#install} 
5. Suiteáil an nua ERDDAP™ i Tomcat:
\\* Ná bain úsáid as Bainisteoir Tomcat. Go gairid nó ina dhiaidh sin beidh saincheisteanna cuimhne PermGen. Tá sé níos fearr a múchadh iarbhír agus tosaithe Tomcat.
\\* Athraigh tagairtí do  tomcat  thíos leis an eolaire Tomcat iarbhír ar do ríomhaire.
     
### Linux agus Macs{#linux-and-macs} 
1. Shutdown Tomcat: Ó líne ordú, a úsáid:  tomcat /bin/shutdown.sh
Agus úsáid ps -ef | tomcat grep a fheiceáil má tá/nuair a stopadh an próiseas. (Féadfaidh sé nóiméad nó dhó a ghlacadh.) 
2. Bain an decompressed ERDDAP™ suiteáil: I  tomcat /webapps, úsáid
Seirbhís do Chustaiméirí
3. Scrios an sean erddap.war comhad: I  tomcat  / webapps, úsáid rm erddap.war
4. Cóipeáil an comhad erddap.war nua ón eolaire sealadach go dtí  tomcat /webapps
5. Atosaigh Tomcat agus ERDDAP : úsáid  tomcat /bin/startup.sh
6. Féach ar an roghchlár ERDDAP™ i do bhrabhsálaí a sheiceáil gur éirigh leis an atosú.
     (Go minic, caithfidh tú iarracht cúpla uair agus fanacht nóiméad sula bhfeiceann tú ERDDAP™ .)   
             
### Windows Windows Windows{#windows} 
1. Shutdown Tomcat: Ó líne ordú, a úsáid:  tomcat \\bin\\ shutdown.bat 
2. Bain an decompressed ERDDAP™ suiteáil: I  tomcat /webapps, úsáid
Seirbhís do Chustaiméirí
3. Scrios an sean erddap.war comhad: I  tomcat \\webapps, úsáid a bhaint as del erddap.war
4. Cóipeáil an comhad erddap.war nua ón eolaire sealadach go  tomcat \\webapps
5. Atosaigh Tomcat agus ERDDAP : úsáid a bhaint as  tom \\bin\tosú.bat
6. Féach ar an roghchlár ERDDAP™ i do bhrabhsálaí a sheiceáil gur éirigh leis an atosú.
     (Go minic, caithfidh tú iarracht cúpla uair agus fanacht nóiméad sula bhfeiceann tú ERDDAP™ .) 

Trioblóidí thabhairt cothrom le dáta ERDDAP Féach ar ár [alt ar thacaíocht bhreise a fháil](/docs/intro#support) .
