# 兒子題庫練習 📚

彥碩 & 彥綸 的專屬題庫練習 App

## 功能

- **開始測驗**：選擇姓名與題庫，進行作答，完成後自動批改
- **題庫維護**：新增題庫名稱，上傳 Excel 題目
- **寫過的題目**：查看歷史批改紀錄，可只複習錯誤的題目

## Excel 格式

| 欄位 | 說明 |
|------|------|
| A 欄 | 正確答案（如 A、B、C、D 或 O、X） |
| B 欄 | 題目文字 |
| C 欄 | 題型：`選擇題` 或 `是非題` |

第一列為標題列，從第二列開始輸入題目。

## 部署

本專案透過 GitHub Pages 發布，並使用 Firebase Firestore 儲存題庫與作答紀錄，支援跨裝置同步。

## 字型

使用[源樣注音黑體](https://github.com/ButTaiwan/bpmf-genei-gothic)（BpmfGenSekiGothic-R.ttf）
