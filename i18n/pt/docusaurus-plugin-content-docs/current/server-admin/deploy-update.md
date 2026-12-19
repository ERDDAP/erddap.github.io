---
sidebar_position: 2
---
# Atualizar
Como fazer uma atualização de um existente ERDDAP™ no seu servidor

## Alterações{#changes} 
1. Fazer as alterações listadas em [Alterações](/changes) na seção intitulada "Coisas ERDDAP™ Administradores precisam saber e fazer" para todos os ERDDAP™ versões desde a versão que você estava usando.
     
##  Java  {#java} 
2. Se você estiver atualizando de ERDDAP™ versão 2.18 ou abaixo, você precisa mudar para Java 25 (ou mais recente) e o Tomcat 10 relacionado. Ver o regular ERDDAP™ instruções de instalação para [ Java ](/docs/server-admin/deploy-install#java) e [Tomcat](/docs/server-admin/deploy-install#tomcat) Você também terá que copiar o seu _tomcat_/content/erddap diretório da sua antiga instalação Tomcat para sua nova instalação Tomcat.

## Baixar{#download} 
3. Baixar [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)   em `tomcat/webapps` .
     (versão 2.31.5, 720.290.032 bytes, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, datado de 2026-12-18) 
     
## messages.xml{#messagesxml} 
4. 
    * Frequentes: Se você estiver atualizando de ERDDAP™ Versão 1.46 (ou acima) e você apenas usa as mensagens padrão, o novo messages.xml padrão será instalado automaticamente (entre os arquivos .class via erddap.war) .
         
    * Raros: Se está a actualizar de ERDDAP™ Versão 1.44 (ou abaixo) ,
você DEVE excluir o arquivo messages.xml antigo:
         _tomcat_/content/erddap /mensages.xml .
O novo padrão messages.xml será instalado automaticamente (entre os arquivos .class via erddap.war) .
         
    * Raros: Se você sempre faz alterações no arquivo messages.xml padrão (no lugar) ,
você precisa fazer essas alterações para o novo arquivo messages.xml (que é
WEB-INF/classes/gov/noaa/pfel/erddap/util/mensages.xml após erddap.war é descomprimido por Tomcat).
         
    * Raros: Se você manter um arquivo messages.xml personalizado _tomcat_/content/erddap /,
Você precisa descobrir (via diff) quais alterações foram feitas para o messages.xml padrão (que estão no novo erddap.war como
WEB-INF/classes/gov/noaa/pfel/erddap/util/mensages.xml) e modificar seu arquivo custom messages.xml em conformidade.
         
## Instalar{#install} 
5. Instalar o novo ERDDAP™ em Tomcat:
\\* Não use Tomcat Manager. Mais cedo ou mais tarde haverá problemas de memória PermGen. É melhor desligar e iniciar o Tomcat.
\\* Substituir referências a  tomcat  abaixo com o diretório Tomcat real em seu computador.
     
### Linux e Macs{#linux-and-macs} 
1. Desligar Tomcat: De uma linha de comando, use:  tomcat /bin/shutdown.sh
E use ps -ef | grep tomcat para ver se/quando o processo foi interrompido. (Pode demorar um ou dois minutos.) 
2. Remover o descomprimido ERDDAP™ instalação: Em  tomcat /webapps, use
rm - rf erdap
3. Apagar o ficheiro erddap.war antigo: Em  tomcat /webapps, use rm erddap.war
4. Copie o novo arquivo erddap.war do diretório temporário para  tomcat /webapps
5. Reiniciar Tomcat e ERDDAP : use  tomcat /bin/startup.sh
6. Ver ERDDAP™ no seu navegador para verificar se o reinício foi bem sucedido.
     (Muitas vezes, você tem que tentar algumas vezes e esperar um minuto antes de ver ERDDAP™ .)   
             
### Janelas{#windows} 
1. Desligar Tomcat: De uma linha de comando, use:  tomcat \\ bin\\ shutdown.bat 
2. Remover o descomprimido ERDDAP™ instalação: Em  tomcat /webapps, use
del /S/Q erddap
3. Apagar o ficheiro erddap.war antigo: Em  tomcat \\ webapps, use del erddap.war
4. Copie o novo arquivo erddap.war da pasta temporária para  tomcat \\ webapps
5. Reiniciar Tomcat e ERDDAP : use  tomcat \\ bin\\ startup.bat
6. Ver ERDDAP™ no seu navegador para verificar se o reinício foi bem sucedido.
     (Muitas vezes, você tem que tentar algumas vezes e esperar um minuto antes de ver ERDDAP™ .) 

Problemas na actualização ERDDAP Ver o nosso [seção sobre obter suporte adicional](/docs/intro#support) .
