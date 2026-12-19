---
sidebar_position: 2
---
# ニュース
既存の更新を行う方法 ERDDAP™ サーバー

## 変更点{#changes} 
1. リストされた変更を作る [変更点](/changes) "Things" というセクションで ERDDAP™ 管理者は知っておく必要があります。 ERDDAP™ 使っているバージョンからバージョン。
     
##  Java  {#java} 
2. からアップグレードする場合 ERDDAP™ バージョン 2.18 以下, 切り替える必要があります。 Java 25 日 (または新しい) 関連するTomcat 10. 定番を見る ERDDAP™ 取付けの指示のための [ Java ](/docs/server-admin/deploy-install#java) そして、 [トムキャット](/docs/server-admin/deploy-install#tomcat) . コピーする必要もあります _tomcat_/content/erddap 古いTomcatインストールから新しいTomcatインストールまでのディレクトリ。

## ダウンロード{#download} 
3. ダウンロード [erddap.warの](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)   に `tomcat/webappsの使い方` . .
     (バージョン 2.31.5、720、290、032 バイト、SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b60981adffbd2af4、日付 2026-12-18) 
     
## メッセージ.xml{#messagesxml} 
4. 
    * 共通: からアップグレードする場合 ERDDAP™ バージョン 1.46 (以上) そして、標準的なメッセージだけを使用して下さい、新しい標準メッセージ.xmlは自動的に取付けられます (.class ファイルを erddap.war 経由で) . .
         
    * まれ: からアップグレードする場合 ERDDAP™ バージョン 1.44 (以下) ,
古い message.xml ファイルを削除する必要があります。
         _tomcat_/content/erddap /messages.xml .
新しい標準メッセージ.xml は自動的にインストールされます。 (.class ファイルを erddap.war 経由で) . .
         
    * まれ: いつも標準メッセージ.xmlファイルに変更を加えると (設置場所) ,
これらの変更を新しい message.xml ファイルにする必要があります(これは
WEB-INF/classes/gov/noa/pfel/erddap/util/messages.xml 以降 erddap.war は Tomcat によって非圧縮されます。
         
    * まれに:カスタムメッセージ.xmlファイルを維持している場合は _tomcat_/content/erddap /,
あなたが把握する必要があります (差分による) デフォルトメッセージ.xml に何が変更されたか (新しい erddap.war にある)
WEB-INF/classes/gov/noa/pfel/erddap/util/messages.xml は、カスタム メッセージ.xml ファイルをそれに応じて変更します。
         
## インストール{#install} 
5. 新規インストール ERDDAP™ Tomcatで:
\\* Tomcat マネージャーは使用しないでください。 PermGen メモリの問題は、もうしばらくお待ちください。 実際にシャットダウンして起動する方が良いです。
\\* コンピューターの実際のTomcatディレクトリで、 tomcat に参照を置換します。
     
### LinuxとMac{#linux-and-macs} 
1. Shutdown Tomcat:コマンドラインから、 tomcat /bin/shutdown.sh を使用します。
ps -ef を使う | grep tomcat は、プロセスが停止した時/時を確認します。 (1分か2分かかる場合があります。) 
2. decompressed を削除 ERDDAP™ インストール:  tomcat /webapps で、使用して下さい
rm -rf エルダップ
3. 古い erddap.war ファイルを削除します:  tomcat /webapps で、rm erddap.war を使用します。
4. 一時的なディレクトリから  tomcat /webapps に新しい erddap.war ファイルをコピーする
5. Tomcatを再起動し、 ERDDAP :  tomcat /bin/startup.sh を使う
6. ニュース ERDDAP™ ブラウザでは、再起動が成功したことを確認します。
     (数回試してみると、目の前で1分待ちます ERDDAP™ . .)   
             
### ウィンドウズ{#windows} 
1. コマンド・ラインから:  tomcat \bin\\ shutdown.bat 
2. decompressed を削除 ERDDAP™ インストール:  tomcat /webapps で、使用して下さい
デル /S / Q erddap
3. 古い erddap.war ファイルを削除します:  tomcat \\webapps で、 del erddap.war を使用します。
4. 一時的なディレクトリから  tomcat \\webapps に新しい erddap.war ファイルをコピーする
5. Tomcatを再起動し、 ERDDAP :  tomcat \bin\\startup.bat を使う
6. ニュース ERDDAP™ ブラウザでは、再起動が成功したことを確認します。
     (数回試してみると、目の前で1分待ちます ERDDAP™ . .) 

トラブル更新 ERDDAP お問い合わせ [追加サポートを受けるセクション](/docs/intro#support) . .
