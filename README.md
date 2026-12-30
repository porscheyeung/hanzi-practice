# 一筆一畫

[開啟中文版練字紙製作器](https://porscheyeung.github.io/hanzi-practice/)

靜態繁體中文練習紙製作器。輸入內容留在本機，預覽和 PDF 使用同一個版面繪製程序。沒有後端、遙測或第三方執行碼。

## 使用

以瀏覽器開啟 index.html，保留旁邊的 fonts 目錄、app.js 和 style.css。亦可在此目錄執行 `python3 -m http.server 8000`，然後開啟 http://localhost:8000/ 。

整詞模式使用空格、逗號或換行分隔。段落模式保留標點。逐字模式沿同一行安排範字和描寫字。直寫由右至左。清空文字可印空白格紙。按「更多設定」可調整標題、空白練習次數、字體比例、格線顏色及姓名欄。每次最多製作 60 頁，建議在平板分批處理長篇文字。

PDF 為 A4 直向、約 300 dpi 的影像頁面，以保留楷書外觀。列印時選擇原大 100%。如有缺字提示，請先核對預覽。不同地區的字形有差異，請參照學校提供的範字。

## GitHub Pages

此網站使用 `gh-pages` 分支的根目錄發佈。更新 `main` 後，將通過測試的版本同步到 `gh-pages` 即可。

## 字型來源

以下三款字型已轉成 WOFF2，隨附原作版權資料及 [SIL Open Font License 1.1](fonts/OFL.txt)。

- [芫茜雅楷 JyunsaiKaai](https://github.com/ItMarki/jyunsaikaai)
- [芫荽 Iansui](https://github.com/ButTaiwan/iansui)
- [霞鶩文楷 TC](https://github.com/lxgw/LxgwWenkaiTC)
