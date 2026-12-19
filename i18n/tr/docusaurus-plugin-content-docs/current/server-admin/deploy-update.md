---
sidebar_position: 2
---
# Update Update Update Update Update Update Update
Bir Varan Güncelleme Nasıl Yapılır ERDDAP™ Your Server

## Değişiklikler Değişiklikler Değişiklikler{#changes} 
1. listelenen değişiklikleri yapın [Değişiklikler Değişiklikler Değişiklikler](/changes) Bölümde "Things ERDDAP™ Yöneticilerin Bilmeniz ve Yapması Gerekiyor” ERDDAP™ Kullandığınız sürümden beri sürümler.
     
##  Java  {#java} 
2. Eğer yükseltme yapıyorsanız ERDDAP™ 2.18 veya aşağıda, geçmek zorundasınız Java 25 (veya yeni) Ve ilgili Tomcat 10. Düzenli olarak bakınız ERDDAP™ yükleme talimatları için yükleme talimatları [ Java ](/docs/server-admin/deploy-install#java) ve [Tomcat](/docs/server-admin/deploy-install#tomcat) . Ayrıca kopyasını kopyalamanız gerekecek _tomcat_/content/erddap Eski Tomcat kurulumunuzdan yeni Tomcat kurulumuna dizin.

## Download Download Download Download Download{#download} 
3. Download Download Download Download Download [Heddap.war](https://github.com/ERDDAP/erddap/releases/download/v2.31.5/ERDDAP-2.31.5.war)   into    into    `tomcat /webapps` .
     (2.31.5, 720,290,032 bytes, SHA256=a4b70f8084ac099d2b0fa4bacb9ccef28b21dd35af8495b60781adffbd2af4, 2026-12-18) 
     
## mesajlar.xml{#messagesxml} 
4. 
    * Ortak: Eğer yükseltme yapıyorsanız ERDDAP™ 1.46 (veya yukarıdan aşağıya veya) Ve sadece standart mesajları kullanırsınız, yeni standart mesajlar.xml otomatik olarak kurulacaktır. (.class dosyaları arasında erddap.war) .
         
    * Nadir: Eğer yükseltilirseniz ERDDAP™ 1.44 (veya aşağıda veya aşağıda) ,
Eski mesajları silebilirsiniz.xml dosyası:
         _tomcat_/content/erddap /messajlar.xml .
Yeni standart mesajlar.xml otomatik olarak kurulacak (.class dosyaları arasında erddap.war) .
         
    * Nadir: Her zaman standart mesajlar için değişiklikler yaparsanız.xml dosyası (yerinde) ,
Bu değişiklikleri yeni mesajlar için yapmanız gerekir.xml dosyası (bu da bu)
WEB-INF/classes/gov/noaa/pfel/erddap/util/messajlar.xml after erddap.war is decomed by Tomcat.
         
    * Nadir: Özel mesajlar tutarsanız.xml dosyasında _tomcat_/content/erddap /,
Anlamanız gerekir (Diff) Varsayılan mesajlarda hangi değişiklikler yapılmıştır.xml (bu yeni erddap.war’da yeni bir hatadır.
WEB-INF/classes/gov/noaa/pfel/erddap/util/messajlar.xml) ve özel mesajlarınızı değiştirir.xml dosyasını buna göre.
         
## Yükleme{#install} 
5. Yeni yükleme ERDDAP™ Tomcat:
\\* Tomcat Manager kullanmıyor. Er ya da geç PermGen hafıza sorunları olacak. Gerçekten kapanmak ve Tomcat başlatmak daha iyidir.
\\* Bilgisayarınızda gerçek Tomcat rehberi ile aşağıda  tomcat  için referansları değiştirin.
     
### Linux ve Macs{#linux-and-macs} 
1. Shutdown Tomcat: Bir komut hattından, kullanın:  tomcat /bin/shutdown.sh
Ve ps kullanır -ef | Grep tomcat, eğer / işlem durdurululduğunda görmek için. (Bir dakika veya iki sürebilir.) 
2. Decomed ERDDAP™ Kurulum:  tomcat /webapps içinde, kullanım
rm -rf erddap
3. Eski erddap.war dosyası:  tomcat /webapps'te, rm hatalı kullanın.war dosyası.
4. Yeni erddap.war dosyasını  tomcat /webapps'a geçici diziden kopyalayın.
5. Tomcat ve Restart Tomcat ERDDAP :  tomcat /bin/startup.sh
6. View View View View ERDDAP™ Tarayıcınızda yeniden başlatmanın başarılı olduğunu kontrol edin.
     (Genellikle, birkaç kez denemek ve gördüğünüzden bir dakika beklemek zorundasınız ERDDAP™ .)   
             
### Windows Windows Windows{#windows} 
1. Shutdown Tomcat: Bir komut hattından, kullanın:  tomcat Monbin shutdown.bat 
2. Decomed ERDDAP™ Kurulum:  tomcat /webapps içinde, kullanım
del /S /Q erddap
3. Eski erddap.war dosyası:  tomcat Sanwebapps'te, del erddap kullanın.
4. Yeni erddap.war dosyasını geçici diziden  tomcat Gwebapps'a kopyalayın.
5. Tomcat ve Restart Tomcat ERDDAP :  tomcat Monbin Oakstartup.bat
6. View View View View ERDDAP™ Tarayıcınızda yeniden başlatmanın başarılı olduğunu kontrol edin.
     (Genellikle, birkaç kez denemek ve gördüğünüzden bir dakika beklemek zorundasınız ERDDAP™ .) 

Problemleri Güncellemeler ERDDAP Bak bizim [Bölüm almak için ek destek](/docs/intro#support) .
