---
title: "Ticketing System"
---

**高併發售票（搶票、秒殺）系統的本質，是在極短時間內承受數百倍的突發流量，同時對極少數「熱點庫存」做到零超賣、低延遲與相對公平。** 平日可能每秒只有幾十個請求，開賣那一秒卻瞬間湧入數十萬個請求爭搶幾千張票，這讓售票系統成為檢驗系統架構最嚴苛的場景之一。

相關主題：

- **非同步削峰與佇列**：見 [Message Queue & Pub/Sub](/system/message-queue)。
- **限流與過載保護**：見 [API Performance](/backend/api/performance#限流rate-limiting) 與 [Resilience](/system/resilience)。
- **資料庫交易與鎖定**：見 [Transaction](/backend/database/transaction)。
- **防機器人與驗證機制**：見 [Bot Management & Anti-Bot](/security/bot-management)。
- **伺服器對時與時間同步**：見 [Time & Clock Synchronization](/system/distributed#time--clock-synchronization)。

## 為什麼售票系統比一般電商難？

| 挑戰 | 一般電商 | 高併發售票 / 秒殺 |
| --- | --- | --- |
| 流量型態 | 平滑波動，尖峰約平日 2～5 倍 | **Flash Crowd（突發洪峰）**，開賣瞬間暴增 100～1000 倍 |
| 讀寫比例 | 讀遠多於寫，快取命中率高 | 瞬間大量**寫入競爭（Write Contention）**集中在同一個活動或座位區 |
| 資料熱點 | 商品分散，鎖競爭低 | **Hot Key 問題**：數十萬人同時改同一筆剩餘票數或搶同一個座位 |
| 一致性要求 | 可容忍短暫庫存誤差或事後調貨 | **絕不能超賣（Overselling）**，也不能把同一張實體座位賣給兩個人 |
| 惡意流量比例 | 較低 | 極高（黃牛腳本、多開分頁、分散式搶票機器人） |

## 經典分層漏斗架構

處理搶票的核心原則是**「把流量一層一層擋在外面，只有真正有機會成交的極少數請求，才碰得到資料庫」**。

```text
  數十萬使用者請求
         │
         ▼
  ┌──────────────────────────┐
  │ 1. CDN 靜態化            │  活動頁、座位圖、JS/CSS 全放邊緣快取，不回源
  └────────────┬─────────────┘
               ▼
  ┌──────────────────────────┐
  │ 2. WAF / Bot Management  │  擋 DDoS、明顯異常指紋、IP/帳號限流、人機驗證
  └────────────┬─────────────┘
               ▼
  ┌──────────────────────────┐
  │ 3. Virtual Waiting Room  │  發排隊號碼牌，依後端消化速率放行（削峰）
  └────────────┬─────────────┘
               ▼
  ┌──────────────────────────┐
  │ 4. Redis 原子預扣 / 鎖位  │  記憶體內透過 Lua script 判斷並扣減庫存
  └────────────┬─────────────┘
               ▼
  ┌──────────────────────────┐
  │ 5. Message Queue         │  訂單寫入佇列非同步落庫，平滑資料庫寫入
  └────────────┬─────────────┘
               ▼
  ┌──────────────────────────┐
  │ 6. RDB 持久化 + 金流結帳  │  建立訂單、等待付款；逾時未付則觸發「清票」
  └──────────────────────────┘
```

### 1. 讀寫分離與靜態化

開賣前 99% 的請求都在反覆重新整理活動頁，這些內容（演出資訊、票價、場館圖）幾乎不變，應該直接產出靜態頁面或 JSON 放在 CDN。連「是否已開賣」的開關都可以用極短 TTL（例如 1 秒）快取在邊緣節點，或由前端先拉取伺服器時間再觸發請求，避免所有人都直接把 API server 打掛。

### 2. Virtual Waiting Room（虛擬排隊室）

與其讓十萬人同時打進購票 API、大家一起逾時轉圈圈，不如在最前線放一個**虛擬排隊室**（例如 Cloudflare Waiting Room、AWS Virtual Waiting Room 或 Queue-it）：

- **開賣前先入場**：先抵達的使用者被留在等候頁，開賣瞬間系統給予**隨機序號**（避免開賣前幾小時搶先佔位的軍備競賽），開賣後才進入的則依 FIFO 排在後面。
- **依後端吞吐量放行**：假設後端每秒能穩定處理 2,000 人選位，排隊室就每秒只發 2,000 個帶簽章的短期通行 token（Cookie / JWT），沒帶 token 的請求直接被邊緣節點導回等候室。
- **反過來說**：後端 API 收到請求時只要做無狀態簽章驗證，就能確保進入核心系統的流量永遠在可控上限內。

### 3. 庫存扣減與防超賣（核心難點）

售票有兩種模式：**不劃位（總量扣減，如搖滾區）**與**劃位（指定座位 `seat_id`）**，兩者的並發控制重點略有不同。

#### 方案比較

| 方案 | 做法 | 優點 | 瓶頸與風險 |
| --- | --- | --- | --- |
| RDB 悲觀鎖 | `SELECT ... FOR UPDATE` 鎖住該票種 row 再扣減 | 強一致、實作直覺 | 所有人排隊搶同一條 row lock，TPS 很快卡死、連線池耗盡 |
| RDB 條件式原子更新 | `UPDATE tickets SET stock = stock - 1 WHERE id = ? AND stock > 0` | 不需長鎖，避免 [Lost Update](/backend/database/transaction#處理-lost-update-與-write-skew) | 依然受限於單一 row 的 InnoDB 行鎖競爭 |
| Redis + Lua 原子預扣 | 用 Lua script 把「查餘票 → 檢查限購 → 扣庫存」包成單一原子操作 | 單機 Redis 可撐數萬到十萬 QPS，無跨網路 race condition | Redis 故障或主從非同步複製可能丟資料，需搭配 RDB 兜底與對帳 |
| 庫存分桶（Inventory Sharding） | 把 10,000 張票拆成 100 個 key（各 100 張），請求隨機打到不同桶 | 打散單一 Hot Key 寫入競爭，可水平擴展到多個 Redis shard | 單一桶賣完要能 fallback 到其他有餘票的桶，且最後少數餘票會出現碎片 |

Redis Lua 原子預扣的核心概念：

```lua
-- KEYS[1]: stock key, KEYS[2]: user purchase set
-- ARGV[1]: user_id, ARGV[2]: qty, ARGV[3]: max_per_user
local stock = tonumber(redis.call('GET', KEYS[1]) or '0')
local bought = tonumber(redis.call('HGET', KEYS[2], ARGV[1]) or '0')
local qty = tonumber(ARGV[2])

if stock < qty then return -1 end                     -- 票已售完
if bought + qty > tonumber(ARGV[3]) then return -2 end -- 超過個人限購

redis.call('DECRBY', KEYS[1], qty)
redis.call('HINCRBY', KEYS[2], ARGV[1], qty)
return 1
```

> 單純在應用程式裡先 `GET` 再 `DECR` 會發生嚴重的 race condition（十個請求同時讀到剩 1 張，全部扣下去變 -9）。把判斷與修改放進 Redis 單執行緒執行的 Lua script，才能保證原子性。

若是**指定劃位**，每個座位本身就是獨立的 key（例如 `seat:{event_id}:{seat_id}`），可用 `SET seat_key user_id NX EX 600`（不存在才寫入，並設 10 分鐘 TTL）實現分散式鎖位，天然就沒有單一熱點的問題，衝突只會發生在剛好選同一個座位的人之間。

### 4. 座位預留（Seat Hold）與「清票」狀態機

使用者選完座位後不會馬上完成刷卡，系統必須先把票「暫時鎖住」（通常 10～15 分鐘），等金流回調確認付款才算真正成交。這組生命週期就是實務上大家常聽到的**「清票」**來源：

```text
  AVAILABLE ──(預扣/鎖位成功)──▶ HELD (TTL 15 分鐘) ──(金流回調成功)──▶ SOLD
       ▲                             │
       │                    (逾時未付款 / 取消)
       └─────────────── 釋放庫存（清票）◀┘
```

清票釋放的常見實作方式：

- **延遲佇列（Delayed Queue）**：建立待付款訂單時，同時往 RabbitMQ（TTL + DLX）或 RocketMQ 丟一則 15 分鐘後才被消費的檢查訊息；時間到時若訂單仍是 `HELD`，就改成 `EXPIRED` 並把庫存加回 Redis 與 DB。
- **定時掃描兜底（Reconciliation Cron）**：延遲佇列可能掉訊或延遲，實務上一定會搭配背景 job 定期掃描超過期限的未付款訂單強制關單，並用[冪等](/backend/api/design#冪等-idempotency)狀態轉換（`WHERE status = 'HELD'`）避免剛好同時付款成功造成的衝突。
- **批次釋放 vs 即時釋放**：有些系統會在固定時間（例如開賣後 1～2 小時）集中把所有未結帳的訂單一次清回票池，這就是「清票時段」常常比首波開賣更容易買到的原因。

## 實務觀察：為什麼「一台舊電腦 + 一個帳號」有時反而搶得到？

許多人直覺認為搶票全靠電腦硬體或手速，但從系統架構角度來看，瓶頸幾乎不在使用者本機的 CPU：

1. **排隊與連線隨機性**：進入 Virtual Waiting Room 或多台 Load Balancer 後端節點時，誰先拿到資源高度取決於當下的佇列分配與連線有沒有打到負載較輕的節點。
2. **網路延遲（RTT）與開賣對時**：從使用者端到售票主機（例如部署在 AWS Tokyo 或 Taipei Region）的網路延遲與 DNS/TLS 重用，影響遠大於本機渲染快個 5 毫秒；準確掌握伺服器時間（見 [Time & Clock Synchronization](/system/distributed#time--clock-synchronization)）才不會過早送出被擋或過晚送出排到隊尾。
3. **反機器人誤殺與懲罰**：高頻率無間隔刷新、多開過多分頁或異常自動化特徵容易觸發 WAF rate limit、滑動視窗封鎖或被降級到更嚴格的驗證挑戰，反而比正常單帳號操作更慢。
4. **清票波次效應**：首波開賣幾秒內票券只是進入 `HELD` 狀態而非全數 `SOLD`，真正懂得在清票與逾時釋放窗口操作的使用者，面對的競爭人數遠少於開賣第一秒。

## 深入與學術視角：一致性、公平性與機制設計

### 1. 強一致與最終一致的邊界

售票系統不需要「所有地方」都強一致，過度追求全局強一致只會把系統拖垮：

- **必須強一致（線性一致 / 原子單調遞減）**：庫存扣減、座位鎖定、付款狀態轉換（保證不超賣、不重複扣款）。
- **可接受最終一致**：首頁顯示「剩餘票數 / 熱賣中」、歷史訂單查詢、熱銷排行。這也是為何實務上常只顯示「熱賣中 / 剩餘少量 / 已售完」而不顯示精確數字——精確數字在萬人併發下送達瀏覽器的瞬間就已經過時了。

### 2. 分散式系統裡的「先來後到（FCFS）」其實不存在

在非同步網路中，由於不同使用者的路由跳數、ISP 擁塞與時鐘漂移都不同，伺服器收到封包的順序並不等於使用者點擊的真實物理時間。只要規則是「誰的封包先到誰贏」，就必然會演化出**延遲軍備競賽（Latency Arms Race）**：有人把腳本部署在跟售票系統同一個雲端機房（縮短 RTT 到 < 1ms）、用協定層直連跳過瀏覽器渲染。

這在經濟學與電腦科學上有高度相似的經典研究：Eric Budish、Peter Cramton 與 John Shim 在 2015 年的論文 *"The High-Frequency Trading Arms Race: Frequent Batch Auctions as a Market Design Response"* 指出，連續時間下的「先到先得（Continuous Limit Order Book）」必然誘發無止盡的微秒級延遲投資；只要把連續競速改成**離散批次拍賣 / 抽籤（Frequent Batch Auctions / Lottery）**，微秒級的速度優勢就會瞬間歸零。

這正是近年日本、韓國與台灣大型演唱會越來越普遍採用**「實名制 + 預先登記抽籤」**的根本原因：從系統架構來看，它把一個極難處理的「瞬間高併發寫入 + 反機器人攻防」問題，轉化成了平凡的「幾天內平緩收集名單 + 離線批次隨機抽樣（如 Fisher-Yates / Reservoir Sampling）」，同時解決了擴展性、黃牛競速與無障礙（Accessibility）公平性三大難題。

## Reference

- [拓元售票系統 tixCraft | AWS Solutions Library](https://aws.amazon.com/tw/solutions/case-studies/tixcraft/)
- [AWS Solutions: Virtual Waiting Room on AWS](https://aws.amazon.com/solutions/implementations/virtual-waiting-room-on-aws/)
- [Kafka Streams 實作了一個售票系統](https://www.facebook.com/groups/backendtw/permalink/3745495902250925/)
- [MaxBot 售票系統架構猜測與搶票建議](https://www.youtube.com/watch?v=alpy9HX6aRw)
- [為什麼我太太搶到8張（單帳號與售票機制實務觀察）](https://www.youtube.com/watch?v=d3JxIk4hLsw)
- Eric Budish, Peter Cramton & John Shim (2015), *The High-Frequency Trading Arms Race: Frequent Batch Auctions as a Market Design Response*, Quarterly Journal of Economics
