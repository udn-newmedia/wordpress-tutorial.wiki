## 為何要在自己電腦架設 WordPress 開發環境

在開始製作佈景主題前，我們要先在自己電腦（本地端）上架設好 WordPress 開發環境。

一般來說，我們為了讓自己的網站能被其他人看到，除了購買網址，也會買一個[虛擬主機](http://www.blogfuntw.com/2013/04/web-hosting/)，並將 WordPress 檔案上傳到這個主機，而這個主機會提供 WordPress 所需的環境。

問題來了，如果最終 WordPress 檔都要上傳到遠端的虛擬主機，那為什麼還要在自己電腦架好開發環境？目的是什麼？

這是因為：

- 將檔案上傳到遠端主機需要時間，若程式修改太多次，會浪費很多時間在上傳；
- 我們希望他人看到的網站是完好無缺的，所以我們會在本地端修改、測試，確認都沒有錯誤後，才上傳正式版到虛擬主機。

既然如此，那 WordPress 需要什麼樣的開發環境？

主要有[網頁伺服器](https://zh.wikipedia.org/wiki/%E7%B6%B2%E9%A0%81%E4%BC%BA%E6%9C%8D%E5%99%A8)（Web Server）、[資料庫管理系統](https://zh.wikipedia.org/wiki/%E6%95%B0%E6%8D%AE%E5%BA%93%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F)（Database Management System）、[伺服端語言](http://blog.ywpu.me/2015/01/14-server-side-scripting-client-side.html)（Server-side Scripting）。

不過，建立環境是一件相當麻煩的事，所幸已經有軟體幫我們打包好了，它是 MAMP。

## 安裝 MAMP

MAMP 是一款免費的本地伺服器架設工具，它能運行在 macOS 和 Windows 雙作業系統。

接下來，我們會在 Windows 運行由 MAMP 提供的 Apache（網頁伺服器）、MySQL（資料庫管理系統）和 PHP（伺服端語言）環境。

作業系統為 macOS 者，可見這兩篇：

- [覺得開發環境設定很麻煩嗎，用MAMP安裝就對了！](https://progressbar.tw/posts/27)
- [開始利用MAMP設定WordPress開發環境](https://progressbar.tw/posts/31)

首先，到 [MAMP 官網](https://www.mamp.info/en/)下載免費軟體，點擊「Free Download」：