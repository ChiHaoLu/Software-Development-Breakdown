---
title: "HTTPS Protocol / SSL / TLS"
---

- [https技术鉴赏](https://www.youtube.com/watch?v=vVbLSba6vOI&ab_channel=Ele%E5%AE%9E%E9%AA%8C%E5%AE%A4)
- [什麼是HTTPS？](https://www.google.com/search?q=HTTPS+%E6%98%AF%E4%BB%80%E9%BA%BC&rlz=1C5CHFA_enTW1037TW1037&oq=HTTPS+%E6%98%AF%E4%BB%80%E9%BA%BC&gs_lcrp=EgZjaHJvbWUyCQgAEEUYORiABKgCALACAA&sourceid=chrome&ie=UTF-8)
- [什麼是SSL、TLS和HTTPS？](https://www.digicert.com/tw/what-is-ssl-tls-and-https)

> **延伸：TLS ClientHello 指紋（JA3 / JA4）**
> 即使 HTTPS 加密了應用層內容，握手階段明文送出的 `ClientHello`（Cipher Suites、Extensions、ALPN 等順序）依然能用來識別客戶端實作（例如辨識真實瀏覽器 vs 腳本 HTTP Client），詳見 [Bot Management & Anti-Bot](/security/bot-management#tls-fingerprintingja3--ja4)。