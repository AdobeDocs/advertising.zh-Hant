---
title: 建立投資組合績效的基準
description: 瞭解在啟動產品組合之前，如何評估歷史資料、模型涵蓋範圍和模擬。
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
source-wordcount: '656'
ht-degree: 0%
---
# 建立投資組合績效的基準

啟動產品組合之前，您或Adobe客戶團隊應建立效能基準。 搜尋、Social和Commerce使用歷史成本和轉換資料來預測效能，因此需要足夠的可靠資料來建立模型，並根據目前的預算或效能目標評估產品組合的潛力。

1. 收集資料並開始建立模型：

   * 確認已實作點選和轉換追蹤，且目標中的量度可供使用。 請參閱&quot;[關於搜尋、社交和Commerce的追蹤](/help/search-social-commerce/tracking/tracking-about.md)&quot;。

   * 將投資組合設定為&#x200B;**[!UICONTROL Active]**&#x200B;以模型化資料而不進行最佳化。 請參閱&quot;[變更投資組合](portfolio-change-status.md)的狀態&quot;。

   * 在投資組合設定中，使用[!UICONTROL Start Modeling From]選取包含完整資料的第一個日期，或保留空白以在投資組合生效時開始建立模型。 視需要排除資料不準確或不完整的日期。

   * 允許足夠的時間收集代表性資料。 對於使用Adobe Advertising畫素型轉換追蹤的廣告商，收集至少14天的資料。 在啟動前評估模擬時，應使用至少兩週的資料。

   如果您提供現有廣告網路帳戶的歷史收入摘要資料，搜尋、社交和Commerce會在這些帳戶同步時，擷取歷史點按資料。

1. （CPC和eCPC競標單位）評估是否有足夠的競標單位具備成本和收入模型：

   * [成本模型涵蓋範圍](/help/search-social-commerce/glossary.md#c-d)表示具有足夠曝光度的競標單位可以建立成本模型。

   * [收入模型涵蓋範圍](/help/search-social-commerce/glossary.md#q-r)表示具有收入模型的競標單位。

   適當的涵蓋範圍取決於產品組合的預算、規模和行銷活動組合；每個產品組合沒有一個最低百分比。 例如，若產品組合的每日預算為10,000 USD，且只有10個模型化的競標單位，可能就是不良的上市候選者，除非其僅包含品牌詞語。 如果產品組合有數百萬個競標單位，但只有1%的成本模式涵蓋範圍和0.05%的收入模式涵蓋範圍，在推出前可能還需要更多的曝光率。

   使用&quot;[檢視組合績效詳細資料](portfolio-details.md)&quot;來檢視個別競標單位預測和歷史績效。

1. （CPC和eCPC競標單位）調查模型涵蓋範圍不足：

   * *低曝光率：*&#x200B;在代表性競標層級提供足夠的曝光次數與點按次數，而不重複達到行銷活動預算上限。 逐步提高出價並監控結果。

   * *低成本模型涵蓋範圍：*&#x200B;檢查低出價或有限的市場量是否防止曝光。 檢閱產品組合的學習和零曝光率設定。 目前的控制項是[!UICONTROL Set Learning Budget]和[!UICONTROL Manually manage zero impression bid units]；它們的適用性不同。 請參閱&quot;[關於投資組合](portfolio-about.md#learning-and-exposure)&quot;。

   * *低收入模型涵蓋範圍：*&#x200B;如果產品組合有數千個競標單位仍在評估中，請在重新檢查涵蓋範圍前至少再等一週。 如果行銷活動預算正在限制流量，請檢閱[!UICONTROL Automatically adjust campaign budget limits]。 如果出價太低，請檢閱學習和曝光設定。

   * *低收入可能性：*&#x200B;請考慮移除無效競標單位、新增相關競標單位，或新增負面關鍵字。 請參閱&quot;[監控及管理投資組合績效](portfolio-monitor-manage-performance.md#bid-unit-set)&quot;。

   學習與自動預算調整會在最佳化期間生效。 有效的產品組合會繼續將資料模型化，而不會最佳化出價或預算。

1. 使用&quot;[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)&quot;監視實際效能。 將所有轉換量度納入投資組合的目標中。

1. 使用投資組合的目前設定來執行自訂模擬，以評估目前預算或目標的基準效能。

   執行自訂模擬需要[!UICONTROL Create Simulation]許可權。 請參閱「[從[!UICONTROL Portfolios]檢視](portfolio-create-simulation.md#run-simulation)執行並下載模擬」。

   將預測與廣告商的歷史結果和預期進行比較。 如果預計的效能低於預期，請在啟動前進行調查並解決問題。 您可能需要在另一個模擬中測試不同的引數，然後調整投資組合設定。

1. （具有相同目標與貨幣的多個使用中或最佳化投資組合）使用[!UICONTROL Spend Planner]評估投資組合集中的預算分配。 請參閱&quot;[使用[!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)&quot;。

當基準線支援計劃策略且產品組合符合啟動需求時，將其狀態變更為&#x200B;**[!UICONTROL Optimized]**。 請參閱[啟動及管理產品組合](portfolio-launch-manage.md#initial-setup)的概觀

>[!MORELIKETHIS]
>
>* [關於投資組合](portfolio-about.md)
>* [啟動及管理產品組合概觀](portfolio-launch-manage.md)
>* [Portfolio設定](portfolio-settings.md)
>* [檢視投資組合績效詳細資料](portfolio-details.md)
>* [從[!UICONTROL Portfolios]檢視執行並下載模擬](portfolio-create-simulation.md)
>* [監視和管理投資組合績效](portfolio-monitor-manage-performance.md)
