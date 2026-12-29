---
title: "封包分析"
---

[Network Protocols](/network/protocol) 裡每一層的 header 都能用 Wireshark、`tcpdump` 抓下來直接看：握手的 SYN / ACK、DNS 查詢、HTTP 內容（HTTPS 則只看得到 TLS 加密後的資料）。

> 很多人會做搶票機器人但都是用 Selenium，其實那都太慢了呵呵

## 三個觀測層次與工具選擇

實務上做網路除錯、效能分析或安全稽核時，不需要一上來就開 Wireshark 看原始 hex，應該依問題所在的 OSI 層選對應工具：

| 層次 | 代表工具 | 看得到什麼 | 適用情境 |
| --- | --- | --- | --- |
| **瀏覽器應用層** | Chrome DevTools（Network / HAR） | 解密後的 HTTP/2、HTTP/3、Fetch/XHR、WebSocket、Cookie、Initiator 呼叫堆疊、精細 Timing Waterfall | 檢查前端 API 呼叫順序、資源載入瓶頸、驗證端點與 Cookie 傳遞 |
| **L7 MITM Proxy** | Fiddler、Charles、mitmproxy | 透過本機安裝自簽根憑證解密 HTTPS，可攔截、修改與重放任何程式（含 App / CLI）的 HTTP 流量 | 除錯行動端 App API、觀察 Session/CSRF Token 生命週期、測試弱網與錯誤回應 |
| **L2～L4 封包層** | Wireshark、`tcpdump` | 完整以太網 / IP / TCP / UDP / DNS / TLS 握手封包（預設無法解密 HTTPS payload，除非設定 `SSLKEYLOGFILE`） | 查 TCP 重傳、MTU/分片、DNS 解析異常、TLS `ClientHello`（JA3/JA4）與連線重置（RST） |

```text
  [App / Browser] ──▶ DevTools（瀏覽器內部 API 與渲染時序）
         │
         ▼ (透過本機代理與 CA 憑證)
    [MITM Proxy]  ──▶ Fiddler / mitmproxy（明文 HTTP/HTTPS 攔截與重放）
         │
         ▼ (網卡驅動 / libpcap)
  [Packet Capture] ──▶ Wireshark / tcpdump（TCP 握手、封包遺失、TLS 握手）
```

## 實務觀測重點

### 1. 請求瀑布圖與延遲拆解（Timing Breakdown）

觀察一次請求到底慢在哪裡，可拆成五段：

1. **DNS Lookup**：網域解析耗時（可透過 DNS 快取或預解析縮短）。
2. **Initial Connection + SSL/TLS**：TCP 三次握手 + TLS 握手（見 [HTTP RTT 分析](/network/http#一次-https-請求要等幾個來回rtt)）；開啟 Keep-Alive / HTTP/2 重用連線可省下後續所有握手成本。
3. **Waiting (TTFB, Time to First Byte)**：送出請求到收到第一個位元組的時間，反映「網路 RTT + 後端計算與 DB 查詢時間」。
4. **Content Download**：傳輸回應 body 的時間，取決於回應體積（是否開 gzip/Brotli 壓縮）與頻寬。

### 2. 狀態流轉與資源依賴分析

透過 DevTools 或 Proxy 錄製完整操作（匯出為 `.har` 檔），能清楚還原前後端真正的互動邊界：

- **Session 與防偽令牌**：登入後核發了哪些 `Set-Cookie`（`HttpOnly`、`Secure`、`SameSite` 屬性）與 CSRF Token，以及後續哪幾個 API 真正依賴它們。
- **動態資源與驗證端點**：觀察頁面載入時是否一併向獨立端點拉取動態圖片（例如驗證碼圖片 URL、Nonce 或一次性 Challenge），從防守角度也能藉此稽核該驗證端點是否與 Session 嚴格綁定、是否會被重放（見 [Bot Management & Anti-Bot](/security/bot-management#實務上常見的-captcha-設計失誤)）。
- **伺服器時間與快取標頭**：透過 `Date`、`Age`、`Cache-Control`、`ETag` 判斷請求究竟命中的是 CDN 邊緣快取還是直達後端源站（見 [Time & Clock Synchronization](/system/distributed#實務案例用-http-date-header-對齊目標伺服器時間)）。

### 3. 為什麼協定層直連比瀏覽器自動化快一個數量級？

一個網頁在瀏覽器裡開啟，除了主 API 外，往往還會下載數十個 JS、CSS、字體、圖片與追蹤腳本，再跑完整套 DOM 解析、Layout 與 Paint 流程。如果只從網路協定層（如 `curl`、Go `net/http`、Python `httpx` / `aiohttp`）直接重放必要的 HTTP 請求並攜帶 Cookie，省掉了所有渲染與靜態資源開銷，延遲與記憶體占用可以低上數十倍。

但代價是**失去真實瀏覽器的 TLS / HTTP/2 指紋與 JavaScript 執行環境**——這也是現代網站為何導入 WAF 指紋與行為挑戰的原因（見 [Bot Management & Anti-Bot](/security/bot-management)），以及何時需要在「協定層 HTTP Client」與「最佳化後的瀏覽器自動化（見 [E2E 效能優化](/devops/test#browser-automation-與-e2e-效能優化)）」之間取捨。

## 延伸閱讀與影片

- [十分钟学会wireshark解析网络包](https://www.youtube.com/watch?v=ds-R327-4Oo)
- [【教學】抓包工具可以做什麼？ Fiddler【小宇Boi】](https://www.youtube.com/watch?v=emzyDW3Iqt8)
- [Wireshark 教學 - 封包分析實作 | 系統網路管理培訓 #4](https://www.youtube.com/watch?v=Bhs173xh4fk)
- [大麥網離職工程師教你如何科學搶購演唱會門票](https://www.youtube.com/watch?v=e0xdgDHxnQ0)
- [網路頂級掠食者Wireshark抓包從入門到實戰](https://www.youtube.com/watch?v=0uZfyduC0A0)
- [Python 爬蟲高級技巧：網路防護、瀏覽器模擬與 Cookie 維持](https://www.youtube.com/watch?v=QdHd3hGMDAo)
