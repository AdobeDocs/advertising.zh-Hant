---
title: 建立[!DNL ChatGPT Ads]的轉換事件
description: 瞭解如何建立畫素型轉換事件，以追蹤或最佳化ChatGPT廣告行銷活動。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '198'
ht-degree: 0%
---
# 建立[!DNL ChatGPT Ads]的轉換事件

*Beta功能*

轉換事件會定義網站動作，以測量您的[!DNL ChatGPT Ads]行銷活動。 當您設定[行銷活動](campaign-manage.md#campaign-settings)時，可以選取轉換事件，以定義哪些網站動作會計為行銷活動的轉換。

建立事件之前，請[為相同的對話式廣告帳戶建立追蹤畫素](conversion-pixel-create.md)，以做為轉換活動的來源。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子功能表中，按一下&#x200B;**[!UICONTROL Conversions]**。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 按一下「**[!UICONTROL Conversion Events]**」標籤。

1. 按一下&#x200B;**[!UICONTROL Create event]**。

1. 指定事件設定：

   * **[!UICONTROL Conversion name]：**&#x200B;輸入1-30個字元的名稱。 此名稱會出現在報告和行銷活動設定中。

   * **[!UICONTROL Data source]：**&#x200B;傳送事件的畫素Select。

   * **[!UICONTROL Base event]：** Select要追蹤的動作，例如&#x200B;*已建立訂單*&#x200B;或已建立潛在客戶&#x200B;**。 若要指定自訂動作，請選取&#x200B;**&#x200B;[!UICONTROL Enter custom event]&#x200B;**，然後輸入&#x200B;**&#x200B;[!UICONTROL Custom event name]**。 使用1-64個小寫字母、數字、底線(`_`)或連字型大小(`-`)。 自訂事件名稱不可為內建事件名稱或`custom`。

   * **[!UICONTROL Attribution window]：** Select *7天*、*14天*&#x200B;或&#x200B;*30天* （預設值）。

1. 按一下&#x200B;**[!UICONTROL Create event]**。

>[!MORELIKETHIS]
>
>* 在DSP[&#128279;](about.md)中關於 [!DNL ChatGPT Ads] 
>* [建立追蹤畫素](conversion-pixel-create.md)
>* [管理對話式廣告行銷活動](campaign-manage.md)
