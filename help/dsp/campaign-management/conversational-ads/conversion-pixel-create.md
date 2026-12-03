---
title: 建立[!DNL ChatGPT Ads]的追蹤畫素
description: 瞭解如何建立追蹤畫素並複製其程式碼，以測量ChatGPT廣告的網站活動。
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
source-wordcount: '195'
ht-degree: 0%
---
# 建立[!DNL ChatGPT Ads]的追蹤畫素

*Beta功能*

建立追蹤畫素以將網站活動傳送至[!DNL ChatGPT Ads]。 畫素屬於一個[對話式廣告帳戶](account-manage.md)，無法跨帳戶共用。 建立畫素之後，[建立使用畫素](conversion-event-create.md)的轉換事件。 每個行銷活動都可以指定轉換事件，以便針對或追蹤進行最佳化。

這些追蹤畫素與DSP的[!UICONTROL Settings] > [!UICONTROL Conversions]檢視中的轉換量度分開管理。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子功能表中，按一下&#x200B;**[!UICONTROL Conversions]**。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 按一下「**[!UICONTROL Pixels]**」標籤。

1. 按一下&#x200B;**[!UICONTROL Create pixel]**。

1. 輸入3到30個字元的&#x200B;**[!UICONTROL Pixel name]**。

1. 按一下&#x200B;**[!UICONTROL Create pixel]**。

1. 在&#x200B;**[!UICONTROL Copy pixel code]**&#x200B;對話方塊中，按一下&#x200B;**[!UICONTROL Copy pixel code]**&#x200B;以復製程式碼。

   您也可以按一下&#x200B;**[!UICONTROL Copy pixel ID]**&#x200B;個別複製ID。

1. 按一下&#x200B;**[!UICONTROL Done]**。

1. 將畫素程式碼新增至您要測量活動的網站每個頁面。

如需有關實作畫素和傳送事件的資訊，請參閱[!DNL OpenAI] [轉換測量檔案](https://help.openai.com/en/articles/20001409-conversion-measurement){target="_blank"}。

接下來，[建立使用畫素](conversion-event-create.md)的轉換事件。

>[!MORELIKETHIS]
>
>* 在DSP[&#128279;](about.md)中關於 [!DNL ChatGPT Ads] 
>* [建立轉換事件](conversion-event-create.md)
>* [管理對話式廣告行銷活動](campaign-manage.md)
