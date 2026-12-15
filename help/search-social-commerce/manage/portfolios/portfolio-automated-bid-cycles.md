---
title: 產品組合的自動化競標週期
description: 瞭解最佳化產品組合的競標、競標調整和行銷活動預算可能何時變更。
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
source-wordcount: '360'
ht-degree: 0%
---
# 產品組合的自動化競標週期

搜尋、Social和Commerce可能會在下列時間變更最佳化產品組合中CPC行銷活動的出價和自動出價調整。 所有時間均在廣告商的時區內。

## 競標與競標調整執行 {#bid-execution}

| 執行時間 | 適用的投資組合 | 條件 |
| --- | --- | --- |
| 00:00 （午夜） | 所有合格的最佳化產品組合 | 一般的每日競標執行週期開始。 |
| 07:00-11:00，每小時 | 符合資格的舊版關鍵字層級產品組合，已啟用當天最佳化 | 已視需要變更[!DNL Google Ads]和[!DNL Microsoft Advertising]行銷活動中的競標單位。 |
| 12:00 （中午） | 合格的最佳化產品組合 | 啟用[!UICONTROL Automatically adjust campaign budget limits]時，11:30進行的支出目標變更可能需要在正常執行週期之間變更預算和競標。 針對當天最佳化的產品組合，不需要變更競標時會略過此週期。 |
| 13:00-17:00，每小時 | 符合資格的舊版關鍵字層級產品組合，已啟用當天最佳化 | 已視需要變更[!DNL Google Ads]和[!DNL Microsoft Advertising]行銷活動中的競標單位。 |

啟用自動裝置、位置或對象競標調整時，相關的調整可能會在相同的執行時間變更。

>[!NOTE]
>
>當趨勢穩定並與預測一致，或變更不會影響收入時，競標和競標調整不會變更。 當投資組合因為零曝光競標而超支超過20%時，也不會變更。

## 行銷活動預算調整 {#budget-adjustments}

[!UICONTROL Automatically adjust campaign budget limits]啟用時，行銷活動預算調整會在21:00開始，之後才會正常執行競標。 在一般執行週期之間變更產品組合支出目標可能也需要中午調整行銷活動預算。

對於具有[!UICONTROL Enable Intraday Model And Optimize]的舊版關鍵字層級產品組合，[!DNL Google Ads]和[!DNL Microsoft Advertising]行銷活動預算的必要變更會在下一小時的一小時執行，而不是等到中午。 例如，在10:30進行的變更可能會導致11:00的預算調整。

混合產品組合有單獨的[!UICONTROL Enable Intraday Pacing]選項，可一天多次調整行銷活動預算。 這不是舊版當天競標執行排程。 如需兩個選項的適用性和概觀，請參閱&quot;[關於投資組合](portfolio-about.md#intraday-bidding)&quot;。

您可以使用&quot;[檢視產品組合的變更記錄和競標變更記錄](portfolio-view-change-history.md)&quot;來檢視競標變更。

>[!MORELIKETHIS]
>
>* [關於投資組合](portfolio-about.md)
>* [Portfolio設定](portfolio-settings.md)
>* [檢視投資組合的變更記錄和競標變更記錄](portfolio-view-change-history.md)
>* [監視和管理投資組合績效](portfolio-monitor-manage-performance.md)
