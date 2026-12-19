---
sidebar_position: 2
---
# 更新
如何更新已有的 ERDDAP™ 在您的伺服器上

## 變更{#changes} 
1. 在 [變更](/changes) 中 ERDDAP™ 管理者需要知道和做 ERDDAP™ 版本自你使用的版本。
     
##  Java  {#java} 
2. 如果你是升級自 ERDDAP™ 2.18或以下版本,需要切換到 Java 25 (或更新) 和相關的托姆卡特10。 常見 ERDDAP™ 安裝指令 [ Java ](/docs/server-admin/deploy-install#java) 和 [托姆卡特](/docs/server-admin/deploy-install#tomcat) 。你也要复制你的 _tomcat_/content/erddap 從你以前的Tomcat安裝到新的Tomcat安裝的目錄

## 下載{#download} 
3. 下載 [戰爭](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war) 切入 `tomcat/ webapps 中` .
     (2.31.5,720,290,032字節,SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21d35af8495b6075981adffbd2af4,日期2026-12-18) 
     
## 信件. xml{#messagesxml} 
4. 
    * 常见 : 如果你是升級自 ERDDAP™ 1.46版本 (或以上) 您只需使用標準訊息, 新的標準訊息. xml 會自動安裝 (通過 erddap.war 的類別檔案中) .
         
    * 稀有:如果您正在從 ERDDAP™ 1.44版本 (或以下) ,
您必須刪除舊信件. xml 檔 :
         _tomcat_/content/erddap /消息.xml.
新的標準訊息. xml 會自動安裝 (通過 erddap.war 的類別檔案中) .
         
    * 稀有: 如果你總是修改標準信件. xml 檔 (已就位) ,
您需要修改新信件.xml 檔(即
WEB-INF/class/gov/noaa/pfel/erddap/util/messages.xml 在 erddap.
         
    * 稀有 : 如果您保持自訂信件. xml 檔 in _tomcat_/content/erddap /,
你需要弄清楚 (通过 diff) 預設信件. xml( 在新 erddap. war 中為
WEB-INF/ classes/gov/noaa/pfel/erddap/util/messages.xml),並依此修改您的自訂信件.xml檔案 。
         
## 安裝{#install} 
5. 安裝新 ERDDAP™ 在Tomcat:
不要用Tomcat經理 遲早會有PermGen記憶問題 最好關閉和啟動Tomcat。
用電腦上真正的Tomcat目錄來取代下面的引用  tomcat 。
     
### Linux 和 macs{#linux-and-macs} 
1. 關閉 Tomcat: 從命令行, 使用:  tomcat /bin/shutdown.sh
使用 ps -ef | grep tomcat 看是否/ 當此行程停止 。 (可能需要一兩分鐘) 
2. 移除已解壓 ERDDAP™ 安裝: 在  tomcat /webapps 中,使用
rm - rf erddap
3. 刪除舊的 erddap. war 檔案: 在  tomcat /webapps 中, 使用 rm erddap. war 。
4. 將新 erddap.war 檔案從临时目錄复制到  tomcat /webapps
5. 重新啟動Tomcat和 ERDDAP : 使用 tomcat /bin/啟動.sh
6. 查看 ERDDAP™ 在您的瀏覽器中檢查重启是否成功 。
     (通常你得試一下 等一等 ERDDAP™ .)   
             
### 視窗{#windows} 
1. 關閉 Tomcat: 從命令行來, 使用:   tomcat \\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\ shutdown.bat 
2. 移除已解壓 ERDDAP™ 安裝: 在  tomcat /webapps 中,使用
del /S/Q 字元
3. 刪除舊的 erddap. war 檔案: 在  tomcat  webapps 中, 使用 del erddap. war 。
4. 將新 erddap.war 檔案從暫時目錄复制到  tomcat %webapps
5. 重新啟動Tomcat和 ERDDAP : 使用 tomcat &#123;&#125;bin\\ sartup.bat
6. 查看 ERDDAP™ 在您的瀏覽器中檢查重启是否成功 。
     (通常你得試一下 等一等 ERDDAP™ .) 

更新問題 ERDDAP 看我們 [得到更多支持的部分](/docs/intro#support) .
