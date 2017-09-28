* node.js
* npm
* electron
* [ ]中填文字，( )中填網址，即可使用超連結。
* [超連結測試](https://github.com/nodejs-tw/nodejs-wiki-book/blob/master/zh-tw/node_npm.rst)
* process.versions.node(顯示node版本資訊)

# Destructing Assignment

```
const electron = require('electron')
const app = electron.app
const BrowserWindows = electron.BrowserWindow
```
為 ES6 新增的語法，可看 MDN 上的介紹 新版寫法：

```
const {app, BrowserWindows} = require('electron')
```
* 打開到有index的資料夾，然後輸入electron .
* electron將會開一個新視窗
