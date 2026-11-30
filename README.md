<p align="center">
  <img src="icon.png" width="120" alt="麥擱睏 App 圖示">
</p>

<h1 align="center">wakequest-site</h1>

<p align="center">麥擱睏 的官方網站：產品介紹、使用教學、常見問題與隱私權政策。</p>

<p align="center"><a href="https://bjoe0201.github.io/wakequest-site/">bjoe0201.github.io/wakequest-site</a></p>

---

## Apple Watch 起床挑戰

麥擱睏 1.1.0 支援在配對的 Apple Watch 完成單輪挑戰。需要 iOS 26 或以上的 iPhone，以及 watchOS 26 或以上的手錶。使用 1.0.0 時，請在 iPhone 完成挑戰。

1. 在 iPhone 建立鬧鐘，開啟「關閉前必須完成挑戰」，選「依序點數字」或「翻牌配對」，輪數設為一輪。
2. 鬧鐘響時按「停止」，手動打開手錶上的麥擱睏。依序點完 1 到 9，或翻開八張牌找齊四對。
3. 手錶顯示「鬧鐘已關閉」後，可到 iPhone 查看起床紀錄。如果畫面顯示等待手機確認，恢復配對連線後點「重送結果」。兩輪以上的挑戰請在 iPhone 完成。

<p>
  <img src="images/apple-watch/01-numbers.png" width="156" alt="Apple Watch 數字挑戰，提示點 3">
  <img src="images/apple-watch/02-cards.png" width="156" alt="Apple Watch 翻牌挑戰，已配成一對">
</p>

翻牌時即使已允許通知，仍可能聽不到提示音。未完成就按錶冠離開，手機與手錶可能隔一段時間才再次響鈴。[Apple Watch 使用教學與聲音設定](https://bjoe0201.github.io/wakequest-site/guide.html#watch-h)

這個網站有兩個讀者，兩邊都要照顧到：

- **一般使用者** —— 想知道這是什麼 App、怎麼用、出問題怎麼辦。
- **App Store 審核** —— 需要公開可開啟的「支援網址」與「隱私權政策網址」。

## 頁面

| 頁面 | 檔案 | 用途 |
|---|---|---|
| 首頁 | [`index.html`](index.html) | 產品介紹與 App Store 的**支援網址**。主視覺、和內建鬧鐘的差別、兩種挑戰、不做的事、系統需求、聯絡方式 |
| 使用教學 | [`guide.html`](guide.html) | 第一次開啟、建立鬧鐘、鬧鐘響的時候、起床紀錄、試玩、實用建議、疑難排解 |
| 常見問題 | [`faq.html`](faq.html) | 鬧鐘行為、鈴聲與音量、系統與裝置、費用與隱私、其他 |
| 隱私權政策 | [`privacy.html`](privacy.html) | App Store 的**隱私權政策網址**。麥擱睏 不收集任何資料 |
| 404 | [`404.html`](404.html) | GitHub Pages 的找不到頁面 |
| 共用樣式 | [`style.css`](style.css) | 單一樣式檔，深淺色與手機版皆支援；不含任何第三方資源 |

圖示檔 `icon.png`（1024×1024）、`icon-180.png`（Apple touch icon）與 `favicon.png` 由 App 專案的 `AppIcon` 複製而來。

## 這個倉庫為什麼是公開的

App Store 要求支援網址與隱私權政策網址必須是**任何人都能開啟**的公開頁面，審核時 Apple 會實際連線檢查。

**WakeQuest 的程式碼倉庫維持 private**，不因為送審而公開任何原始碼。這裡只有靜態網頁。

## Apple 審查使用的公開網址

- [支援首頁](https://bjoe0201.github.io/wakequest-site/)提供台灣商店下載、裝置需求和聯絡方式。
- [手錶教學](https://bjoe0201.github.io/wakequest-site/guide.html#watch-h)與[常見問題](https://bjoe0201.github.io/wakequest-site/faq.html)說明單輪挑戰、通知權限及未完成時的重響時機。
- [隱私權政策](https://bjoe0201.github.io/wakequest-site/privacy.html)說明裝置間的配對傳輸、儲存與通知權限。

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
