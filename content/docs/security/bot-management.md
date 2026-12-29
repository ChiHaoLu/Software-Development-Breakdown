---
title: "Bot Management & Anti-Bot"
---

**現代 Web 防護（如 Cloudflare、AWS WAF、Akamai、DataDome）判斷「你是真人還是自動化程式」，早已不只靠檢查 `User-Agent` 或丟一張扭曲文字圖片，而是從傳輸層一路延伸到瀏覽器核心、互動事件與密碼學憑證的縱深防禦（Defense in Depth）。**

理解這套攻防架構，對兩邊都很關鍵：

- **防守方（後端 / 安全工程師）**：設計不會誤殺正常用戶、也不會一改版就全盤失效的防護層。
- **測試與自動化工程師**：理解為何 E2E 測試或爬蟲會被攔截，以及瀏覽器底層協定與安全邊界如何運作。

相關主題：

- **HTTPS 與 TLS 握手**：見 [HTTPS / SSL / TLS](/network/security)。
- **封包觀測與網路除錯**：見 [封包分析](/network/packet)。
- **高併發售票系統防禦**：見 [Ticketing System](/system/ticketing)。
- **瀏覽器自動化與 E2E 效能**：見 [Testing Strategy](/devops/test#browser-automation-與-e2e-效能優化)。

## 縱深防禦分層模型

每往下一層，偵測精準度越高，但計算成本與對使用者的干擾（friction）也越大，因此實務上會由外而內分層過濾：

```text
  請求進來
     │
     ▼
  ┌──────────────────────────────────────────────────────┐
  │ Layer 1: 網路與 IP 信譽（ASN、資料中心 IP、Rate Limit）  │  成本最低，先擋大量低階腳本
  └──────────────────────────┬───────────────────────────┘
                             ▼
  ┌──────────────────────────────────────────────────────┐
  │ Layer 2: 傳輸與協定指紋（TLS JA3/JA4、HTTP/2 指紋）     │  無需跑 JS，握手階段即可辨識 client
  └──────────────────────────┬───────────────────────────┘
                             ▼
  ┌──────────────────────────────────────────────────────┐
  │ Layer 3: 瀏覽器環境與 DOM 信任模型（WebDriver、isTrusted）│  檢查執行環境與事件是否源自原生輸入
  └──────────────────────────┬───────────────────────────┘
                             ▼
  ┌──────────────────────────────────────────────────────┐
  │ Layer 4: 行為分析與風險評分（操作節奏、軌跡、帳號歷史）   │  辨識長時間與跨頁面的非人類行為
  └──────────────────────────┬───────────────────────────┘
                             ▼
  ┌──────────────────────────────────────────────────────┐
  │ Layer 5: 互動 / 密碼學挑戰（CAPTCHA、PoW、Privacy Pass） │  最後防線，提高規模化自動化邊際成本
  └──────────────────────────────────────────────────────┘
```

## 1. 網路與協定層指紋（L3/L4 → TLS → HTTP/2）

### IP 信譽與 ASN

最基礎的訊號是來源 IP 所屬的 **ASN（Autonomous System Number）**：AWS、GCP、DigitalOcean 等資料中心網段發出的瀏覽器流量，天然帶有極高自動化機率；反之，住宅寬頻或行動網路 IP 信譽較高。但行動網路常使用 **CGNAT**（成千上萬支手機共用少數出口 IP），若只靠 IP 做嚴格封鎖很容易誤傷真實用戶（見 [API Rate Limiting](/backend/api/performance#實作上要注意)）。

### TLS Fingerprinting（JA3 / JA4）

很多人以為只要在 Python `requests` 裡把 `User-Agent` 改成 Chrome，網站就認不出來。事實上，在 **HTTPS 請求還沒送出任何 HTTP Header 之前**，TLS 握手的 `ClientHello` 封包就已經暴露了客戶端的底層實作：

- 支援的 TLS 版本與 **Cipher Suites 列表與順序**
- **TLS Extensions** 的組合與順序（SNI、ALPN、Signature Algorithms、Supported Groups 等）
- 橢圓曲線（Elliptic Curves）與壓縮格式

Chrome（使用 BoringSSL）、Firefox（使用 NSS）、Python `requests`（使用 OpenSSL）和 Go `net/http`（自研 `crypto/tls`）送出的 `ClientHello` 特徵截然不同。

- **JA3**（Salesforce 開源）：將 `ClientHello` 的五組關鍵欄位串接後取 MD5 hash 作為指紋。
- **JA4**（FoxIO，JA3 的現代繼任者）：因應新版 Chrome 開始**隨機化 TLS Extension 順序（GREASE / Extension Permutation）**導致 JA3 碎片化，JA4 改為對部分欄位排序並保留可讀結構（如協議、SNI、Cipher 數、ALPN），同時擴展成包含 HTTP（JA4H）與 TCP（JA4T）的指紋家族。

> 如果一個請求宣稱自己的 `User-Agent` 是 Chrome 130，但 TLS JA4 指紋卻是 Python OpenSSL，WAF 在邊緣節點就能直接標記為偽造 client。

### HTTP/2 Fingerprinting

進到 HTTP/2 後，連線建立初期的 `SETTINGS` frame 參數（`HEADER_TABLE_SIZE`、`INITIAL_WINDOW_SIZE`、`MAX_CONCURRENT_STREAMS`）、`WINDOW_UPDATE` 增量、以及 **Pseudo-Header 順序**（例如 Chrome 送 `:method, :authority, :scheme, :path`，Firefox 與 Go client 順序不同）同樣構成高辨識度的協定指紋（Akamai HTTP/2 Fingerprinting）。

## 2. 瀏覽器自動化偵測與架構演進

為了擁有完全真實的 TLS、HTTP/2 與 JavaScript 執行環境，自動化工具轉而直接驅動真實瀏覽器。相對地，防護系統也發展出針對瀏覽器自動化工具的偵測手段。

### 三代瀏覽器自動化架構對比

| 工具 / 架構 | 通訊路徑 | 優點 | 常見暴露特徵 |
| --- | --- | --- | --- |
| **傳統 Selenium（W3C WebDriver）** | `Script → HTTP → ChromeDriver → CDP → Chrome` | 跨瀏覽器標準完整、生態悠久 | `navigator.webdriver === true`、ChromeDriver 注入的 `cdc_*` DOM 變數、跨行程延遲高 |
| **Patched WebDriver**（如 `undetected-chromedriver`） | 同上，但在啟動期對 `chromedriver` 二進位檔做特徵修補 | 舊 Selenium 程式碼幾乎不用改寫即可降低誤判 | 高度依賴 Chrome 版本同步更新，且依然承擔 WebDriver 同步 HTTP 開銷 |
| **Direct CDP / Async**（Playwright、Puppeteer、`nodriver`） | `Script ⇄ WebSocket (CDP) ⇄ Chrome` | 省去中間 driver 行程、原生非同步、效能高、能直接攔截網路與派發底層事件 | 偵測方改從 **CDP 側通道**下手（例如偵測 `Runtime.enable` 造成的 `console.debug` / `Error.stack` 序列化副作用） |

```text
傳統 WebDriver：
  Python Script ──HTTP──▶ ChromeDriver ──WebSocket(CDP)──▶ Chrome

Direct CDP (Playwright / Puppeteer / nodriver)：
  Script ═══════════════ WebSocket (CDP) ════════════════▶ Chrome
```

### Browser Fingerprinting（瀏覽器指紋與資訊熵）

除了檢查自動化旗標，防護腳本也會收集一組環境一致性特徵，確認裝置沒有自相矛盾：

- **渲染指紋**：Canvas 2D / WebGL 繪圖雜湊（反映 GPU、驅動與抗鋸齒差異）、AudioContext 浮點運算差異、已安裝字體清單。
- **硬體與環境一致性**：`navigator.hardwareConcurrency`、`deviceMemory`、螢幕解析度 vs 視窗大小、時區與 `Accept-Language` 是否和 IP 地理位置吻合。
- **Headless 異常**：早期 Headless Chrome 常缺少外掛清單、WebGL renderer 顯示 `SwiftShader` 或視窗外框尺寸為 `0`。

## 3. DOM Event Trust Model：`isTrusted` 與真實點擊

在瀏覽器裡，**「用 JavaScript 呼叫 `.click()`」和「使用者真的拿滑鼠點下去」在安全模型上是完全不同的兩件事**。

依據 **W3C UI Events** 規範，每個 DOM 事件物件都有一個唯讀屬性 **`Event.isTrusted`**：

| 事件來源 | `event.isTrusted` | 事件屬性完整性 | 說明 |
| --- | --- | --- | --- |
| 使用者真實滑鼠 / 鍵盤操作 | `true` | 完整（`pointerdown` → `mousedown` → `focus` → `mouseup` → `click`，具真實座標與 `event.button` / `event.which`） | 由作業系統進入瀏覽器原生輸入管線（Browser Process → Blink）派發 |
| 頁面 JS 或 Extension Content Script 呼叫 `el.click()` / `dispatchEvent()` | `false` | 缺漏或為預設值（例如座標 `(0, 0)`、缺少完整事件序列或 `event.which` 異常） | 在 JS Runtime 內合成（Synthetic Event），無法被腳本竄改成 `true` |
| 透過 **Chrome DevTools Protocol**（`chrome.debugger` / `Input.dispatchMouseEvent`）注入 | `true` | 完整模擬原生輸入管線 | 因為指令直接送到瀏覽器底層的輸入分派層，而非在頁面 JS 環境合成（Chrome 擴充功能使用 `debugger` 權限時瀏覽器會顯示除錯警告列） |

> **安全設計啟示**：在需要防範簡單腳本點擊或 Clickjacking 的前端敏感動作（如全螢幕、剪貼簿授權、付款確認），檢查 `event.isTrusted` 是標準的第一道防線；但因為高權限外部除錯協定（CDP）或作業系統層模擬輸入依然能產生 `isTrusted: true`，**前端事件信任模型只能當作輔助訊號，核心授權與防重放（Anti-Replay）永遠必須在後端驗證**。

## 4. CAPTCHA 的演進、實作弱點與密碼學替代方案

CAPTCHA 的全名是 *Completely Automated Public Turing test to tell Computers and Humans Apart*，由 Luis von Ahn 等人在 2003 年正式提出，核心思想是**「把電腦視覺等尚未被 AI 攻克的難題（Hard AI Problem）當作安全門檻」**。

### 三代演進

| 世代 | 代表形式 | 運作機制 | 結構性弱點與代價 |
| --- | --- | --- | --- |
| **第一代：靜態文字 / 圖像扭曲** | 歪斜英數字、干擾線圖片 | 考驗字元分割與視覺辨識 | **AI 悖論**：隨著 CNN / CRNN + CTC Loss 等輕量 OCR 模型（如開源 `ddddocr`）成熟，單張文字驗證碼可在毫秒內以極高準確率辨識，防守成本反而高於攻擊成本 |
| **第二代：互動圖片與行為評分** | reCAPTCHA v2（九宮格）、v3（無介面評分） | 結合圖像語意辨識與滑鼠軌跡、Cookie 歷史、裝置環境輸出 `0.0～1.0` 風險分數 | 1. 無法抵擋低成本**人工打碼服務（Human-solving farms）**將題目轉發給真人即時作答<br>2. 對視障、肢體障礙使用者造成嚴重的**無障礙（Accessibility）障礙**<br>3. 依賴跨站追蹤 Cookie 引發隱私疑慮 |
| **第三代：無感驗證 + Proof-of-Work + 密碼學憑證** | Cloudflare Turnstile、Altcha、Apple Private Access Tokens | 不再考驗「找紅綠燈」，改在背景執行非侵入式環境檢查、輕量 **Proof-of-Work（工作量證明）**，並簽發匿名的密碼學通行證 | 兼顧低摩擦與隱私，但 PoW 參數若設過重會拖慢低階行動裝置，設過輕則難以限制算力充裕的攻擊者 |

### 實務上常見的 CAPTCHA 設計失誤

從封包分析（見 [封包分析](/network/packet)）與系統安全稽核的角度，許多自建驗證碼系統之所以形同虛設，往往不是圖片太簡單，而是**協定與狀態機設計有漏洞**：

- **答案未與 Session 嚴格單次綁定（Replay 漏洞）**：驗證成功或失敗後沒有立刻作廢該組 `captcha_id`，導致同一組已解開的驗證碼可被重複提交。
- **驗證碼端點未做限流或來源隔離**：圖片網址直接帶明文參數、可預測序號，或允許直接批量抓取驗證碼圖片來蒐集訓練資料集。
- **前端驗證或可跳過流程**：後端提交訂單 API 沒有強制檢查驗證碼 token 是否存在且已核銷，只靠前端按鈕鎖住。

### 學術與標準前沿：Privacy Pass（RFC 9576–9578）

為了解決傳統驗證機制「為了辨識真人而必須長期追蹤使用者 Cookie」的隱私困境，IETF 標準化了 **Privacy Pass** 協定（已被 Cloudflare Turnstile 與 Apple Private Access Tokens 採用）：

1. 使用者向發證方（Issuer，例如作業系統或信任的驗證服務）證明自己為合法裝置或通過一次驗證。
2. 雙方執行 **盲簽章（Blind RSA Signatures / VOPRF）**：發證方對一個「被盲化（blinded）」的隨機 token 簽章，因此發證方**不知道最後兌換出去的 token 是哪一個**。
3. 使用者將 token 去盲化（unblind）後，拿去向目標網站（Origin）兌換通行權。目標網站只需驗證發證方公鑰簽章有效且該 token 未曾花費（防雙花），**就能在不追蹤使用者跨站身分的前提下確認對方是合法用戶**。

## 學術基礎與核心論文

- **CAPTCHA 的起源與悖論**：Luis von Ahn, Manuel Blum, Nicholas J. Hopper & John Langford (2003), *"CAPTCHA: Using Hard AI Problems for Security"*（EUROCRYPT 2003）——提出利用 AI 難題區分人機，但二十年後的深度學習進展正好印證了「以 AI 難題作為安全假設」會隨模型演進而失效。
- **瀏覽器指紋的資訊熵**：Peter Eckersley (2010), *"How Unique Is Your Web Browser?"*（EFF Panopticlick / PETS 2010）與 Pierre Laperdrix et al. (2020), *"Browser Fingerprinting: A Survey"*（ACM TWEB）——以 Shannon Entropy 量化各類瀏覽器屬性（字體、Canvas、User-Agent、時區）組合出的唯一性，解釋為何防護與反追蹤（如 Tor Browser、Brave）會形成長期軍備競賽。
- **密碼學匿名通行證**：IETF **RFC 9576 / 9577 / 9578**（Privacy Pass Architecture & Issuance Protocols）——將盲簽章（見 [Cryptography](/security/cryptography)）正式引入 Web 反機器人領域。

## 一句話總結

> 現代反機器人防禦不是單靠一張驗證碼，而是「IP 信譽 → TLS/HTTP2 指紋 → 瀏覽器與 DOM `isTrusted` → 行為評分 → PoW / Privacy Pass」的縱深漏斗；所有安全邊界最終都必須落實於後端狀態機與密碼學驗證，而非寄望前端隱藏。

## Reference

- [W3C UI Events: `Event.isTrusted`](https://developer.mozilla.org/en-US/docs/Web/API/Event/isTrusted)
- [Chrome DevTools Protocol: Input Domain](https://chromedevtools.github.io/devtools-protocol/tot/Input/)
- [FoxIO: JA4+ Network Fingerprinting](https://github.com/FoxIO-LLC/ja4)
- [Cloudflare Blog: Privacy Pass & Turnstile](https://blog.cloudflare.com/turnstile-private-captcha-alternative/)
- [IETF RFC 9576: The Privacy Pass Architecture](https://datatracker.ietf.org/doc/html/rfc9576)
- [Selenium / undetected-chromedriver / nodriver 架構差異實務筆記](https://stackoverflow.max-everyday.com/2024/09/selenium-undetected-chromedriver-nodriver/)
- [Chrome Extension 點擊事件與 `event.which` / `isTrusted` 探討](https://stackoverflow.max-everyday.com/2024/10/chrome-extension-javascript-click-with-event-which/)
- [驗證碼解決方案類型比較（OCR vs 人工打碼）](https://ithelp.ithome.com.tw/articles/10228786)
- Luis von Ahn et al. (2003), *CAPTCHA: Using Hard AI Problems for Security*, EUROCRYPT
- Pierre Laperdrix et al. (2020), *Browser Fingerprinting: A Survey*, ACM TWEB
