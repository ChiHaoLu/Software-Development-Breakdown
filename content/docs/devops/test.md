---
title: "Testing Strategy"
---

- [[Testing] Testing Strategy](https://medium.com/@cyanho/testing-%E6%B8%AC%E8%A9%A6%E7%AD%96%E7%95%A5-testing-strategy-548ff3a7d427)
- [TDD vs. BDD: Differences, Benefits, Examples - Ranorex](https://www.ranorex.com/blog/tdd-vs-bdd/#:~:text=Difference%20Between%20TDD%20and%20BDD&text=BDD%20predominantly%20focuses%20on%20the,to%20be%20tested%20by%20itself.)

### TDD

- [What is Test Driven Development (TDD)](https://www.browserstack.com/guide/what-is-test-driven-development)

### BDD
- [Cucumber](https://cucumber.io/docs/gherkin/reference/)
- [概述Behavior Driven Development - 微風飛翔](https://medium.com/%E5%BE%AE%E5%B3%AF%E9%A3%9B%E7%BF%94/%E6%A6%82%E8%BF%B0-behavior-driven-development-5ac4ff965a32)
- [[CUCUMBER] 有趣的 CUCUMBER 論點](https://medium.com/@loverjersey/cucumber-%E6%9C%89%E8%B6%A3%E7%9A%84-cucumber-%E8%AB%96%E9%BB%9E-6b7b1899bccf)
- [無痛將驗收測試文件寫在測試案例中](http://teddy-chen-tw.blogspot.com/2021/12/blog-post.html)

## Browser Automation 與 E2E 效能優化

在測試金字塔最頂端的 E2E 測試（以及各類瀏覽器自動化任務）最常被詬病的問題就是**慢與不穩定（Flaky）**。要真正把 Selenium / Playwright 跑快，必須先理解瀏覽器底層的通訊協定與渲染生命週期。

### 為什麼瀏覽器自動化這麼慢？

1. **完整瀏覽器管線開銷**：每次載入頁面都要走完 `Network → HTML Parse → DOM / CSSOM → Render Tree → Layout → Paint → Composite`，即使你的測試只想知道某個按鈕出現了沒，預設也會傻等所有圖片、字體與第三方廣告載完。
2. **協定往返（IPC / HTTP Round-trips）**：傳統 WebDriver 的每一個操作（`find_element`、`click`、`get_text`）都是一次獨立的同步 HTTP 請求與回應，寫在迴圈裡延遲會線性累積。

### 底層協定演進：WebDriver vs. CDP vs. WebDriver BiDi

| 協定 | 代表工具 | 通訊方式 | 特性 |
| --- | --- | --- | --- |
| **W3C WebDriver** | Selenium 3/4 | 同步 HTTP Request/Response（經由 ChromeDriver / GeckoDriver 中轉） | 跨瀏覽器標準度最高，但延遲較高、無法原生地主動推播網路或 console 事件 |
| **Chrome DevTools Protocol (CDP)** | Playwright、Puppeteer、`nodriver` | 全雙工 **WebSocket** 直連瀏覽器 | 省去中間 driver 行程、支援非同步事件監聽、網路請求攔截、直接注入原生輸入事件（`Input.dispatchMouseEvent`） |
| **W3C WebDriver BiDi** | Selenium 4+ / Playwright 新版逐步支援 | 雙向 WebSocket 標準協定 | 結合 WebDriver 的跨瀏覽器標準化與 CDP 的低延遲事件驅動能力 |

> 關於自動化瀏覽器特徵、DOM `Event.isTrusted` 信任模型與反自動化偵測，見 [Bot Management & Anti-Bot](/security/bot-management#2-瀏覽器自動化偵測與架構演進)。

### 實務加速清單（以 Selenium 為例）

#### 1. 調整 Page Load Strategy（關鍵渲染路徑控制）

瀏覽器載入頁面有兩個重要事件：`DOMContentLoaded`（HTML 解析完畢、DOM 樹建好）與 `load`（包含所有圖片、CSS、iframe 都載入完畢）。

| 策略 | 等待時機 | 適用場景 |
| --- | --- | --- |
| `normal`（預設） | 等到 `window.onload`（全部子資源載完） | 需要驗證圖片渲染、視覺回歸測試 |
| `eager` | 等到 `DOMContentLoaded` 即返回 | **多數功能 E2E 與表單自動化首選**，大幅跳過慢速圖片與第三方腳本 |
| `none` | 送出導覽後立刻返回，不等待 | 追求極致反應速度，完全搭配 Explicit Wait 自行控制等待條件 |

```python
from selenium import webdriver

options = webdriver.ChromeOptions()
options.page_load_strategy = "eager"
options.add_argument("--headless=new")  # 新版 Headless 與完整瀏覽器共用渲染管線
options.add_experimental_option(
    "prefs",
    {"profile.managed_default_content_settings.images": 2},  # 停用圖片下載
)
driver = webdriver.Chrome(options=options)
```

#### 2. 用 Explicit Wait 取代硬編碼 `time.sleep()`

- **反模式 `time.sleep(5)`**：頁面 0.3 秒就載完你仍白等 4.7 秒；偶發網路慢到 6 秒測試就隨機失敗（flaky）。
- **Explicit Wait（`WebDriverWait` + `ExpectedConditions`）**：以短間隔輪詢（或如 Playwright 直接靠瀏覽器內事件監聽 / auto-waiting），條件一成立就立刻進入下一步。
- **切勿混用 Implicit Wait 與 Explicit Wait**：Selenium 官方明確警告兩者混用會導致不可預期的疊加逾時。

#### 3. 選擇高效的 Locator

優先順序：**`ID` / `data-testid` > CSS Selector > 簡單 XPath > 複雜跨層 XPath**。

- `By.ID` 與 `By.CSS_SELECTOR` 直接對應瀏覽器原生的 `getElementById` / `querySelector`，在 C++ 引擎內執行極快。
- 避免寫 `//*[contains(text(), '...')]` 這類會掃描整棵 DOM 樹的萬用 XPath；在測試專案中直接加上語意化的 `data-testid` 既最快也最不容易因 UI 改版脆裂。

#### 4. Session 復用、網路攔截與平行化

- **復用瀏覽器與認證狀態**：不要每個 test case 都重開瀏覽器、重跑一次登入 UI。登入一次後匯出 Cookie / `localStorage`（例如 Playwright 的 `storageState`），或改用 API 直接換取登入 Cookie 注入瀏覽器，把 UI 操作留給真正要測的頁面。
- **攔截非必要請求**：透過 CDP / Playwright `page.route()` 擋掉 Google Analytics、廣告、字體檔或追蹤像素。
- **水平平行執行**：善用 `pytest -n auto`（`pytest-xdist`）或獨立 Browser Context 平行跑測試，但需確保各測試的資料隔離，避免共用資料庫狀態造成互相干擾。
- **混合模式（Hybrid Automation）**：當大量步驟不涉及 UI 渲染（例如準備測試資料、批次查詢）時，直接用 HTTP Client 走 API，只把必須驗證前端互動的部分交給瀏覽器（見 [封包分析](/network/packet#3-為什麼協定層直連比瀏覽器自動化快一個數量級)）。

### 參考資源

- [Faster Selenium: Alfred's note](https://hackmd.io/@ChiHaoLu/selenium-faster)
- [W3C WebDriver Specification](https://w3c.github.io/webdriver/)
- [Selenium Documentation: Page Load Strategy & Waits](https://www.selenium.dev/documentation/webdriver/waits/)

## 推薦書單
- [Unit Testing Principles, Practices, and Patterns (Paperback) Khorikov, Vladimir](https://www.tenlong.com.tw/products/9781617296277?list_name=srh)