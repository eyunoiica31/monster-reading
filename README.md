# 卡皮巴拉讀書任務

給國小中年級的中文閱讀遊戲。原創卡皮巴拉故事，全部附直排注音，搭配「長卡皮」練習讀懂長的數學應用題。

直接打開 `index.html` 就能玩，不需要安裝或編譯。用 GitHub Pages 的話，選 `main` 分支的根目錄即可。

| 檔案 | 內容 |
| --- | --- |
| `index.html` | 畫面與程式 |
| `story.js`、`story2.js`、`story3.js`、`story4.js` 到 `story7.js` | 故事和長卡皮的題目 |
| `zhuyin.js` | 注音表與破音字 |
| `tokens.css` | Monster Mission 的顏色、間距、陰影 |
| `a/` | 角色圖片 |

閱讀紀錄存在瀏覽器裡，不會上傳。

加長一本書：把新章節加在 `CHAPTERS` 的最後、題目加在 `BOSSES` 的最後，再把章節編號寫進 `BOOKS` 的 `ids`。故事用到新的字，要在 `zhuyin.js` 補上讀音。
