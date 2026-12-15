---
title: （新UI）變更投資組合的狀態
description: 瞭解如何變更投資組合的狀態，或刪除一或多個非作用中投資組合而不開啟投資組合設定。
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 0%
---
# （新UI）變更投資組合的狀態

*Beta功能*

您可以快速變更[投資組合的狀態](/help/search-social-commerce/manage/portfolios/portfolio-about.md#portfolio-status)，而無需開啟完整的投資組合設定。

若要停止收集相關行銷活動的成本/點選/曝光資料和收入資料，請刪除投資組合。 刪除產品組合後，將無法在「搜尋」、「社交」和「Commerce」中使用。

投資組合狀態的所有變更都會記錄到投資組合的變更歷史記錄中。

>[!NOTE]
>
>您可以使用[投資組合大量表單](portfolio-bulksheets.md)來變更多個投資組合的狀態。

## 從[!UICONTROL Portfolios]檢視最佳化、啟用或停用投資組合

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Manage]>[!UICONTROL Portfolios]**。

1. 將游標停留在投資組合列上，然後按一下[!UICONTROL Portfolio Status]旁的![編輯](/help/search-social-commerce/assets/edit.png "編輯")。

1. 變更狀態：

   * 若要啟用非使用中或最佳化的投資組合，請選取&#x200B;**[!UICONTROL Active]**。

   * 若要停用作用中或最佳化的投資組合，請選取&#x200B;**[!UICONTROL Inactive]**。

   * 若要最佳化（啟動）使用中的產品組合：

     1. Select **[!UICONTROL Optimized]**。

     1. 在確認訊息中，按一下&#x200B;**[!UICONTROL Update]**。

     1. 如果出現其他確認訊息，請按照提示套用變更。

     >[!NOTE]
     >
     >* 只有當產品組合已處於作用中狀態，且包含至少一個有效行銷活動，且包含至少一個有效廣告和關鍵字/刊登位置時，您才能將狀態變更為最佳化。
     >* 在將狀態變更為最佳化之前，您必須在廣告商的網頁中實作轉換追蹤標籤。 此外，最佳實務是[執行基準線分析](portfolio-establish-baseline.md)。
     >* 當您啟動新的產品組合時，請確定開始日期是今天或以後。
     >* 避免在最佳化後的第一個星期變更產品組合，即使效能不穩定。
     >* 搜尋、Social和Commerce開始最佳化產品組合後，請讓它管理所有未來的行銷活動預算和（適用時）競標變更（適用時）。 搜尋、社交和Commerce將會覆寫您在廣告網路內所做的任何變更。
     >* 您可以建立並張貼行銷活動大量表單，暫時對產品組合中任何最佳化的CPC行銷活動設定手動競標。 因公佈資料而導致的任何競標變更都適用於一天。 之後，搜尋、Social和Commerce會根據自身的最佳化策略繼續設定競標。

## 從[!UICONTROL Portfolios]檢視中刪除一或多個非作用中的投資組合

您只能刪除非作用中的投資組合。 如果投資組合已最佳化或啟用，您必須先將其狀態變更為非啟用，才能選擇刪除投資組合。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Manage]>[!UICONTROL Portfolios]**。

1. 執行下列任一項作業：

   * 若要刪除單一非作用中投資組合：

     1. 將游標停留在投資組合列上，然後按一下&#x200B;**[!UICONTROL ...]>[!UICONTROL Delete]**。

     1. 在確認訊息中，按一下&#x200B;**[!UICONTROL Confirm]**。

   * 若要刪除一或多個非作用中投資組合：

     1. Select您要刪除的每個非使用中投資組合旁的核取方塊。

     1. 在大量動作工具列中按一下![刪除](/help/search-social-commerce/assets/delete-new.png "刪除")。

     1. 在確認訊息中，按一下&#x200B;**[!UICONTROL Confirm]**。

>[!MORELIKETHIS]
>
>* [建立投資組合](portfolio-create.md)
>* [&#x200B; （新使用者介面）編輯投資組合](portfolio-edit.md)
>* [關於投資組合](portfolio-about.md)
