[Android Studio 環境變數設定..](http://forum.cmyes.cc/)

安裝路徑 :

Android Studio = c:\program files\android\android studio

Android SDK = c:\user\XXX\Appdata\local\android\sdk



安裝過程 :

(A) 須先安裝 Java 版本: jdk-7u79-windows-x64.exe

安裝完成後出現 :

C:\Program Java\java\jdk1.7.0_79

在 C:\Program Files (x86)\ 不會出現 \java 換言之,不會在此目錄內安裝,是空的.



(1) android-studio-bundle-141.1903250-windows.exe

註: 上述安裝依照內定完成後,會出現錯誤提示->

does not point to a valid JVM installation error

(2) 需安裝 windows-jvm 檔名:msjavwu.exe



環境變數 : 如下 確記...注意大小寫.及結尾不可產生錯誤 ; 其在C:\ 之前面是否已有此符號[ ; ] 沒有的話,需自行增加加入.



(1)XXX 的使用者變數(u)

新增 -> [變數 =] Java_Home [值 =] C:\Program Files\Java\jdk1.7.0_79



(2)系統變數(s) 如下 確記...注意大小寫.及結尾不可產生錯誤 ; 其在C:\ 之前面是否已有此符號[ ; ] 沒有的話,需自行增加加入.

Path -> [編輯 =] -> [按插入動作,增加文字如下 =] -> C:\Program Files\Java\jdk1.7.0_79\bin;



============================================================================



安裝過程 :

安裝 :Java 版本 : jdk-8u45-windows.exe

C:\Program Files\Java\jre1.8.0_45\

安裝完成後出現 :

c:\Program Files (x86)\Java\jre1.8.0_45

c:\Program Files\java\jdk1.8.0_45

c:\Program Files\java\jre1.8.0_45



環境變數 : 如下 確記...注意大小寫.及結尾不可產生錯誤 ; 其在C:\ 之前面是否已有此符號[ ; ] 沒有的話,需自行增加加入.



(1)XXX 的使用者變數(u)

新增 -> [變數 =] Java_Home [值 =] C:\Program Files\Java\jdk1.8.0_45;



(2)系統變數(s) 如下 確記...注意大小寫.及結尾不可產生錯誤 ; 其在C:\ 之前面是否已有此符號[ ; ] 沒有的話,需自行增加加入.

Path -> [編輯 =] -> [按插入動作,增加文字如下 =] -> C:\Program Files (x86)\Java\jdk1.8.0_45\bin;