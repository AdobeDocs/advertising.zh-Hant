---
title: 監控和管理產品組合績效
description: 瞭解如何監控實際和預測的產品組合績效、調整策略，以及識別成長機會。
feature: Search Portfolios, Search Optimization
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
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '1915'
ht-degree: 0%
---
# 監控和管理產品組合績效

啟動產品組合後，請繼續監視實際和預測的效能、分析趨勢，並視需要調整其設定。 Adobe客戶團隊、機構團隊或廣告商會根據service level agreement執行這些任務。

可用的最佳化控制項取決於產品組合型別和行銷活動競標策略。 如需功能適用性，請參閱&quot;[關於投資組合](portfolio-about.md)&quot;。 如需執行時間，請參閱「[產品組合的自動競標週期](portfolio-automated-bid-cycles.md)」。

## 監視效能問題 {#monitor-issues}

每天檢視自訂警報，瞭解帳戶、行銷活動和產品組合目前或潛在的問題。 觸發警示時，指定的收件者會收到電子郵件通知，而警示會顯示在[!UICONTROL Custom Alerts]面板的[!UICONTROL Triggered Alerts]檢視中。

針對與您的目標相關的條件設定警報，例如沒有轉換的高成本，或沒有支出的有效行銷活動。 選擇評估期間時，允許正常的報告和歸因延遲。 警示會識別狀況，而非其原因。 請參閱&quot;[管理自訂警報](/help/search-social-commerce/common-tasks/alerts-manage.md)&quot;。

## 監視實際效能 {#monitor-actual}

每日審查產品組合績效，使用七天平均支出和ROI趨勢，評估與短期和長期目標的符合性。 設定報表時，將所有轉換量度納入產品組合的目標中。

### Portfolio效能

* 使用[!UICONTROL Portfolios]檢視來比較產品組合，並深入研究其廣告網路、帳戶、行銷活動和子實體。 使用投資組合群組來檢視綜合績效。 請參閱&quot;[關於投資組合](portfolio-about.md)&quot;和&quot;[管理投資組合群組](portfolio-group-manage.md)&quot;。

* 檢閱產品組合詳細資訊，瞭解實際和預測的量度、模型準確性，以及目標與實際支出的比較。 請參閱[檢視投資組合效能詳細資料](portfolio-details.md)。

* 執行可設定的&quot;[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)&quot;以比較一段時間內的結果，並將轉換量度納入目標中。

### 關鍵字效能

針對具有CPC行銷活動的產品組合，檢閱曝光數、點按數、CPC、RPC和轉換次數來識別正面和負面趨勢：

* 從產品組合詳細資料中向下展開至關鍵字，或篩選[!UICONTROL Keywords]檢視以找出適用的行銷活動或廣告群組。

* 針對投資組合或行銷活動執行「[[!UICONTROL Keyword Report]](/help/search-social-commerce/reports/management/basic-advanced/keyword-report.md)」，包括目標中的所有轉換量度。

每週審視前五個或前十個關鍵字，以瞭解市場趨勢的變化。 若要將報表焦點放在績效最高的執行者上，請依據對您的目標最重要的量度排序，並限制列。 例如，依遞減順序排序並將報表限製為100列會顯示順序最多的100個關鍵字。

### 廣告效益

在[!UICONTROL Ads]檢視中檢視相關帳戶、行銷活動或廣告群組的績效。 執行&quot;[[!UICONTROL Ad Variation Report]](/help/search-social-commerce/reports/management/basic-advanced/ad-variation-report.md)&quot;以比較廣告，包括目標中的所有轉換量度。

### 地理效能

使用&quot;[[!UICONTROL Geo Distribution Report]](/help/search-social-commerce/reports/management/basic-advanced/geo-distribution-report.md)&quot;評估所選投資組合或帳戶中行銷活動的付費點按和可用轉換資料的估計地理分佈。 在目標中包含所有轉換量度。 使用此資訊來評估地理位置鎖定目標機會。

## 監視預測效能 {#monitor-predicted}

至少每週複查預測績效，並在預測或實際結果指出問題或商機時調整設定。 能否存取模擬和報表取決於您的許可權。

### 模擬

Portfolio模擬會估計目前支出目標以及較低和較高目標時的預期流量和目標值。 每週至少審查一次模擬，並使用自訂模擬在套用之前評估支出策略和其他設定的變更。

請參閱&quot;[關於模擬](/help/search-social-commerce/plan/simulations/simulation-about.md)&quot;和&quot;[從[!UICONTROL Portfolios]檢視](portfolio-create-simulation.md)執行並下載模擬。&quot;

### 模型準確度 {#model-accuracy}

比較至少過去七天的實際結果與預測，以說明星期幾趨勢：

| 預測 | 可接受的七天偏差 | 對應的實際至預測範圍 |
| --- | --- | --- |
| 成本 | 10% | 實際支出是預測支出的90%至110%。 |
| 收入 | 15% | 實際收入是預測收入的85%-115%。 |

調查較大的偏差。 在「[檢視產品組合績效詳細資料](portfolio-details.md)」中，檢閱產品組合的模型正確性趨勢和基礎競標單位預測及歷史記錄。 廣告商層級&quot;[[!UICONTROL Forecast Accuracy Report]](/help/search-social-commerce/reports/management/model-accuracy/forecast-accuracy-report.md)&quot;可讓您比較不同產品組合之間的每日預測準確度。

### 各投資組合的預算分配

對於具有相同目標與貨幣的已最佳化與使用中產品組合，請使用[!UICONTROL Spend Planner]來評估預算分配。 請參閱&quot;[使用[!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)&quot;。

## 調整投資組合策略 {#adjust-strategies}

使用實際和預測的績效、變更的業務目標和市場狀況來決定哪些設定需要調整。 如需指示，請參閱&quot;[編輯投資組合](portfolio-edit.md)&quot;。

### 使用模擬調整預算 {#adjust-budget}

在變更關鍵產品組合設定之前，請使用模擬來估計對轉換和其他效能測量的影響。 如果自模擬中所使用的資料以來，市況已經變更，請將實際結果與模擬結果進行比較，並解決計畫時的差異。

* *長期計畫：*&#x200B;結合目前的模擬與數年的歷史產品組合、關鍵字和廣告資料，以識別點按數、CPC和轉換率的流量趨勢和季節性因素。 將未來的業務計畫和市場成長納入年度預測。 每季修訂預測，並使用預測來指導每月預算分配。

* *短期計畫：*&#x200B;檢閱月內與周內趨勢。 當需求或轉換率依日而異時，請使用支援的支出策略，將較高的預算配置給較強大的期間。 例如，短期貸款需求可能會在月中或月底達到頂峰，而旅行需求則可能在一週中的某天發生變化。

當目前配置不再支援其目標時，調整投資組合的支出策略或目標。

### 調整目標 {#adjust-objective}

分析銷售funnel以判斷轉換量度權重是否仍反映其與業務的相對值。 若為具有多個轉換量度的目標，請要求Adobe客戶團隊協助使用回歸分析計算適當的權重。

當業務優先順序變更時新增或移除量度。 轉換前量度可協助識別有利可圖的尾部條款的價值；與Adobe客戶團隊共用可用的轉換前資料以供分析。 如果適用，請調整目標的點按值，以變更相對於轉換的點按權重。

請參閱&quot;[編輯目標](/help/search-social-commerce/goals/objectives/objective-edit.md)&quot;。 若要指派不同目標給投資組合，請參閱&quot;[編輯投資組合](portfolio-edit.md)&quot;。

### 調整模型引數 {#adjust-modeling}

如需學習、半衰期和日期排除的相關背景，請參閱「[關於投資組合](portfolio-about.md#forecasting-models)」。 如需設定詳細資訊，請使用Search、Social和Commerce中的最佳化指南。

#### 學習與零曝光率

如果產品組合型別和行銷活動競標策略支援學習和零曝光數，請考慮在下列情況下調整這些設定：

* 您新增競標單位。

* CPC或eCPC競標單位的成本或收入模式涵蓋範圍較低。

* 個別競標單位的競標較低，且不採用成本模式。

當未經測試的競標單位耗用太多支出，且不產生轉換時，降低學習預算。 比較每日點選次數少於一次的尾部字詞的實際和預測成本，以判斷學習是否從既有執行者那裡轉移預算。

#### 成本和收入模式的半衰期

較短的半衰期可讓模型更迅速地回應最近的變更，但會使效能更加不穩定。 較長的半衰期會保留更多歷史資訊。

在下列情況下，請考慮降低成本模式的半衰期：

* 競爭、市場趨勢、季節性或廣告網路演演算法有所變更。

* 產品組合預算大幅或頻繁變更，或行銷活動重複達到其預算上限。

* 廣告、登陸頁面或價格變更，包括促銷活動期間的變更。

* 發生異常搜尋活動。

考慮在廣告、登陸頁面、定價、競爭或市場趨勢變更時縮短收入模式的半衰期。 請避免使其太短，以遺失尾部字詞的有用轉換資訊。

當轉換資料因摘要或剖析問題而延遲或暫時遺失時，請考慮提高收入模型的半衰期。 同時調查並解決基礎資料問題。

#### 排除非典型或遺失的資料

在下列情況下，請考慮將日期從成本或收入預測中排除：

* 在暫時事件期間，點按數、曝光數或收入是非典型的，不應該影響未來的最佳化。

* 點按或收入摘要資料已遺失超過24小時。

當對應的模型半衰期較長時，單一非典型日的影響可能較小。 在排除它之前評估影響。

## 識別成長機會 {#growth-opportunities}

### 展開或刪減競標單位集 {#bid-unit-set}

除了產品選項和自然成長所導致的變更，請檢閱產品組合的競標單位是否支援其目標。

#### 新增競標單位或變更比對型別

發生下列情況時，請考慮展開競標單位集：

* 與現有廣泛比對關鍵字相符的搜尋字詞每週會產生多個轉換。 考慮將其新增為關鍵字。 使用&quot;[[!UICONTROL AdWords Search Query Report]](/help/search-social-commerce/reports/management/specialty/adwords-search-query-report.md)&quot;或&quot;[[!UICONTROL Bing Ads Search Query Report]](/help/search-social-commerce/reports/management/specialty/bing-ads-search-query-report.md)&quot;來識別搜尋字詞，並評估可用的轉換資料。

* 更廣泛的或片語比對可提供完全相符關鍵字的相關額外流量。

* 成功的搜尋競標單位存在於一個廣告網路上，但不存在於另一個廣告網路上。 使用&quot;[[!UICONTROL Keyword Report]](/help/search-social-commerce/reports/management/basic-advanced/keyword-report.md)&quot;來比較不同網路的涵蓋範圍。

* 產品組合無法花費預算，因為它的競標單位太少，或現有的競標單位已達到其可用的流量潛力。

* 高績效競標單位暫停或刪除，且無業務原因。 重新啟用廣告商之前，請先取得他們的核准。

>[!NOTE]
>
>* 新增或重新啟用競標單位可能會在收集資料時使效能不穩定。 系統通常會在一到三週內進行調整。
>* 在[!DNL Google Ads]和[!DNL Microsoft Advertising]行銷活動中，變更關鍵字的相符型別會刪除現有關鍵字並建立新關鍵字。
>* 若要進行舊版關鍵字層級最佳化，請考慮在新增競標單位或變更比對型別以便測試新競標單位後，啟用學習和零曝光度。

如需指示，請參閱&quot;[管理關鍵字](/help/search-social-commerce/manage/keywords/keyword-manage.md)&quot;。

#### 新增負面關鍵字

對於產生付費流量但不導致轉換的搜尋詞，請考慮其負值關鍵字。 只有在您確定詞語不會產生有價值的轉換時，才新增詞語為負值。 如果產生少量的轉換，請考慮改用完全相符關鍵字來保留該流量。

#### 移除競標單位

檢閱出價高的競標單位，但不含移除的曝光數，除非它們支援刻意的品牌策略。 在移除低效的關鍵字之前，請檢查它們是否協助使用&quot;[[!UICONTROL Keyword Assist Report]](/help/search-social-commerce/reports/management/assist/keyword-assist-report.md)&quot;之其他競標單位的轉換。

### 調整品牌策略 {#brand-strategy}

請定期檢閱付費搜尋轉換路徑，以判斷品牌辭彙是否值得進一步曝光。 「[[!UICONTROL Keyword Assist Report]](/help/search-social-commerce/reports/management/assist/keyword-assist-report.md)」會顯示關鍵字和位置模式及其對轉換的貢獻。 轉換路徑可跨越行銷管道和產品組合。

使用模式作為進一步評估的證據，而不是證明提高競標會導致更多轉換：

| 轉換路徑 | 考量 |
| --- | --- |
| 品牌關鍵字後面接著非品牌關鍵字，例如「Acme Shoes」後面接著「leather shoes」 | 品牌詞語可能有助於之後的轉換，並且即使沒有直接轉換點數，也應保證有較高的曝光率。 |
| 品牌關鍵字後面接著另一個品牌關鍵字 | 僅圖樣本身並不表示需要額外的曝光。 |
| 非品牌關鍵字後面接著品牌關鍵字 | 使用者最初對非品牌術語做出回應；僅模式並不表示需要提高品牌出價。 |

對於最佳化舊關鍵字層級產品組合中的合格競標單位，限制可以支援品牌曝光策略。 它們會覆寫最佳化處理程式的競標決定，因此請評估它們對專案組合績效的影響。 請參閱&quot;[管理限制](/help/search-social-commerce/goals/constraints-manage.md)&quot;。

### 調整地理定位 {#geographical-targeting}

使用&quot;[[!UICONTROL Geo Distribution Report]](/help/search-social-commerce/reports/management/basic-advanced/geo-distribution-report.md)&quot;來識別轉換效能較佳的區域。 例如，如果行銷活動在加利福尼亞的轉換率大幅提高，請考慮針對該地區進行更聚焦的目標定位。

使用行銷活動設定更新地理目標，並在支援時使用廣告群組設定。 適用的廣告群組設定會覆寫行銷活動設定。 請參閱&quot;管理行銷活動[&#128279;](/help/search-social-commerce/manage/campaigns/campaign-manage.md)&quot;。

>[!CAUTION]
>
>突然的市場變化可能讓其他地區獲利。 在排除區域之前先評估趨勢，並將地理鎖定目標與本機相關的關鍵字和廣告結合。

### 調整網站目標定位 {#site-targeting}

使用&quot;[[!UICONTROL Domain Referral Report]](/help/search-social-commerce/reports/management/basic-advanced/domain-referral-report.md)&quot;評估反向連結網域和可用的轉換資料。 如果廣告網路的合作夥伴網站或特定網站在未經轉換的情況下持續產生流量，請考慮使用適用的行銷活動或廣告群組控制項將其排除。

排除網站時請務必小心，因為內容和市況可能會迅速改變其價值。 如需可用的設定，請參閱&quot;[管理行銷活動](/help/search-social-commerce/manage/campaigns/campaign-manage.md)&quot;。

>[!MORELIKETHIS]
>
>* [關於投資組合](portfolio-about.md)
>* [啟動及管理產品組合概觀](portfolio-launch-manage.md)
>* [編輯投資組合](portfolio-edit.md)
>* [檢視投資組合績效詳細資料](portfolio-details.md)
>* [從[!UICONTROL Portfolios]檢視執行並下載模擬](portfolio-create-simulation.md)
>* [管理自訂警報](/help/search-social-commerce/common-tasks/alerts-manage.md)
