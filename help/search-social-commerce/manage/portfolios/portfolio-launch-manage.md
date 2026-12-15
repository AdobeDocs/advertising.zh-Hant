---
title: 啟動及管理產品組合概覽
description: 瞭解啟動和最佳化產品組合的初始設定和持續管理任務。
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
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '786'
ht-degree: 0%
---
# 啟動及管理產品組合概覽

Adobe Advertising會與每個廣告商合作，設定啟動新產品組合所需的資料。 上市後，Adobe客戶團隊、機構團隊或廣告商會監控產品組合，並視需要調整其元件和設定，以符合廣告商的目標。 這些工作的責任取決於service level agreement。

啟動產品組合表示將其狀態變更為最佳化，讓Search、Social和Commerce開始最佳化。 執行的動作取決於產品組合型別和行銷活動競標策略；請參閱&quot;[關於產品組合](portfolio-about.md#optimization-by-bid-strategy)&quot;。

使用[產品組合生命週期工作流程](#portfolio-workflow)進行初始設定和持續管理。 如需行銷活動和廣告群組最佳化產品組合的特定指引，請參閱[最佳化考量](#campaign-ad-group-optimization)。

## Portfolio生命週期工作流程 {#portfolio-workflow}

### 初始設定和啟動 {#initial-setup}

Adobe Advertising提供行銷活動資料後，請使用下列工作流程。 連結的主題提供詳細的指示和要求。

1. 建立業務目標，除非您將使用現有目標。 請參閱&quot;[建立目標](/help/search-social-commerce/goals/objectives/objective-create.md)&quot;。

1. 建立投資組合、指派其目標和行銷活動，並設定其設定。 請參閱&quot;[建立投資組合](portfolio-create.md)&quot;和&quot;[Portfolio設定](portfolio-settings.md)&quot;。

   針對具有行銷活動和廣告群組最佳化之產品組合，也請檢閱&quot;[關於產品組合](portfolio-about.md#conversion-data)&quot;，以了解轉換資料需求和下列[啟動考量事項](#launch-considerations)。

1. （選用；舊版關鍵字層級產品組合中的合格競標單位）設定競標限制。 請參閱&quot;[管理限制](/help/search-social-commerce/goals/constraints-manage.md)&quot;。

1. 收集點按數和收入資料，並在最佳化之前建立效能基準。 請參閱&quot;[建立投資組合績效的基準](portfolio-establish-baseline.md)&quot;。

1. 如果基線分析指出需要變更，請調整投資組合設定。 請參閱&quot;[編輯投資組合](portfolio-edit.md)&quot;。

1. 檢閱啟動需求，然後將使用中投資組合的狀態變更為&#x200B;**[!UICONTROL Optimized]**。 請參閱&quot;[變更投資組合](portfolio-change-status.md)的狀態&quot;。

### 持續管理 {#ongoing-management}

上市後，請繼續評估結果，並視需要調整產品組合：

* 使用自訂警報每日監視效能問題。 審查產品組合績效、包含的行銷活動實體和報表以評估趨勢。

* 至少每週檢閱預測效能和模擬，並調查實際和預測效能之間的顯著差異。

* 當業務目標或市場狀況變更時，調整產品組合預算、目標、模型引數，以及包含的競標單位。

* 如需合格的舊版關鍵字層級產品組合，請視需要檢閱並調整競標限制。

* （選用）使用投資組合群組來檢視合併的績效資料。 群組只會影響報表，不會影響最佳化。 請參閱[管理投資組合群組](portfolio-group-manage.md)。

如需監視這些變更的步調、報告和指南，請參閱[監視和管理投資組合效能](portfolio-monitor-manage-performance.md)。

#### 視需要變更投資組合狀態 {#manage-status}

將投資組合狀態變更為暫停或繼續模型與最佳化，或是在不再需要非作用中的投資組合時將其刪除。

如需指示，請參閱&quot;[變更投資組合](portfolio-change-status.md)的狀態&quot;。 如需完整的狀態定義，請參閱[關於投資組合](portfolio-about.md#portfolio-status)。

#### 瞭解變更何時生效 {#execution-timing}

如需競標、競標調整及行銷活動預算執行時間的相關資訊，請參閱「[產品組合的自動競標週期](portfolio-automated-bid-cycles.md)」。

## 具有行銷活動與廣告群組最佳化之產品組合的考量事項 {#campaign-ad-group-optimization}

下列啟動和測試考量事項可補充具有行銷活動和廣告群組最佳化之產品組合的[初始設定和啟動](#initial-setup)和[持續管理](#ongoing-management)工作流程。 如需何時使用這些最佳化層級的指引，請參閱&quot;[關於產品組合](portfolio-about.md#when-to-use)&quot;。

### Launch考量事項 {#launch-considerations}

起初，請使用每日支出策略，其支出目標以最近的實際支出為基礎，而行銷活動預算乘數為1.5至2.0。 乘數不是硬性支出限制；如果市場波動或預算不靈活，請使用較低的值。 請參閱&quot;[關於投資組合](portfolio-about.md#campaign-budgets)&quot;，以瞭解行銷活動預算限制的計算方式。

在廣告網路中，針對指派給產品組合的行銷活動停用共用預算和共用競標策略。

啟用最佳化之前，請遵循&quot;[建立投資組合績效基準](portfolio-establish-baseline.md)&quot;。

### 測試最佳化 {#testing}

使用預先測試和後期測試比較，以區分競標策略變更和產品組合最佳化的影響。

#### [!DNL Google Ads] {#testing-google}

1. 測試將行銷活動競標策略從CPC變更為產品組合外部的智慧競標。

1. 比較產品組合外部的智慧型競標行銷活動與具有行銷活動或廣告群組層級最佳化之產品組合中的行銷活動。

>[!IMPORTANT]
>
>請勿使用測試和設定，讓控制與實驗行銷活動共用預算，或變更一個行銷活動的預算會變更兩個預算。 搜尋、Social和Commerce需要獨立管理行銷活動預算，以測試產品組合最佳化。

#### [!DNL Microsoft Advertising] {#testing-microsoft}

測試目標上傳時，比較行銷活動開始最佳化上傳目標量度前後的效能。 測量廣告網路中這些量度的ROI和轉換率變更。

避免季節性期間、大型預算變更，以及與測試無關的變更，如此一來，比較就會隔離使用上傳量度的效果。

如需目標上傳設定，請參閱[啟用將目標上傳至廣告網路](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)。

>[!MORELIKETHIS]
>
>* [關於投資組合](portfolio-about.md)
>* [建立投資組合](portfolio-create.md)
>* [建立投資組合績效的基準](portfolio-establish-baseline.md)
>* [編輯投資組合](portfolio-edit.md)
>* [變更投資組合的狀態](portfolio-change-status.md)
>* [監視和管理投資組合績效](portfolio-monitor-manage-performance.md)
>* 產品組合的[自動競標週期](portfolio-automated-bid-cycles.md)
