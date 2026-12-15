---
title: （新UI）關於投資組合
description: 瞭解產品組合如何使用目標、預測模型和支出管理來最佳化行銷活動績效。
feature: Search Portfolios, Search Optimization
exl-id: 8d023c22-a1dd-4608-8c72-0a61f055e7e5
TQID: 'https://experienceleague.adobe.com/w-NpuD1q3atytkO8AL-ekUWzwhX3NHH-byW9ZIY7WdU'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: ebef6e6f-6552-40b6-b842-0c5256698a4e
    internal-label: Predictive modeling
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '2873'
ht-degree: 0%
---
# （新UI）關於投資組合

*Beta功能*

產品組合是一組廣告行銷活動或廣告集，包括其關聯的關鍵字和廣告，由Search、Social和Commerce共同管理，以達成單一業務目標。 產品組合中的所有行銷活動都會使用相同的貨幣。

有些使用者角色可以建立和設定投資組合。 根據投資組合型別，投資組合設定可能包括投資組合目標、指派的行銷活動、花費策略、任何投資組合層級競標限制，以及建模和最佳化引數。 當您準備好進行搜尋、Social和Commerce以開始最佳化產品組合時，請將狀態變更為「已最佳化」。

您可以選擇將投資組合分組為[投資組合群組](portfolio-group-manage.md)，以便檢視整個群組的複合資料。

如需設定與持續管理相關概述，請參閱[啟動與管理產品組合概述](portfolio-launch-manage.md)。 如需評估結果和調整策略的指引，請參閱[監控和管理投資組合績效](portfolio-monitor-manage-performance.md)。

## 投資組合的運作方式 {#how-portfolios-work}

### 投資組合理論方法 {#portfolio-theory}

就像投資組合一樣，廣告投資組合結合了資產與不同的績效特徵。 Portfolio理論使用數學模型，藉由權衡每個資產的風險和回報，將整體回報最大化。 搜尋、Social和Commerce會使用AI驅動模型來套用此方法，以評估跨行銷活動及其競標單位的競標、預算和競標策略目標組合。

與獨立評估個別[競標單位](/help/search-social-commerce/glossary.md#a-b)的規則型方法不同，組合方法會考慮每個競標單位如何影響整個組合的效能。

由於行銷活動和競標單位可能花費不同的金額或獲得不同的回報，因此個別競標單位不需要自行達到產品組合的目標。 例如，一個關鍵字的每筆交易成本可能會高於產品組合目標，如果它的貢獻與其他競標單位一起，有助於產品組合獲得較高的整體回報，同時達到產品組合的目標。

### Portfolio目標 {#portfolio-objectives}

目標指定要追蹤和最佳化的轉換量度及其相對權重。 搜尋、Social和Commerce會使用這些量度來建立點選和收入模型，並使用總計加權轉換來評估效能，稱為投資組合的&#x200B;*目標值*。

例如，線上雜誌可能會在20 USD評估基本線上訂閱、在40 USD評估進階線上訂閱，以及在30 USD評估列印訂閱。 權重1、2和1.5分別代表這些相對值。

目標與支出策略共同運作：目標定義要最大化之專案，而支出策略則定義預算或績效目標，例如每月預算或目標ROI。 行銷活動競標策略會決定支援的目標型別和權重。 您可以對多個產品組合使用相同的目標，每個產品組合都有自己的支出策略。

如需詳細資訊，請參閱[關於目標](/help/search-social-commerce/goals/objectives/objective-about.md)。

### 將點按次數與轉換數繫結 {#clicks-to-conversions}

搜尋、Social和Commerce會使用點按和轉換資料，針對產品組合型別和行銷活動競標策略建立績效模型並最佳化產品組合競標、行銷活動預算和競標策略目標。 精確的追蹤和完整的轉換資料對於這些模型至關重要。

如需追蹤選項，請參閱[關於搜尋、社交和Commerce的追蹤](/help/search-social-commerce/tracking/tracking-about.md)。 如需透過整合提供的轉換和歸因資料，請參閱「[&#x200B; [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md)概述」和「[&#x200B; Adobe Advertising與 [!DNL Adobe Customer Journey Analytics]](/help/integrations/customer-journey-analytics/overview.md)整合概述」。

## 最佳化層級和競標策略支援 {#optimization-by-bid-strategy}

最佳化層級會決定Search、Social和Commerce管理投資組合的方式。 行銷活動或廣告群組競標策略會決定「搜尋」、「社交」和「Commerce」以及廣告網路要執行的動作。

### 最佳化層級 {#portfolio-types}

* *行銷活動層級最佳化：*&#x200B;搜尋、Social和Commerce會最佳化行銷活動預算，以及行銷活動層級的支援每次贏取成本(CPA)或廣告投資報酬率(ROAS)目標，以及CPC行銷活動的競標。

* *廣告群組層級最佳化：*&#x200B;搜尋、Social和Commerce會最佳化廣告群組層級支援的CPA或ROAS目標。 行銷活動預算仍可在行銷活動層級管理，而且競標可針對CPC行銷活動最佳化。

* *關鍵字層級最佳化：*&#x200B;搜尋、社交和Commerce會最佳化關鍵字層級的競標和行銷活動預算。 這是舊版最佳化層級。

行銷活動和廣告群組最佳化將搜尋、社交和Commerce模型與廣告網路的競標技術結合在一起。 針對智慧競標行銷活動，廣告網路會使用搜尋字詞、語言和作業系統等訊號控制拍賣時間競標。

即使產品組合僅包含CPC行銷活動，仍建議使用行銷活動或廣告群組層級最佳化。 如需設定詳細資訊，以及變更最佳化層級時的考量事項，請參閱&quot;[Portfolio設定](portfolio-settings.md)&quot;。

### 何時考量行銷活動或廣告群組層級最佳化 {#when-to-use}

發生下列情況時，請考慮這些最佳化層級：

* 投資組合的績效已經穩定或下降。

* 您想要使用熟悉的「搜尋」、「社交」和「Commerce」控制項來測試智慧型競標。

* 您想要搭配協力廠商自動化和監督使用智慧型競標。

* 帳戶包含許多廣泛比對關鍵字。

### 依競標策略提供支援 {#bid-strategy-support}

下表列出每個行銷活動或廣告群組競標策略的支援動作。 競標單位欄會依廣告網路識別支援的最佳化等級。 具有行銷活動和廣告群組層級最佳化的產品組合也可以最佳化CPC行銷活動的關鍵字競標，因此產品組合的最佳化層級和個別行銷活動的競標單位未必相同。

對於使用手動CPC競標的行銷活動，搜尋、Social和Commerce可以直接最佳化競標。 對於具有自動競標的行銷活動，廣告網路會控制最終競標，而Search、Social和Commerce可以最佳化支援的行銷活動預算和競標策略目標。

>[!NOTE]
>
>「智慧型競標」和「自動競標」經常互換使用，但兩者並不相同。 智慧型競標僅參考使用拍賣時間競標的[!DNL Google Ads]和[!DNL Microsoft Advertising]自動競標策略，這表示廣告網路會在每次拍賣時針對轉換或轉換值最佳化。

<!-- Add "Frequency of Bidding (or other actions, like adjusting campaign budget or bid adjustment values?) -->

| 競標策略 | 智慧型競標？ | 關鍵字 — /產品群組層級競標？ | 支援等級 | 目標型別 | 競標單位 | Adobe設定了哪些專案？ | 廣告網路設定了哪些專案？ |
|---|---|---|---|---|---|---|---|
| 手動CPC （僅限[!DNL Google Ads]選項） | — | 是 | 建立、編輯、最佳化 | 具有任何權重值的單一或多屬性目標 | 關鍵字+比對型別+促銷活動 | 關鍵字競標、行銷活動預算、競標調整值 | 不適用 |
| ECPC （增強型CPC） | 是 | 是 | 建立、編輯、最佳化 | 具有任何權重值的單一或多屬性目標 | 關鍵字+比對型別+促銷活動 | 關鍵字競標、行銷活動預算 | 即時調整競標 |
| 最大化點按次數[^1] | — | — | 建立、編輯、最佳化 | 無；僅針對點按次數最佳化 | Campaign | 行銷活動預算 | 即時調整競標，以在預算內最大化點按次數 |
| 將轉換次數最大化<br> （無論是否有TCPA） | 是 | — | 建立、編輯、最佳化 | 使用1的權數的單一屬性目標 | 行銷活動或廣告群組([!DNL Google Ads])<br>僅限行銷活動([!DNL Microsoft Advertising]) | 行銷活動預算，設定<br>TCPA時的目標CPA可以是[!DNL Microsoft Advertising]中的獨立競標策略) | 即時調整競標，以最大化預算內的訂單/銷售機會，在設定目標時達成CPA目標 |
| 最大化的轉換值<br> （無論是否有TROAS） | 是 | — | 建立、編輯、最佳化 | 具有任何權重值的多屬性目標，或權重值大於1的單一屬性目標（代表貨幣值） | 行銷活動或廣告群組([!DNL Google Ads])<br>僅限行銷活動([!DNL Microsoft Advertising]) | 行銷活動預算，設定<br>TROAS時的目標ROAS可以是[!DNL Microsoft Advertising]中的獨立競標策略) | 即時調整競標，以在預算內最大化收入/利潤，在設定目標時達成ROAS目標 |
| 目標曝光比重 | — | — | 建立、編輯 | 不適用 | 不適用 | 不適用 — 無法指派至投資組合 | 即時調整競標以符合曝光分享目標 |

[^1]：廣告網路上的[!UICONTROL Maximize Clicks]競標策略設定與搜尋、社交和Commerce目標[!UICONTROL Maximize Clicks]不同。 如果競標策略是[!UICONTROL Maximize Clicks]，則您應僅將其指派給具有行銷活動層級或廣告群組層級最佳化的產品組合，而不是具有關鍵字層級最佳化的產品組合。

### 行銷活動和廣告群組最佳化的轉換資料需求 {#conversion-data}

針對具有行銷活動和廣告群組最佳化之產品組合，「搜尋」、「社交」和「Commerce」以及廣告網路必須最佳化為相同的轉換量度。 支援的來源取決於產品組合中的行銷活動和目標。 如果您不確定哪個來源最適合您的組織，請洽詢您的Adobe客戶團隊。

#### [!DNL Google Ads]個追蹤的轉換 {#google-conversions}

針對行銷活動和廣告群組層級最佳化僅包含[!DNL Google Ads]個行銷活動的產品組合，您可以使用僅包含[!DNL Google Ads]個追蹤轉換（每個具有1的權重）的目標。 選取的轉換必須符合[!DNL Google Ads]在投資組合中最佳化行銷活動的轉換。

如需可用的量度和資料同步處理，請參閱&quot;[[!DNL Google Ads] 轉換資料](/help/search-social-commerce/tracking/google-conversion-data.md)&quot;。

#### [!DNL Microsoft Advertising]個追蹤的轉換 {#microsoft-conversions}

針對行銷活動和廣告群組層級最佳化僅包含[!DNL Microsoft Advertising]個行銷活動的產品組合，您可以使用僅包含[!DNL Microsoft Advertising]個追蹤轉換（每個具有1的權重）的目標。 選取的轉換必須符合[!DNL Microsoft Advertising]在投資組合中最佳化行銷活動的轉換。

如需可用的量度和資料同步處理，請參閱&quot;[[!DNL Microsoft Advertising] 轉換資料](/help/search-social-commerce/tracking/microsoft-conversion-data.md)&quot;。

#### [!DNL Adobe]和其他第一方轉換資料 {#first-party-conversions}

若要使用包含Adobe Advertising追蹤的轉換、[!DNL Adobe Analytics]追蹤的標準與自訂量度，或第一方企業摘要的轉換的目標來最佳化行銷活動和廣告群組層級，請啟用目標上傳。

這些產品組合可包括具有CPC和支援的自動化競標策略的[!DNL Google Ads]和[!DNL Microsoft Advertising]行銷活動，以及其他廣告網路的CPC行銷活動。

如需設定和轉換目標需求，請參閱「[啟用將目標上傳至廣告網路](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)」。

## 預測與模型 {#forecasting-models}

搜尋、Social和Commerce使用預測模型，以評估不同支出層級的促銷活動成效。 最佳化功能會使用這些預測來進行配置決策，而模擬可協助您在套用變更之前先評估潛在變更。

可用的模型選項取決於產品組合型別。 如需設定詳細資訊，請參閱&quot;[Portfolio設定](portfolio-settings.md)&quot;以及Search、Social和Commerce中提供的最佳化指南。

### 競標單位預測 {#bid-unit-forecasts}

最佳化功能會根據歷史績效，使用兩種模型預測不同支出層級競標單位的成本、流量及收入：

* *成本模型*&#x200B;會預測贏得拍賣所需的出價、點選或曝光量，以及適用於行銷管道的每次點選成本(CPC)或每千次曝光成本(CPM)。

* *收入模型*&#x200B;會根據產品組合目標中的點按或曝光資料和轉換量度，預測轉換率和預期回報。

預測品質取決於歷史資料的可用性、模擬低數量競標單位的能力，以及適應不斷變化的條件。 尾部關鍵字通常每天收到的點選次數少於一次，並且幾乎沒有自己的資料。 搜尋、Social和Commerce會使用有限混合模型，將多個競標單位的點按和收入資料加以叢集，並針對這些低流量辭彙建立通用模型。

模型每天都會重新建置，以因應競爭、季節性、使用者行為和廣告網路演演算法的變化。 行銷活動目標定位、比對型別和登入頁面變更也會影響效能。 模型半衰期控制最近資料的加權程度，而日期排除可防止非典型資料影響預測。

您可以從「[檢視產品組合效能詳細資料](portfolio-details.md)」檢查個別關鍵字預測。

### Portfolio模擬 {#portfolio-simulations}

Portfolio層級預測（稱為&#x200B;*模擬*）會估計支出與業務目標之間的折衷。 它們會顯示多個支出層級的預期成本、點按次數、目標值和轉換量度，以及對應的預算或目標。 使用這些量度來評估達成績效目標可能需要多少預算，以及您在該預算中可能期望的回報。

每週模擬都會使用產品組合的目前設定。 自訂模擬可以評估不同的花費策略和其他設定，而不需要變更產品組合本身。 模擬結果是預測，而不是保證。

如需詳細資訊和指示，請參閱[關於模擬](/help/search-social-commerce/plan/simulations/simulation-about.md)」和[從[!UICONTROL Portfolios]檢視](portfolio-create-simulation.md)執行並下載模擬。

針對具有相同目標與貨幣的已最佳化與使用中產品組合，[!UICONTROL Spend Planner]會使用每週模擬資料來建議最佳預算分配。 請參閱&quot;[使用[!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)&quot;。

### 關鍵字學習與曝光 {#learning-and-exposure}

學習與曝光選項有助於測試新的或測試不足的競標單位，而非將整個預算分配給成熟的執行者：

* *學習*&#x200B;使用[!UICONTROL Set Learning Budget]將產品組合支出目標的百分比配置給測試未學習的競標單位。 此選項適用於行銷活動層級和舊版關鍵字層級的最佳化。

* *零曝光曝光次數*&#x200B;使用[!UICONTROL Manually manage zero impression bid units]來增加缺少足夠資料以產生成本模型的CPC競標單位的出價，使用指定的增量、間隔和出價限制。 花費可能會超過分配的學習預算。

### 當天最佳化 {#intraday-bidding}

當天最佳化有助於回應當天發生的變更。 可用的選項取決於產品組合型別和行銷活動競標策略：

* [!UICONTROL Enable Intraday Pacing]一天會多次調整行銷活動預算，而不會永久變更產品組合的每日支出目標。 它適用於行銷活動和廣告群組最佳化只包含[!DNL Google Ads]和[!DNL Microsoft Advertising]智慧型競標行銷活動的產品組合。

* [!UICONTROL Enable Intraday Model And Optimize]會擷取額外的點按和成本資料、更新模型，以及視需要調整當天競標。 它適用於舊版關鍵字層級產品組合中的[!DNL Google Ads]和[!DNL Microsoft Advertising]行銷活動。

如需執行時間，請參閱「[產品組合的自動競標週期](portfolio-automated-bid-cycles.md)」。

### 成本和收入模式的半衰期 {#model-half-lives}

模型半衰期控制模型如何根據年齡加權每個成本事件或轉換，以快速回應不斷變化的市場條件。 半衰期之前的資料會收到最新資料一半的權重。

例如，如果收入模型的半衰期為30天，則來自30天前的收入會獲得最新收入權重的50%，而來自60天前的收入會獲得25%。 較短的半衰期對最近變更的反應較快；較長的半衰期則保留較舊資料的影響。

### 排除模型中的日期 {#exclude-model-dates}

使用[!UICONTROL Date Exclusions]從目前投資組合或帳戶中所有投資組合的成本或收入模型中排除非典型或遺失的資料。 移除排除作業會繼續使用模型中的該資料。

如需調整學習、半衰期和排除專案的相關指引，請參閱「[監控和管理產品組合績效](portfolio-monitor-manage-performance.md#adjust-modeling)」。

## 支出管理 {#spend-management}

支出管理選項取決於產品組合型別和行銷活動競標策略。

### 花費策略 {#spending-strategies}

支出策略可以最佳化目標值，同時嘗試以每日、每週、每月或根據一週或一個月中個別天的預算支出指定金額。 其他策略會在嘗試達到投資報酬率(ROI)、每筆交易成本(CPT)或邊際CPT目標的同時，將目標價值最佳化。 針對效能目標策略，您可以設定最小和最大每日支出目標。

### 最佳化的行銷活動預算 {#campaign-budgets}

搜尋、Social和Commerce可以自動調整個別行銷活動預算限制，以管理整個產品組合的支出。 它根據歷史績效和競標情況來估計每日行銷活動支出。 您可以指定最低行銷活動預算與預測支出的乘數。

在廣告網路上設定的行銷活動預算限制是以下兩者中的較大者：

* 預測的行銷活動支出乘以設定的乘數。

* 最低行銷活動預算限制。

### 網路支出份額 {#network-spend-share}

針對至少有兩個支援廣告網路之行銷活動的產品組合，[!UICONTROL Network spend share]會依網路設定最小和最大預算共用。 它支援每日、每週、每週日、每月日和每月支出策略，並且僅在[!UICONTROL Manually set campaign budget limits]停用時可用。

搜尋、社交和Commerce自動調整行銷活動預算時，網路支出限制會在設定的行銷活動預算倍增器和最低行銷活動預算設定範圍內運作。

### CPC行銷活動的最佳化競標調整 {#bid-adjustments}

針對最佳化產品組合中的合格CPC行銷活動，「搜尋」、「社交」和「Commerce」可以依裝置、行銷活動或廣告群組層級的受支援對象目標以及行銷活動層級的[!DNL Google Ads]位置目標自動調整競標。

對象和位置排除專案未最佳化。 每個調整型別會分別使用適用廣告網路的效能資料進行計算。 調整通常會在[每日競標週期](portfolio-automated-bid-cycles.md)期間更新，或在當天最佳化套用時更頻繁更新。

### 品牌曝光度 {#brand-awareness}

品牌關鍵字可在稍後按一下非品牌關鍵字後協助轉換，即使沒有收到直接轉換點數。 評估轉換路徑，以識別可能需要更多曝光度的術語。 對於最佳化的舊版關鍵字層級產品組合中的合格競標單位，限制可以支援品牌曝光，但覆寫最佳化處理者的競標決定。 如需評估指南，請參閱[監控和管理投資組合績效](portfolio-monitor-manage-performance.md#brand-strategy)。

## Portfolio狀態 {#portfolio-status}

投資組合可以有下列狀態：

<!-- **Link to include file for "Portfolio status"** -->

{{$include /help/_includes/search-portfolio-status.md}}

## [!UICONTROL Portfolios]檢視

[!UICONTROL Portfolios]檢視會列出篩選檢視中的所有現有投資組合，其中包含可自訂的效能資料。 您可以[自訂檢視表](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md)中的欄，並從工具列[&#128279;](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md)或[欄標題](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md)篩選資料以包含特定投資組合。

### 可用動作 {#available-actions}

* [建立投資組合](portfolio-create.md)

* [複製投資組合](portfolio-duplicate.md)

* 編輯設定：

  * [重新命名投資組合](portfolio-rename.md)

  * [編輯完整的投資組合設定](portfolio-edit.md)

  * 直接在投資組合列中編輯一些設定，包括投資組合狀態。

  * [使用大量工作表檔案大量編輯投資組合設定](portfolio-bulksheets.md)

* 深入研究產品組合中包含的廣告網路、帳戶、行銷活動、廣告群組和廣告，並選擇性地深入研究所包含行銷活動的關鍵字。 若要開始，請按一下投資組合名稱。 資訊會先由已篩選的[!UICONTROL Networks]檢視中的廣告網路列出。 按一下廣告網路以檢視已篩選[!UICONTROL Accounts]檢視中包含的帳戶，按一下帳戶以檢視已篩選[!UICONTROL Campaigns]檢視中的行銷活動，以此類推。

  若要從篩選的[!UICONTROL Campaigns]檢視開啟[!UICONTROL Keywords]檢視中的關鍵字清單，請按一下[!UICONTROL Keywords]欄中的值。

* 開啟投資組合的所有限制清單，包括限制層次和型別。 若要檢視限制清單，請按一下[!UICONTROL Constraints]欄中的[!UICONTROL Yes]。 當產品組合或其關聯的行銷活動和子行銷活動實體設定了影響支出的任何限制（包括網路、行銷活動預算、目標、CPC限制或競標單位限制）時，此選項可供使用。

* [檢視檢視中所有產品組合的效能圖表](portfolio-view-performance-graph.md)

* [檢視投資組合績效詳細資料](portfolio-details.md)

* [執行自訂模擬或下載每週模擬](portfolio-create-simulation.md)

* [檢視投資組合的變更記錄](portfolio-view-change-history.md)

* [下載[!UICONTROL Portfolios]檢視中的資料](portfolio-view-report.md)

* [將投資組合新增至投資組合群組並管理投資組合群組](portfolio-group-manage.md)

>[!MORELIKETHIS]
>
>* [啟動及管理產品組合概觀](portfolio-launch-manage.md)
>* [監視和管理投資組合績效](portfolio-monitor-manage-performance.md)
>* [建立投資組合](portfolio-create.md)
>* [複製投資組合](portfolio-duplicate.md)
>* [編輯投資組合](portfolio-edit.md)
>* [從[!UICONTROL Portfolios]檢視管理資料檢視報告](portfolio-view-report.md)
