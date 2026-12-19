---
sidebar_position: 2
---
# 更新
如何对现有文件进行更新 ERDDAP™ 在您的服务器上

## 变动{#changes} 
1. 更改列表 [变动](/changes) 在题为“事项”的一节中 ERDDAP™ 管理者需要知道和做" ERDDAP™ 自你使用的版本以来的版本。
     
##  Java  {#java} 
2. 如果你正在升级 从 ERDDAP™ 您需要切换到 Java 第25条 (或更新) 和相关的Tomcat 10. 见常规 ERDDAP™ 安装指令 [ Java ](/docs/server-admin/deploy-install#java) 和 [汤姆猫](/docs/server-admin/deploy-install#tomcat) 您还需要复制您的 _tomcat_/content/erddap 从旧的Tomcat安装到新的Tomcat安装的目录。

## 下载{#download} 
3. 下载 [战争](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) 改为 `Tomcat/网络应用程序` 。 。 。
     (版本2.31.5,720,290,032字节,SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21d35af8495b6075981adffbd2af4,日期为2026-12-18) 
     
## 信件. xml{#messagesxml} 
4. 
    * 常见 : 如果你正在升级 从 ERDDAP™ 1.46版本 (或以上) 您只需使用标准消息,新标准消息.xml将自动安装 (在通过 erddap.war 的类文件中) 。 。 。
         
    * 稀有:如果您正在升级 ERDDAP™ 1.44版 翻译: (或以下) , (中文).
您必须删除旧信件.xml 文件 :
         _tomcat_/content/erddap (原始内容存档于2018-09-26). messages.xml.
将自动安装新标准消息. xml (在通过 erddap.war 的类文件中) 。 。 。
         
    * 稀释:如果您总是修改标准消息. xml 文件 (到位) , (中文).
您需要对新信件.xml文件(即
WEB-INF/class/gov/noaa/pfel/erddap/util/messages.xml 在erddap.war后被Tomcat解压.
         
    * 稀有: 如果您在其中维护自定义消息. xml 文件 _tomcat_/content/erddap / , (中文(简体) ).
你必须要想清楚 (通过 diff) 对默认信件.xml(在新 erddap.war中是)做了哪些修改?
WEB-INF/classes/gov/noaa/pfel/erddap/util/messages.xml),并相应修改您的自定义消息.xml文件.
         
## 安装{#install} 
5. 安装新 ERDDAP™ 在汤姆卡特:
别用Tomcat经理 迟早会有PermGen的记忆问题. 最好关掉并启动Tomcat。
将下面的引用 tomcat 替换为计算机上的实际Tomcat目录.
     
### Linux 和 麦克斯{#linux-and-macs} 
1. 关闭Tomcat:从命令行,使用: tomcat /bin/shutdown.sh
并使用 ps -ef | grep tomcat 以查看进程是否/ 何时停止 。 (可能需要一两分钟。) 
2. 删除已解压 ERDDAP™ 安装: 在 tomcat /webapps中,使用
rm - rf 德语
3. 删除旧的 erddap.war 文件: 在 tomcat /webapps中,使用 rm erddap.war
4. 将新 erddap.war 文件从临时目录复制到  tomcat /webapps
5. 重新启动Tomcat和 ERDDAP : 使用 tomcat /bin/启动.sh
6. 视图 ERDDAP™ 在浏览器中检查重新启动是否成功。
     (经常,你必须尝试几次 等待一分钟,然后你看到 ERDDAP™ 。 。 。)   
             
### 窗口{#windows} 
1. 关闭 Tomcat: 从命令行开始, 使用:   tomcat \\ \\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\ shutdown.bat 
2. 删除已解压 ERDDAP™ 安装: 在 tomcat /webapps中,使用
德尔/S/Q 尔达普
3. 删除旧的 erddap. war 文件: 在 tomcat  webapps中, 使用 del erddap. war
4. 将新 erddap.war 文件从临时目录复制到  tomcat %webapps
5. 重新启动Tomcat和 ERDDAP : 使用 tomcat \\  bin\\启动.bat
6. 视图 ERDDAP™ 在浏览器中检查重新启动是否成功。
     (经常,你必须尝试几次 等待一分钟,然后你看到 ERDDAP™ 。 。 。) 

问题更新 ERDDAP 看到我们的 [关于获得额外支助的章节](/docs/intro#support) 。 。 。
