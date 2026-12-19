---
sidebar_position: 2
---
# Actualización
Cómo hacer una actualización de una existencia ERDDAP™ en su servidor

## Cambios{#changes} 
1. Hacer los cambios listados en [Cambios](/changes) en la sección titulada "Cosas ERDDAP™ Los administradores necesitan saber y hacer" para todos los ERDDAP™ versiones desde la versión que utilizaste.
     
##  Java  {#java} 
2. Si usted está actualizando de ERDDAP™ versión 2.18 o abajo, necesita cambiar a Java 25 (o más nuevos) y el correspondiente Tomcat 10. Ver el regular ERDDAP™ Instrucciones de instalación para [ Java ](/docs/server-admin/deploy-install#java) y [Tomcat](/docs/server-admin/deploy-install#tomcat) Usted también tendrá que copiar su _tomcat_/content/erddap directorio desde tu antigua instalación de Tomcat a tu nueva instalación de Tomcat.

## Descargar{#download} 
3. Descargar [Erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) Adentro. `tomcat/webapps` .
     (versión 2.31.5, 720,290,032 bytes, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, fechado 2026-12-18) 
     
## mensajes.xml{#messagesxml} 
4. 
    * Común: Si usted está actualizando de ERDDAP™ versión 1.46 (o superior) y solo utiliza los mensajes estándar, los nuevos mensajes estándar.xml se instalarán automáticamente (entre los archivos de clase a través de erddap.war) .
         
    * Rara: Si usted está actualizando de ERDDAP™ versión 1.44 (o abajo) ,
Usted debe eliminar el archivo de mensajes antiguos.xml:
         _tomcat_/content/erddap /mesajes.xml .
Los nuevos mensajes estándar.xml se instalarán automáticamente (entre los archivos de clase a través de erddap.war) .
         
    * Rara: Si siempre hace cambios en el archivo estándar.xml (en su lugar) ,
necesita hacer esos cambios en el nuevo archivo de mensajes.xml (que es
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml after erddap.war is decompressed by Tomcat).
         
    * Rara: Si mantienes un archivo de mensajes personalizados.xml en _tomcat_/content/erddap /,
Tienes que averiguar (via diff) qué cambios se han hecho a los mensajes predeterminados.xml (que están en el nuevo erddap.war como
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml) y modificar su archivo personalizados.xml como corresponda.
         
## Instala{#install} 
5. Instalar el nuevo ERDDAP™ en Tomcat:
\\* No utilice Tomcat Manager. Tarde o temprano habrá problemas de memoria PermGen. Es mejor cerrar y comenzar Tomcat.
\\* Sustitúyase referencias a  tomcat  abajo con el directorio Tomcat real en su computadora.
     
### Linux y Macs{#linux-and-macs} 
1. Shutdown Tomcat: Desde una línea de comandos, utilice:  tomcat /bin/shutdown.sh
Y usar ps -ef | Tomcat grep para ver si/cuando el proceso ha sido detenido. (Puede tardar un minuto o dos.) 
2. Quitar los descomprimidos ERDDAP™ instalación: In  tomcat /webapps, use
rm -rf erddap
3. Eliminar el antiguo archivo erddap.war: En  tomcat /webapps, utilice rm erddap.war
4. Copia el nuevo archivo erddap.war del directorio temporal a  tomcat /webapps
5. Reinicie Tomcat y ERDDAP : use  tomcat /bin/startup.sh
6. Vista ERDDAP™ en su navegador para comprobar que el reinicio tuvo éxito.
     (A menudo, tienes que probar algunas veces y esperar un minuto antes de ver ERDDAP™ .)   
             
### Windows{#windows} 
1. Shutdown Tomcat: Desde una línea de comandos, use:  tomcat \bin\\\ shutdown.bat 
2. Quitar los descomprimidos ERDDAP™ instalación: In  tomcat /webapps, use
del /S/Q erddap
3. Eliminar el antiguo archivo erddap.war: En  tomcat \\webapps, use del erddap.war
4. Copia el nuevo archivo erddap.war del directorio temporal a  tomcat \\webapps
5. Reinicie Tomcat y ERDDAP : use  tomcat \\bin\\startup.bat
6. Vista ERDDAP™ en su navegador para comprobar que el reinicio tuvo éxito.
     (A menudo, tienes que probar algunas veces y esperar un minuto antes de ver ERDDAP™ .) 

Actualización de los problemas ERDDAP ¿Ves nuestra [sección sobre la obtención de apoyo adicional](/docs/intro#support) .
