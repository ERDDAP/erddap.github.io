---
sidebar_position: 2
---
# обновление
Как сделать обновление существующего ERDDAP™ На вашем сервере

## Изменения{#changes} 
1. Внесите изменения, перечисленные в [Изменения](/changes) в разделе, озаглавленном "Вещи ERDDAP™ Администраторы должны знать и делать для всех ERDDAP™ Версия, которую вы использовали.
     
##  Java  {#java} 
2. Если вы совершенствуетесь от ERDDAP™ Версия 2.18 или ниже, вы должны перейти на Java 25 (или новый) Похожие игры Tomcat 10 Смотрите регулярные ERDDAP™ Инструкции по установке для [ Java ](/docs/server-admin/deploy-install#java) и [Томкат](/docs/server-admin/deploy-install#tomcat) Вам также придется скопировать свой _tomcat_/content/erddap От старой установки Tomcat до новой установки Tomcat.

## скачать{#download} 
3. скачать [erddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)    в `Tomcat/webapps` .
     (версия 2.31.5, 720,290,032 байт, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b6075981adffbd2af4, датированная 2026-12-18) 
     
## Сообщения.xml{#messagesxml} 
4. 
    * Общее: Если вы совершенствуетесь от ERDDAP™ Версия 1.46 (выше или выше) и вы просто используете стандартные сообщения, новые стандартные сообщения.xml будут установлены автоматически. (.class файлы через erddap.war) .
         
    * Редко: если вы обновляете ERDDAP™ Версия 1.44 (ниже или ниже) ,
Вы должны удалить старый файл message.xml:
         _tomcat_/content/erddap /messages.xml.
Новый стандарт Messages.xml будет установлен автоматически (.class файлы через erddap.war) .
         
    * Редко: если вы всегда вносите изменения в стандартный файл message.xml (на месте) ,
Вы должны внести эти изменения в новый файл message.xml (который является одним из основных файлов).
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml после erddap.war разлагается Tomcat.
         
    * Редко: если вы поддерживаете пользовательский файл message.xml _tomcat_/content/erddap /
Вы должны выяснить (через diff) какие изменения были внесены в сообщения по умолчанию.xml (которые находятся в новом erddap.war)
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml) и соответствующим образом изменить свой пользовательский файл message.xml.
         
## устанавливать{#install} 
5. Установите новый ERDDAP™ В Tomcat:
Не используйте Tomcat Manager. Рано или поздно появятся проблемы с памятью. Лучше закрыть и запустить Tomcat.
Замените ссылки на  tomcat  ниже фактическим каталогом Tomcat на вашем компьютере.
     
### Linux и Mac{#linux-and-macs} 
1. Отключение Tomcat: Из командной строки используйте:  tomcat /bin/shutdown.sh
Используйте ps -ef | Груп Томкэт, чтобы увидеть, если / когда процесс был остановлен. (Это может занять минуту или две.) 
2. Удалить декомпрессированный ERDDAP™ Установка: в  tomcat /webapps
rm -rf erddap
3. Удалите старый файл erddap.war: В  tomcat /webapps используйте rm erddap.war
4. Скопируйте новый файл erddap.war из временного каталога в  tomcat /webapps
5. Перезапуск Tomcat и ERDDAP tomcat /bin/startup.sh
6. Посмотреть ERDDAP™ В вашем браузере проверить, что перезагрузка удалась.
     (Часто вам нужно попробовать несколько раз и подождать минуту, прежде чем увидеть. ERDDAP™ .)   
             
### Windows{#windows} 
1. Отключение Tomcat: из командной строки, используйте:  tomcat \\bin\\ shutdown.bat 
2. Удалить декомпрессированный ERDDAP™ Установка: в  tomcat /webapps
дель /S/Q erddap
3. Удалите старый файл erddap.war: В  tomcat \\webapps используйте del erddap.war
4. Скопируйте новый файл erddap.war из временного каталога в  tomcat \\webapps
5. Перезапуск Tomcat и ERDDAP tomcat \\bin\\startup.bat
6. Посмотреть ERDDAP™ В вашем браузере проверить, что перезагрузка удалась.
     (Часто вам нужно попробовать несколько раз и подождать минуту, прежде чем увидеть. ERDDAP™ .) 

Проблемы с обновлением ERDDAP Увидимся. [Раздел о дополнительной поддержке](/docs/intro#support) .
