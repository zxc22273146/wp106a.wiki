# 馮志揚的筆記
* node.js
* npm
* electron
* [ ]中填文字，( )中填網址，即可使用超連結
* [超連結測試](https://github.com/nodejs-tw/nodejs-wiki-book/blob/master/zh-tw/node_npm.rst)
* process.versions.node(顯示node版本資訊)

# Destructing Assignment

```
const electron = require('electron')
const app = electron.app
const BrowserWindows = electron.BrowserWindow
```
為 ES6 新增的語法，可看MDN上的介紹 新版寫法：

```
const {app, BrowserWindows} = require('electron')
```
* 打開到有index的資料夾，然後輸入electron .
* electron將會開一個新視窗

```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>視窗程式設計介紹</title>
  </head>
  <body>
    <h1>視窗程式設計介紹</h1>
    這堂課是由陳鍾誠老師所開，使用electron語法來寫出視窗。<br>
    
    <p>在上課前你應該......<br>
    先安裝好 electron.js 的執行環境。<br>
    先安裝 node.js -- https://nodejs.org/en/<br>
    npm install electron --save-dev --save-exact<br>
    想要執行哪個專案，就打下列指令<br>
    指令： electron 《專案路徑》<br>
    範例： electron 01-hello/a<br>
    接著請點選該專案路徑，然後閱讀程式碼。<br>
    範例： 01-hello/a</p>
  </body>
</html>
```