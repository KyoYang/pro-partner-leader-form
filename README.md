# 葡眾團隊管理工具 領導人需求評估表 — 公開網頁版

公開表單頁：`index.html`
後台說明頁：`admin.html`

## 這個 repo 是什麼

- 公開網頁版評估表，6 個部分、22 題、14 組必填，即時 0–100 需求強度分數和填寫進度。
- 填完直接 POST 到同一份 Google 表單後台，不用登入、不用複製回傳。
- Google 表單：https://docs.google.com/forms/d/e/1FAIpQLScWzyMlzuFnztu8pgaTZ9Pwq-YDT85bu34xBmdNzSpqAOb45w/viewform
- 表單 ID：`1BULH91zSoqPlVApP6-pXlqVdwY64Yi2LXY6MyokwSgI`

## 怎麼上線（GitHub Pages）

1. 在 GitHub 新建一個公開 repo，例如 `pro-partner-leader-form`。
2. 把 `index.html`、`admin.html`、`README.md` 推上去，放在 `main` 分支根目錄。
3. 到 Settings → Pages，Source 選 Deploy from a branch，Branch 選 `main`、`/ (root)`，儲存。
4. 公開連結會是 `https://<你的 GitHub 帳號>.github.io/pro-partner-leader-form/`

## 怎麼看後台資料

答案不在這個 repo 裡，全部進 Google 表單後台，只有表單擁有者能看：

1. 開 https://docs.google.com/forms/d/1BULH91zSoqPlVApP6-pXlqVdwY64Yi2LXY6MyokwSgI/edit
2. 點上方「回覆」，看摘要和逐份答案。
3. 也可以在「回覆」裡連結到試算表，方便篩選、算分、匯出。

## 計分方式（0–100）

- 痛點：每勾 1 項 5 分，上限 25 分
- 功能需求：4 個功能平均分 ÷ 5 × 30
- 試用意願：願意 20 分／可以考慮 10 分／暫時不願意 0 分
- 付費意願：價格合理 25 分／可以考慮 15 分／太貴 8 分／不會付費 0 分
- ≥70 高度符合 · 優先邀請試點；45–69 值得追蹤 · 再深入訪談；<45 需求待確認

## 驗證（正式分享前必做）

1. 用公開連結填一筆測試，姓名用「測試-小狐-網頁版」、團隊「測試隊-網頁版」、手機 0900000001。
2. 到 Google 表單「回覆」確認收到，22 題都正確落欄。
3. 通過後再把連結貼給領導人；測試那筆之後可以在後台刪除。

## 注意

- 這個版本沒有自己的資料庫，後台就是 Google 表單，不要把 Google 表單的編輯連結公開給填表的人。
- `index.html` 裡的 entry 編號是從 Google 表單公開 HTML 解析來的，改 Google 表單題目就要重新對一次編號。
