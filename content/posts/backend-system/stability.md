---
title: "System Design: Stability & 服務等級"

author: Aryido

date: 2026-06-14T18:22:49+08:00

thumbnailImage: "/images/backend-system/system-design/stability/logo.jpg"

categories:
  - backend-system


comment: false

reward: false
---

<!--BODY-->
> 在系統設計裡 Stability（穩定性）是在面對流量暴增、硬體故障、網路延遲或依賴服務異常時，依然能維持可預期的效能與正常運作，也就是具備：
> - **可用性(Availability)** : 在任何時候使用服務，系統能不能正常回應
> - **可靠性(Reliability)** : 服務有沒有「正確地」完成，用戶能夠信任並持續使用該服務
> - **容錯(Fault Tolerance)** : 有些 component 壞掉的當下，整個系統能不能照樣撐住不中斷
> - **韌性(Resilience)** : 災難真的發生能優雅降級，並在短時間內自己重啟
>
> 但以上說明太抽象了，因此會需要用**可量化的指標**才能定義什麼叫**夠穩定**，該指標就是所謂的 Service Level Indicator(SLI)，再來用「目標」與「容錯額度」去決定架構成本，其中最重要的就是「可用性(Availability)」的定義，業界用「**幾個九**」來衡量可用性。

<!--more-->

---

系統發生問題通常可以歸納為幾種錯誤原因：
- **應用程式發生問題**: 某個服務程序 Crash、執行緒死鎖...
- **負載失衡與排隊雪崩**: 流量或處理時間失控、上游不斷重試（Retry Storm）...
- **基礎設施硬體出問題**: 某台伺服器當機、電力或機房基礎設施中斷

承上也可以知道在現實世界會發生錯誤的事件非常多元，故追求**完全無錯誤**，基本上是非常消耗資源甚至是無法達成的。為了在「永遠不當機」到「適度可靠」的現實和理想中找到平衡，Google 的 SRE 工程手冊裡有定義一張對照表 :

| 可用性(Availability) | 俗稱 | 每年停機(365天) | 每月停機(30天) |
|---|---|---|---|
| 99% | 兩個 9 | 3.65 天 | 7.2 小時 |
| 99.9% | 三個 9 | 8.76 小時 | 43.2 分鐘 |
| 99.99% | 四個 9 | 52.6 分鐘 | 4.32 分鐘 |
| **99.999%** | **五個 9** | **5.26 分鐘** | **25.9 秒** |

大概有 Site Reliability Engineer(SRE) 經驗的工程師都聽說過這個表格，這就是一個很好的例子，透過**數字**來表達所謂的「可用」要如何量化，同時也給出了一定的可容許錯誤區間。


# 可靠性衡量
Stability 需要透過「**數字**」來精準表達用戶對服務的感受。舉例來說，不應該只用「服務很慢」或「服務不穩定」等定性描述，而是要用「**量化**」的方式呈現，這就需要明確的標準、分級以及針對不同情況的應對方案，因此就引入 SLI(Service Level Indicator)、SLO(Service Level Objective)、SLA（Service Level Agreement）等等概念。


### SLI (Service Level Indicator)
SLI 定義「服務表現指標」及「測量計算方式」，基本會從**使用者角度(User Journey)** 來決定衡量服務穩定性的需要哪些指標，系統不同會有不同需要關注的指標，所以挑 SLI 的原則是：
- 從使用者的體驗指標 (Experience Metrics) 出發：例如社群網站使用者，最在乎文章出現得快不快，不會在乎 server 的 CPU 使用率有沒有過高，在這裡 CPU 使用率就不是一個好的 SLI
  {{< alert danger >}}
但 CPU 使用率對於系統監控和資源使用是有意義的，是診斷問題關鍵，但不是問題本身。這裏說的「不是一個好的 SLI」是說不滿足 User Journey 的情況
{{< /alert >}}
- 指標數量不要太多：導入 SLI 和 SLO 的第一步，就是先定義服務的主要功能所對應的 Critical User Journey(CUJ)，所以一個服務通常挑兩到三個關鍵 SLI 指標就夠，挑了太多不會有人去看


例如常見的指標： 網頁使用者關心的是載入「延遲 Latency」; 通訊服務中用戶發送訊息給另一方的「成功率」等等，這些數值會來源於監控系統(Datadog、Grafana/prometheus、Cloud Monitoring 等等)實際量測服務後得到的數字。

{{< alert info >}}
可靠性並非由服務提供者的監控數據單方面決定，而是取決於用戶的實際體驗與感知
{{< /alert >}}


### SLO (Service Level Objective)
SLO 是給 SLI 訂的**目標值**，代表內部團隊的期待 Stability 目標。例如團隊內部定的 SLO 期望標準是「**可用性 SLI 在 30 天內要 ≥ 99.9%**」
{{< alert success >}}
承之前上面的表格，知道**可用性 SLI 在 30 天內要 ≥ 99.9%**的目標，代表是**每月停機時間只有 43.2 分鐘**。 SLO 也同時這也代表著要建造多昂貴的系統和花多少心力。
{{< /alert >}}

### SLA (Service Level Agreement)
SLA 是基於 SLO 與用戶簽訂的**商業契約**，列明對外的承諾。對於訂閱制服務來說，因為用戶與公司間的契約，會明確規定與這些指標相關的標準，未達標的話，通常是需要給服務費抵扣額（Service Credit）、賠錢或者延長服務期，具體依照合約為準。

{{< alert danger >}}
由於沒有達成會要賠償，所以通常 SLI 數值會定義保守一點，例如 SLO 是 99.9% 但 SLA 會寫 99.5%，讓自己不要一出錯就違約
{{< /alert >}}

### Error Budget 

當定義了 SLI 並設定了 SLO 作為目標後，接下來需要管理風險與錯誤，以應對目標未達成的狀況，因此引入 Error Budget 概念，允許服務在一定範圍內發生失敗或穩定性下降的容忍度。舉例來說 : 

> SLO 定義一個月內可用率 `99.9%`，代表允許有 `0.1%` 的錯誤率。

對照前面的「幾個 9 表格」知道 `0.1%` 的錯誤率相當於一個月內約 43.2 分鐘的容錯時間，這數值就是 Error Budget ，它對錯誤容忍區間有一個確定性的描述，實務上可能一次 deploy 出問題、發現到 rollback 可能要花 15 分鐘的時間，這樣算起來的話，等於一個月有 3 次出錯的機會。當 Error Budget 的餘裕時，可以大膽去上線新功能或做風險比較高的變更，利用這個額度去試錯 ; Error Budget 燒完的話，可能就要回頭轉去維護系統，專注於提升服務穩定性。

{{< alert warning >}}
Error budget 的定義就是 `100% − SLO`，所以 SLO 是 99.9% 時，錯誤預算是 0.1%。大致上不用 SLA 來算，是因為錯誤預算的用途是提早煞車，因此 SLO 通常要訂得比 SLA 嚴格，兩者的差距就是安全緩衝。
{{< /alert >}}

承上了解定義後，根據的系統不同，會有不同需要關注的指標或者不同的指標計算方式，其中可用性(Availability) 是最常見的指標之一，可以更詳細的定義 SLI/SLO/SLA，例如：

Payments 付費服務被認為是 critical user journey，那可以定義：

| 項目 | 內容 |
| --- | --- |
| **SLI 類型** | 可用性 (Availability) |
| **SLI 名稱** | **Payments** API 可用性 |
| **SLI 規格** | 在 region us-east 下在 api-gateway 測量，所有 **Payments** 相關的 API 請求( url 路徑在 `/(payments)` 下的)，回應狀態碼不是 5XX 和 404 的請求比例。|
| **SLI 實作** | ```(1 − (5XX和404請求數/總請求數)) × 100%```  |
| **SLO** | 每月 99.9% 的 API 請求成功 |
| **Error Budget** | 每月總請求數的 0.1 %
| **SLA** | 每月總請求數的 99.5%

有一些可以討論的點：

- region 範圍需要定義明確，是每個 region 算，還是全平台合計，合計的話，只有單一 region 出事可能會被稀釋，可能無法反映真實情況

- 選擇最外層的 api-gateway 測量，是因為 SLI 設計要以用戶旅程為主，所以例如 DB 搜尋時間、 Cache 是否命中，這些對用戶來說透明的組件不會直接將它作為 SLI，而是通過高層次的指標（如 HTTP 響應時間）反映


---

# 「持久性Durability」 VS 「可用性 Availability」
「持久性」和「可用性」在特定設計決策上，兩者會有衝突，必須決定取捨。

- 以 Kafka 為例，`acks=all` 搭配 `min.insync.replicas=2`，就是必須要有 replica 保證比較高的持久性，但如果沒有 replicas，會拒絕寫入，導致可用性下降。

- [ Amazon 的雲端儲存 S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html) :
  - 持久性 : 99.999999999%(11 個 9)
  - 可用性 : 99.99%(4 個 9)
  - [S3 SLA](https://aws.amazon.com/tw/s3/sla/) : 當月低於 99.9% 就能獲得服務抵免，起跳為 10%

  S3 當初設計上就是以超高的持久性來規劃，檔案存放在資料中心的硬碟，並可以有多個可用區 (AZ)，所以持久性受到保證。

---

除了看到 SLI 變動異常後去主動尋找錯誤原因，防範未然也是很重要的，為了達成預防目的，也經常會去**監控系統資源**，獲取如 CPU、Memory、DB、Cache 等內指標，來提前防止問題發生。

# [排隊理論(Queueing Theory)](https://kenji.blog/zh-tw/p/queuing-theory-basics/#%E4%BD%BF%E7%94%A8%E7%8E%87%E7%9A%84%E9%99%B7%E9%98%B1%E7%82%BA%E4%BB%80%E9%BA%BC%E9%9A%8A%E4%BC%8D%E6%9C%83%E7%AA%81%E7%84%B6%E8%AE%8A%E9%95%B7)

系統崩潰主要都是「**懸崖式**」發生的，考慮以下情況：
- 系統最多扛**每秒 100 筆**，那在 80, 90 筆的時候，系統狀態如何呢？
- 當流量變大兩倍，系統大概會是慢兩倍的「線性」增長嗎？

以下是一個實際觀察的範例，假設伺服器有一條關鍵寫入通道，處理每一則訊息平均要 `10ms`，換算下來理論極限是**每秒 100 筆**請求：
- 先從「每秒 10 筆」開始測試，CPU 利用率百分之十，這時候請求幾乎不用排隊，平均 `11.1ms` 就能完成
- 再來把流量拉高到「每秒 50 筆」，CPU 利用率來到一半，平均回應時間變成 `20ms`。看起來還不錯，比上次流量多了 5 倍，但是平均回應時間只增加 2 倍
- 把流量推到「每秒 80 筆」，利用率 80%，平均延遲 `50ms`。這次流量比上次增加不到兩倍，然而平均回應時間暴增超過 2 倍
- 「每秒 90 筆」， CPU 來到 90%，延遲直接到 `100ms`，可以發現延遲明顯增加
- 只再多加 5 筆， 每秒 95 筆時平均延遲瞬間飆到兩百毫秒 ； 最後推到「每秒 98 筆」回應時間直接炸到 `500ms`，明明沒還到理論極限，卻足足比原本定義的**每一則訊息平均要 `10ms`還要慢了 50 倍**。

延遲曲線**不會是一條平滑的線性斜坡**，而是滿足 Queueing Theory 經典公式：

> 當請求隨機到達時，平均等待時間 跟「 `1 - 利用率`」**成反比**

因為請求可能好幾筆剛好在同一毫秒撞進來，後面的人就得排隊，所以當利用率越靠近 100%，排隊就越消化不完， queue 就會不斷變長直到吃光記憶體，**系統並不會慢慢地變慢的，會在到了極限邊緣一下子崩盤**。

{{< image classes="fancybox fig-100" src="/images/backend-system/system-design/stability/estimate.jpg" >}}

這也是為什麼系統逼近限界會蠻可怕的原因，也解釋了為什麼許多大型系統設計 Auto Scaling（自動擴展）觸發的閾值，不會等到資源使用率達到 90% 或 100% 才擴容，常設在 60% ~ 75% 就觸發。


---

### 參考資料

- [採用 SLI/SLO 來提升系統可靠性 - 第一部分：介紹與採用原因](https://techblog.lycorp.co.jp/zh-hant/sli-and-slo-for-improving-reliability-1)

- [【System Design】從100人到百萬人，為什麼伺服器還沒滿載就先崩潰？](https://www.youtube.com/watch?v=x-JZ9uS_STc&list=PLI2yZSCtieJA&index=1&t=409s)

- [閒聊設計 Slo 與 Sli](https://ganhua.wang/slo-sli)

- [Day 2：先講清楚要看什麼：SLI、SLO 與 Error Budget](https://ithelp.ithome.com.tw/m/articles/10407007)



