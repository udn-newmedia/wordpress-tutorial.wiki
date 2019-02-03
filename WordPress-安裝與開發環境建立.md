```
2019/2/3 yeefun
```

萬事起頭難。安裝與開發環境建立的過程常常十分繁瑣、地雷多，讓許多初學者望而生畏，終於放棄。

讀完本章，你將學會：

- 在本地端建立 WordPress 開發環境的原因；
- 如何安裝 MAMP 架站工具，並利用 MAMP 安裝 WordPress。

```
MAMP 版本：4.1.0
WordPress 版本：5.0.3
```

### 目錄

- [在自己電腦架設 WordPress 開發環境？為什麼？](#%E5%9C%A8%E8%87%AA%E5%B7%B1%E9%9B%BB%E8%85%A6%E6%9E%B6%E8%A8%AD-wordpress-%E9%96%8B%E7%99%BC%E7%92%B0%E5%A2%83%E7%82%BA%E4%BB%80%E9%BA%BC)
- [安裝 MAMP](#%E5%AE%89%E8%A3%9D-mamp)
- [下載 WordPress](#%E4%B8%8B%E8%BC%89-wordpress)
- [使用 MAMP 安裝 WordPress](#%E4%BD%BF%E7%94%A8-mamp-%E5%AE%89%E8%A3%9D-wordpress)
　　
<br />

## 在自己電腦架設 WordPress 開發環境？為什麼？

在開始製作佈景主題前，我們要先在自己電腦（本地端）上架設好 WordPress 開發環境。

一般來說，我們為了讓自己的網站能被其他人看到，除了購買網址，也會買一個[虛擬主機](http://www.blogfuntw.com/2013/04/web-hosting/)，並將 WordPress 檔案上傳到這個主機，而這個主機會提供 WordPress 所需的環境。

問題來了，如果最終 WordPress 檔都要上傳到遠端的虛擬主機，那為什麼還要在自己電腦架好開發環境呢？別人又看不到在本地端開啟的網站，究竟目的是什麼？

這是因為：

- 將檔案上傳到遠端主機需要時間，若程式修改太多次，會浪費很多時間在上傳；
- 放在網路上給別人看的網站應該是完好無缺的，所以我們會在本地端修改、測試，確認程式都沒有錯誤後，才上傳正式版本到虛擬主機。

既然如此，那 WordPress 需要什麼樣的開發環境？

主要有[網頁伺服器](https://zh.wikipedia.org/wiki/%E7%B6%B2%E9%A0%81%E4%BC%BA%E6%9C%8D%E5%99%A8)（Web Server）、[資料庫管理系統](https://zh.wikipedia.org/wiki/%E6%95%B0%E6%8D%AE%E5%BA%93%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F)（Database Management System）、[伺服端語言](http://blog.ywpu.me/2015/01/14-server-side-scripting-client-side.html)（Server-side Scripting）。

不過，建立環境是一件相當麻煩的事，所幸已經有軟體幫我們打包好了，它是 MAMP。

[`^TOP^`](#)

<br />

## 安裝 MAMP

MAMP 是一款免費的本地端伺服器架設工具，它能在 macOS、Windows 雙作業系統運行。

接下來，我們會在 Windows 運行由 MAMP 提供的 Apache（網頁伺服器）、MySQL（資料庫管理系統）和 PHP（伺服端語言）環境。

作業系統為 macOS 者，可參考這兩篇：

- [覺得開發環境設定很麻煩嗎，用MAMP安裝就對了！](https://progressbar.tw/posts/27)
- [開始利用MAMP設定WordPress開發環境](https://progressbar.tw/posts/31)

回到本教學。首先，到 [MAMP 官網](https://www.mamp.info/en/)下載免費軟體，點擊「Free Download」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/1.png)

[ 圖 1 ]

接著進到下載頁面，選擇下載 Windows 版本：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/2.png)

[ 圖 2 ]

下載完畢後，雙擊 exe 檔，會進入到安裝頁面：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/3.png)

[ 圖 3 ]

預設勾選「MAMP PRO」、「Install Apple Bonjour」，你可以將它們取消。

然後按「Next >」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/4.png)

[ 圖 4 ]

點選「I accept the agreement」，接著按「Next >」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/5.png)

[ 圖 5 ]

軟體預設安裝到「C:\MAMP」，也可以按旁邊的「Browse…」選擇安裝到其它地方。

選完後，按「Next >」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/6.png)

[ 圖 6 ]

到達這個頁面後，直接按「Next >」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/7.png)

[ 圖 7 ]

這頁會問你要不要在桌面建立 MAMP 圖示。

預設是勾選，如果取消，當你要啟用軟體，就要去原本安裝軟體的地方（預設是「C:\MAMP」，見「圖 6」），這樣比較麻煩。

勾選完後，按「Next >」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/8.png)

[ 圖 8 ]

到下一頁後，直接按「Install」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/9.png)

[ 圖 9 ]

電腦就會開始安裝囉！

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/10.png)

[ 圖 10 ]

等綠色進度條跑完，就會出現這個頁面，按下「Finish」，你就安裝完成了：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/11.png)

[ 圖 11 ]

這時，你會發現桌面多了一個 MAMP 圖示。如果沒有，就代表你剛剛在「圖 8」取消勾選了「Create a desktop icon」。

雙擊此圖示，啟用 MAMP，就進入到 MAMP 的使用介面啦：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/12.png)

[ 圖 12 ]

預設情況下，MAMP 會自動幫你打開 Apache Server 和 MySQL Server。

怎麼知道它們被打開了？請看右上角，有沒有看到「Apache Server」、「MySQL Server」這兩行字？這兩行字旁邊是不是都有綠色圓點？如果沒有，就代表它沒被開啟。

那怎麼把它們關掉？按下中間三個圖示的最右邊圖示「Stop Servers」。

到此，MAMP 安裝暫時告一段落，等等我們還會使用到它。現在，我們要來下載 WordPress。

[`^TOP^`](#)

<br />

## 下載 WordPress

進入到 [WordPress 官網](https://wordpress.org/)（建議到英文網站，中文網站有時更新較慢），點擊右上按鈕「Get WordPress」，會進入到[下載頁面](https://wordpress.org/download/)，並下載最新版本：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/13.png)

[ 圖 13 ]

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/14.png)

[ 圖 14 ]

下載完畢後，先解壓縮 zip 檔：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/15.png)

[ 圖 15 ]

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/16.png)

[ 圖 16 ]

解壓縮完後，電腦會自動跳出一個解壓縮後的文件夾，直接將此文件夾拉到桌面：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/17.png)

[ 圖 17 ]

現在，我們要透過 MAMP，安裝 WordPress，讓 WordPress 能在自己電腦中運行。

[`^TOP^`](#)

<br />

## 使用 MAMP 安裝 WordPress

首先，開啟 MAMP。前面說到，MAMP 預設會幫你打開 Server。如果你想取消此預設，可以按左上角的「MAMP/Preferences…」，進到「偏好設定」頁面：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/18.png)

[ 圖 18 ]

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/19.png)

[ 圖 19 ]

把第一個選項「Start Servers when starting MAMP」的勾選取消，下次啟動 MAMP 時，它就不會自動幫你打開 Server 了。

繼續停在這頁！這個「偏好設定」頁還能做很多事，把 WordPress 開發環境架設成功的關鍵就在這。

現在，請看上方導覽頁，找到「Ports」這行字，按下去：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/20.png)

[ 圖 20 ]

[Port](http://dsa.dsc.com.tw/KM/KMItem.aspx?s=0000000212)，中文叫「連接埠」，你可以把它想像成是一個房屋的門口，你必須透過這個門口，才能看到某些資料。一個房屋可以有好多門口，所以 port 也有好幾個；而一個 port 只能給一個 server 使用。

從「圖 20」可以看到，Apache 的 port 是 80，MySQL 的 port 是 3306。你可以按下「Set MAMP ports to default」，此時 port 的號碼會被改變：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/21.png)

[ 圖 21 ]

Apache 的 port 被改成 8888，MySQL 則被改成 8889。**注意，以下教學將會使用「圖 21」的 port 號碼。**



接下來，一樣看上方導覽頁，找到「Web Server」這行字，按下去：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/22.png)

[ 圖 22 ]

從「圖 22」可以看到，我們現在所使用的 WebServer 是 Apache，Document Root 則在「C:\MAMP\htdocs」。

重點來了！我們要更改 Document Root，把它連到我們剛剛拉到桌面的 WordPress 資料夾。按下「Select…」，選擇 WordPress 資料夾，按下「確定」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/23.png)

[ 圖 23 ]

該做的設定都做完囉！點擊左下角的「OK」。

如果你的 server 原本就已經開啟，你會看到它被自動關掉，再重新啟動；如果你原本就沒開，那請你按下最右邊圖示「Start Servers」。

等到 Apache 與 MySQL 的綠圓點都亮起來後，你就可以按下中間三個圖示的最中間圖示「Open WebStart page」，電腦會自動開啟一個網頁。網頁長這樣：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/24.png)

[ 圖 24 ]

嗯？要怎麼進到 WordPress 安裝頁面呢？請看上方網址列，你應該會看到：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/25.png)

[ 圖 25 ]

有沒有發現 8888 就是我們剛剛為 Apache 設定的 port 號？把這行網址改成「localhost:8888」，你就會看到 WordPress 的安裝頁面囉！它長這樣：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/26.png)

[ 圖 26 ]

一開始 WordPress 會叫你先挑選語言。捲到最底，選擇「繁體中文」，然後按下「繼續」，就會進入到這個頁面：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/27.png)

[ 圖 27 ]

直接按下「衝吧！」，你會看到：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/28.png)

[ 圖 28 ]

接下來的步驟相當重要。

先不要動這頁。

另開一個新分頁，在網址列打上「localhost:8888/MAMP/」，進入到「圖 24」的畫面，從上方導覽列中找尋「Tools」，點下去，再點「phpMyAdmin」，你會進到管理 MySQL 資料庫的介面：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/29.png)

[ 圖 29 ]

現在，我們要來創建一個資料庫。從上方導覽列中找到「Databases」，點下去：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/30.png)

[ 圖 30 ]

在「Create database」下方欄位填上資料庫名稱（本教學使用「demo」這個名稱，你可以取你自己喜歡的名字）。填完後，按右方的「Create」按鈕，一個新的資料庫就建立囉：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/31.png)

[ 圖 31 ]

電腦會自動進到你剛創建的資料庫。什麼事都不用做，直接按最左上方藍黃色的「phpMyAdmin」標題回到首頁。然後從上方導覽列中找到「User accounts」，點下去，你會看到：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/32.png)

[ 圖 32 ]

現在，我們要來新增一個使用者。請你點擊「圖 32」紅框處的「Add user account」，你會進到設定使用者的頁面：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/33.png)

[ 圖 33 ]

請見「圖 33」的紅框處。

- 在「User name」填上使用者名稱（本教學使用「admin」，你可以取你自己喜歡的名字）；
- 在「Password」填上密碼（本教學使用「admin」，你可以設定你自己喜歡的密碼）；
- 在「Re-type」欄位再填一次密碼。

把名稱與密碼記起來，我們馬上就會用到。

「Host name」的部分，將「Any host」改成「Local」，旁邊的「%」會被自動改成「localhost」。

接著，往下捲到「Global privileges」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/34.png)

[ 圖 34 ]

點擊「Check all」藍色字，給予使用者最高權限。接著，往下捲到最底，最右下方有一個「Go」，按下去，你就成功新增一個使用者了：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/35.png)

[ 圖 35] 

再按一次導覽列中的「User accounts」，你會看到自己剛新增的使用者出現在使用者帳戶欄位中：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/36.png)

[ 圖 36 ]

已經快要完成了！切換到我們剛才先暫時不動的 WordPress 安裝頁面（見「圖 28」），接著：

- 在「資料庫名稱」填上你剛剛建立的資料庫名稱；
- 在「使用者名稱」填上你剛剛創建的使用者名稱；
- 在「密碼」填上你剛剛設定的密碼；
- 把「資料庫主機位址」的「localhost」改成「localhost:8889」（有沒有發現 8889 就是我們在 MAMP 為 MySQL 設定的 port 號？）；
- 「資料表前綴」可以用預設的「wp\_」，本教學把它改成「demo\_」。

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/37.png)

[ 圖 37 ]

然後按下「傳送」，等幾秒鐘，你就會看到：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/38.png)

[ 圖 38 ]

然後按下「執行安裝」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/39.png)

[ 圖 39 ]

離安裝完成只剩最後一哩路了！

取好你的網站標題、使用者名稱與密碼（這裡的「使用者名稱」與「密碼」會在進入 WordPress 後台時用到，務必記住），並填上你常用的電子郵件。

「阻擋搜尋引擎索引這個網站」可勾可不勾，如果你只是練習，建議勾選。

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/40.png)

[ 圖 40 ]

填寫完畢後，按下「安裝 WordPress」，等待片刻，一個新的網站就建立起來啦！

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/41.png)

[ 圖 41 ]

咦……但，網站在哪？

不用急，把網址列改成「localhost:8888」，按下 Enter：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/42.png)

[ 圖 42 ]

一個漂亮的網站出現在眼前──大功告成！

在結束本章之前，我們再學習怎麼進入後台。

到網址列打上「localhost:8888/wp-admin」，你會進到登入頁面：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/43.png)

[ 圖 43 ]

打上你剛剛在 WordPress 安裝時設定的使用者名稱與密碼（見「圖 39」），按下「登入」：

![](https://github.com/udn-newmedia/wordpress-tutorial/blob/master/%E5%AE%89%E8%A3%9D/img/44.png)

[ 圖 44 ]

這就是 WordPress 的後台，功能相當多。你可以試著自己新增一個文章或頁面，或玩玩其它功能（比如「工具」或「設定」），熟悉一下後台介面。

大致摸清楚後台的輪廓後，就可以進到下一章，學習怎麼從頭建立一個佈景主題吧！