## 安裝 Android 開發工具
Android 提供免費而且跨平台的整合開發環境，只要電腦能連接上網路，我們隨時都能下載相關工具下來，並開始開發 Android 應用程式。 有了輕鬆易用的開發工具，我們可以把心力專注於如何將想法實現到應用程式上。

系統需求
撰寫 Android 的應用程式，需要一套個人電腦系統。至於作業系統的部份，幾個主流作業系統都有支援。

支援的作業系統如下：

Windows XP 或之後版本
Mac OS X 10.5.8 或之後版本
Linux (官方是在 Ubuntu 上測試)
我們需要安裝一些 Android 開發環境所需的程式工具，這些工具都是可以免費上網取得的：

JDK 6以上
只安裝 Java 運行環境(JRE) 是不夠的，你需要安裝的是Java開發環境 (JDK)。
各平台的 JDK 可以前往 http://www.oracle.com/technetwork/java/index.html 網站，選擇「Previous Releases」連結，找到Java標準版(Java SE)連結後下載對應平台的Java SE版本。
Mac OS X 作業系統則已內建 JDK，可以通過「應用程式/工具程式/Java偏好設定」來調整預設的Java版本。

可以在命令行上輸入 「java -version」 來查看目前系統上已安裝的 java 版本(java 版本需為 1.6)。
要注意的是 Android 與 Java Gnu 編譯器 (gcj) 還不相容。
Eclipse IDE，一個多用途的開發工具平台。
你可以下載安裝 Eclipse 3.6 (代號 Helios) 以上版本。 請注意你選擇的版本需包含 Eclipse Java 開發工具擴充套件(Java Development Tool Plugin, JDT)。 大多數 Eclipse IDE 包中都已含有 JDT 擴充套件。若對 Eclipse 平台不熟悉的話，建議直接選擇 「for Java Developers」版本來下載。
ADT，基於 Eclipse 的 Android 開發工具擴充套件 (Android Development Tools plugin)。
Android SDK，Android 程式開發套件，包含 Android 手機模擬器(Emulator)。
其他開發環境工具（非必要安裝）
o 各平台上需要自動編譯的話可以自行安裝 Apache Ant 1.8 或之後版本。 o NetBeans、IDEA 等開發平台亦有推出自己的 Android 開發工具，但本書中還是以討論官方基於 Eclipse 平台的開發工具為準，其他平台不予涉及。
安裝流程
假設讀者已先安裝了 JDK 6。

現在可前往 http://developer.android.com/sdk/index.html 下載包含 Eclipse，ADT擴充套件，Android SDK的開發套件包。解壓縮後點選「Eclipse」圖示，即可開始使用。