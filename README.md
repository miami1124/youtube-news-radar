# 📡 YouTube 新聞題材雷達
**YouTube Data API × n8n × OpenAI × LINE Flex Message**

---

## 背景與痛點

編輯台每天需要人工瀏覽 YouTube 找熱門新聞題材，判斷哪些有報導價值，耗時且主觀。需要一套系統自動掃描、評分、分類，讓記者專注在內容製作。

## 解決方案

每日早晚兩次自動執行：

1. 抓取 YouTube 各分類 Top 40/20 影片（新聞、運動、娛樂、生活等 7 類）
2. 計算熱度分數（觀看數、留言數、發布時間加權）
3. AI 細分新聞子分類、過濾重複題材
4. 整理成 LINE Flex Message 推播給編輯、攝影、社群團隊

## 實際成果

- ✅ 每日早晚自動推播，編輯台零人工查找
- ✅ 覆蓋 7 大分類，AI 輔助判斷新聞價值
- ✅ 目前於媒體編輯台實際運行中

## 技術棧

`n8n` `YouTube Data API v3` `OpenAI GPT-4o` `LINE Messaging API` `LINE Flex Message` `Webhook` `Schedule Trigger`

---
*Built by Sam｜AI Automation Engineer*
