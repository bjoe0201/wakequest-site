<p align="center">
  <img src="icon.png" width="120" alt="WakeQuest App 圖示">
</p>

<h1 align="center">wakequest-site</h1>

<p align="center">WakeQuest 的官方網站：產品介紹、使用教學、常見問題與隱私權政策。</p>

<p align="center"><a href="https://bjoe0201.github.io/wakequest-site/">bjoe0201.github.io/wakequest-site</a></p>

---

這個網站有兩個讀者，兩邊都要照顧到：

- **一般使用者** —— 想知道這是什麼 App、怎麼用、出問題怎麼辦。
- **App Store 審核** —— 需要公開可開啟的「支援網址」與「隱私權政策網址」。

## 頁面

| 頁面 | 檔案 | 用途 |
|---|---|---|
| 首頁 | [`index.html`](index.html) | 產品介紹與 App Store 的**支援網址**。主視覺、和內建鬧鐘的差別、兩種挑戰、不做的事、系統需求、聯絡方式 |
| 使用教學 | [`guide.html`](guide.html) | 第一次開啟、建立鬧鐘、鬧鐘響的時候、起床紀錄、試玩、實用建議、疑難排解 |
| 常見問題 | [`faq.html`](faq.html) | 鬧鐘行為、鈴聲與音量、系統與裝置、費用與隱私、其他 |
| 隱私權政策 | [`privacy.html`](privacy.html) | App Store 的**隱私權政策網址**。WakeQuest 不收集任何資料 |
| 404 | [`404.html`](404.html) | GitHub Pages 的找不到頁面 |
| 共用樣式 | [`style.css`](style.css) | 單一樣式檔，深淺色與手機版皆支援；不含任何第三方資源 |

圖示檔 `icon.png`（1024×1024）、`icon-180.png`（Apple touch icon）與 `favicon.png` 由 App 專案的 `AppIcon` 複製而來。

## 這個倉庫為什麼是公開的

App Store 要求支援網址與隱私權政策網址必須是**任何人都能開啟**的公開頁面，審核時 Apple 會實際連線檢查。

**WakeQuest 的程式碼倉庫維持 private**，不因為送審而公開任何原始碼。這裡只有靜態網頁。

## 送審前必辦

- [x] 填入聯絡信箱 —— 2026-11-28 使用者指定使用註冊 Apple 帳號的信箱。
- [ ] **逐步核對教學與 FAQ**：目前的內容是依照 [`WakeQuest` 的 MVP 計畫](https://github.com/bjoe0201/WakeQuest)所寫的，**App 還沒做出來**。送審前必須拿實際的 App 逐步對照，把與成品不符的敘述改掉 —— 教學寫錯會被使用者抱怨，隱私權政策寫錯則是不實陳述。
- [ ] **上架後拿掉「開發中 · 尚未上架」**：首頁主視覺的徽章與 FAQ 的「什麼時候可以下載？」都要更新，並補上 App Store 連結。
- [ ] **補上實際畫面截圖**：目前全站沒有任何 App 畫面，有了之後教學會好懂很多。

## 規則

- **不放任何個人資料**：真實姓名、住址、電話一律不放。聯絡信箱只放要對外公開的那一個。
- **不使用第三方資源**：沒有外部字型、圖庫素材、JavaScript 函式庫、分析或追蹤工具，也不設置 Cookie。全部是靜態 HTML 加一份自寫 CSS。
- **內容要與 App 的實際行為一致。** App 的行為改了，這裡要同步改。
- 深色與淺色模式都要能看；手機寬度優先。
- 無障礙：每頁都有跳至主要內容的連結、明確的 focus 樣式、`aria-current` 標示目前頁面。
- 新增頁面時，**四個頁面的頂部與頁尾導覽都要同步加上連結**。

## 本機預覽

```bash
python3 -m http.server 8000 --directory .
```

然後開 <http://localhost:8000/>。

## 相關

App 的開發倉庫為 `bjoe0201/WakeQuest`（private）。產品邊界與文件規範見該倉庫的 `CLAUDE.md`。
