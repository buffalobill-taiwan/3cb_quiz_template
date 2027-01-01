# 3cb_quiz_template

可直接部署到 GitHub Pages 的 Three Card Blind 猜牌模板。以靜態檔案運作，預覽時在這個目錄執行 `python3 -m http.server 8000`，開啟 `http://localhost:8000/` 並輸入 `Forest`。

## 建立新題目

1. 將此 repo 設為 GitHub Template Repository。用 **Use this template** 建立新 repo，再 clone 新 repo。
2. 編輯 `quiz-config.js`，設定題名、首頁提示、公開網址、分享檔名及專屬存檔 key。公開網址使用帶結尾斜線的完整網址，Others 會省略本站的連結。
3. 換上自己的 `answers.js`、`rule.html`、`note.html` 和圖片。題庫沿用既有的 `code` 和 `hashes` 格式，第一個 hash 是該題的存檔 ID。外觀覆寫放在 `site.css`，可用 `--quiz-background-image: url("./img/background.jpg");` 設定背景。
4. 如需 nonono，在 `quiz-config.js` 裡把 `nonono` 換成下方的設定，並放入自己的圖片。一般題目可使用 `null`。
5. 在 GitHub Pages 設定中部署預設分支的根目錄。

```js
nonono: {
  guesses: ["Thassa's Oracle", 'Laboratory Maniac'],
  image: './img/reaction.png',
  imageAlt: 'Card reaction',
  separator: ' ',
},
```

若要在重新載入後切換入門提示，可在設定中加入 `starterAnswerIds`，填入入門答案各自的存檔 ID。

## 更新共用程式

共用檔案是 `index.html`、`script.js`、`style.css` 和 `others.html`。牌名比對、解答顯示與覆蓋、進度重設、分享及 Others 連結都在這裡維護。

1. 在公開的模板 repo 發布正式 GitHub Release，tag 使用 `v1.0.0` 這類格式。更新共用行為時編輯模板，再發布新版本。
2. 在各題目 repo 的 Actions variables 設定 `QUIZ_TEMPLATE_REPO` 為模板的 `owner/3cb_quiz_template`，並在 Actions 的 Workflow permissions 啟用 **Allow GitHub Actions to create and approve pull requests**。
3. **Sync shared quiz files** 每日檢查最新正式版本，也可手動執行。共用檔案有差異時會針對預設分支建立或更新同步 PR。審查並合併 PR 後，各站會用自己的部署流程發布。

同步 PR 只包含四個共用檔案。題庫、各站設定、規則、圖片和樣式覆寫都由各站管理。已合併的共用檔案直接存放在各站 repo，遊戲執行時無需存取模板。若 GitHub 要求審核機器人建立的 PR 檢查，可在 PR 頁面核准執行。

## 遷移既有題目

先在各站分支加入 `quiz-config.js`、`site.css` 和同步 workflow，並匯入四個共用檔案。沿用本站目前的存檔 key 和原本的 `answers.js`，把舊首頁的題名、提示及 nonono 設定填入 `quiz-config.js`，自訂外觀移到 `site.css`。原有的規則和備註頁可以繼續使用。確認舊進度、作答和分享流程都可以使用後，再部署該站。
