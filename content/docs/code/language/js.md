---
title: "JavaScript and TypeScript"
---

- [Modern JavaScript Explained For Dinosaurs](https://medium.com/the-node-js-collection/modern-javascript-explained-for-dinosaurs-f695e9747b0)

## DOM Event 傳遞與信任模型

瀏覽器中一個事件從觸發到處理會經過三個階段：**Capture（由 `window` 往下捕獲）→ Target（目標元素）→ Bubble（往上冒泡）**。

實務開發與安全檢查上，另一個常被忽略的機制是 W3C UI Events 定義的 **`Event.isTrusted`**：

- **使用者真實操作**（滑鼠點擊、鍵盤輸入）經由作業系統與瀏覽器原生輸入管線派發，事件的 `isTrusted === true`，且帶有完整指標序列（`pointerdown` → `mousedown` → `mouseup` → `click`）與按鍵資訊（`event.button` / 舊版 `event.which`）。
- **腳本合成事件**（`element.click()`、`new MouseEvent('click')` + `dispatchEvent()`）在 JS Runtime 內產生，`isTrusted === false`（唯讀，無法由頁面腳本偽造）。

> 這個機制是瀏覽器安全邊界（例如限制全螢幕 API、彈出視窗、剪貼簿授權必須由真實使用者手勢觸發）以及反自動化偵測的基礎之一，深入討論（包含 Chrome DevTools Protocol 的輸入注入差異）見 [Bot Management & Anti-Bot](/security/bot-management#3-dom-event-trust-modelistrusted-與真實點擊)。
