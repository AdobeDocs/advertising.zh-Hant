---
title: 實作離線轉換的[!DNL Microsoft Advertising]增強型轉換
description: 瞭解為離線轉換設定[!DNL Microsoft Advertising]增強型轉換的工作流程。
feature: Search Campaign Management, Conversions
exl-id: 44937db7-9e80-4a5d-85c7-5bd5febc3b96
TQID: 'https://experienceleague.adobe.com/GLFczqDqV8HE5hUZt8ORAlQMNy4OqQTtMdaHoYoN10U'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '281'
ht-degree: 0%
---
# 實作離線轉換的[!DNL Microsoft Advertising]增強型轉換

僅&#x200B;*[!DNL Microsoft Advertising]個帳戶*

[[!DNL Microsoft Advertising] 增強型轉換](https://help.ads.microsoft.com/#apex/ads/en/60178)可讓您使用第一方轉換資料，將使用者對應至離線轉換。 在無法使用點選ID的環境中使用增強型轉換，例如追蹤來自網站潛在客戶的電話或電子郵件銷售。

在「搜尋」、「社交」和「Commerce」中，您可以：

* [在[!UICONTROL Other Networks]標籤上的[!UICONTROL Goals] > [!UICONTROL Conversions]中，檢視您現有的離線轉換增強型轉換](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md)。

  搜尋、社交和Commerce會每天在廣告商時區的05:00同步您現有的增強型轉換。

* 上傳第一方離線轉換資料，以對應至您現有的增強型轉換目標。

* 在報表中納入增強的轉換作為量度，並在最佳化目標中納入加權量度。

若要使用此功能，請完成下列步驟。

1. 請依照[!DNL Microsoft Advertising]說明中有關「[增強型轉換](https://help.ads.microsoft.com/#apex/ads/en/60178)」的所有先決條件進行。

1. [在 [!DNL Microsoft Advertising]](https://help.ads.microsoft.com/#apex/ads/en/60178)內設定增強的轉換目標。

1. 視需要時常上傳第一方資料（包括雜湊電子郵件地址或電話號碼），以歸因於指定帳戶的轉換。 您可以在[搜尋、社交和Commerce](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)或[!DNL Microsoft Advertising]內完成此步驟。

   * 在「搜尋」、「社交」和「Commerce」中，您可以下載[!DNL Microsoft Excel]格式的範本、輸入轉換資料並將檔案儲存在本機，然後上傳編輯的檔案。

     所有上傳的資料已即時同步至[!DNL Microsoft Advertising]。

   * 如需在[!DNL Microsoft Advertising]內上傳資料的詳細資訊，請參閱[!DNL Microsoft Advertising]說明「2&rbrace;增強型轉換[&#128279;](https://help.ads.microsoft.com/#apex/ads/en/60178)」中的「設定離線轉換的增強型轉換」一節。

>[!MORELIKETHIS]
>
>* [上傳離線轉換資料以進行增強型轉換](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)
