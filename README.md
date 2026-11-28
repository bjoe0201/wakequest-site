# wakequest-site

WakeQuest 的對外網站：**使用教學、常見問題、支援與隱私權政策**。用於 App Store 送審時填寫的「支援網址」與「隱私權政策網址」。

以 GitHub Pages 供應。

| 頁面 | 檔案 | 用途 |
|---|---|---|
| 首頁／支援 | [`index.html`](index.html) | App Store 的**支援網址**。簡介、兩種挑戰、系統需求、聯絡方式 |
| 使用教學 | [`guide.html`](guide.html) | 建立鬧鐘、完成挑戰、起床紀錄、試玩與實用建議 |
| 常見問題 | [`faq.html`](faq.html) | 鬧鐘行為、鈴聲音量、系統需求、費用與隱私 |
| 隱私權政策 | [`privacy.html`](privacy.html) | App Store 的**隱私權政策網址**。WakeQuest 不收集任何資料 |
| 共用樣式 | [`style.css`](style.css) | 單一樣式檔，深淺色皆支援；不含任何第三方資源 |

## 這個倉庫為什麼是公開的

App Store 要求支援網址與隱私權政策網址必須是**任何人都能開啟**的公開頁面，審核時 Apple 會實際連線檢查。

**WakeQuest 的程式碼倉庫維持 private**，不因為送審而公開任何原始碼。這裡只有靜態網頁。

## ⚠ 送審前必辦

- [ ] **填入聯絡信箱**：把三個頁面裡的 `TODO-填入對外聯絡信箱` 換成實際要對外公開的信箱。**在換掉之前不要把網址填進 App Store Connect。**
- [ ] **逐步核對教學與 FAQ**：目前的內容是依照 [`WakeQuest` 的 MVP 計畫](https://github.com/bjoe0201/WakeQuest)所寫的，**App 還沒做出來**。送審前必須拿實際的 App 逐步對照，把與成品不符的敘述改掉 —— 教學寫錯會被使用者抱怨，隱私權政策寫錯則是不實陳述。
- [ ] **確認頁面實際可開啟**：Apple 會連線檢查，上線後自己開一次確認。

## 規則

- **不放任何個人資料**：真實姓名、住址、電話一律不放。聯絡信箱只放要對外公開的那一個。
- **不使用第三方資源**：沒有外部字型、圖庫素材、JavaScript 函式庫、分析或追蹤工具，也不設置 Cookie。全部是靜態 HTML 加一份自寫 CSS。
- **內容要與 App 的實際行為一致。** App 的行為改了，這裡要同步改。
- 深色與淺色模式都要能看；手機寬度優先。
- 新增頁面時，四個頁面的 `nav` 都要同步加上連結。

## 本機預覽

```bash
python3 -m http.server 8000 --directory .
```

然後開 <http://localhost:8000/>。

## 相關

App 的開發倉庫為 `bjoe0201/WakeQuest`（private）。產品邊界與文件規範見該倉庫的 `CLAUDE.md`。
