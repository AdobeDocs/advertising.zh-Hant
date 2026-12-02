---
title: 建立[!DNL ChatGPT Ads]畫素
description: 瞭解如何為[!DNL ChatGPT Ads]帳戶建立畫素並複製其安裝程式碼。
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '230'
ht-degree: 0%
---
# 建立[!DNL ChatGPT Ads]畫素

[!DNL ChatGPT]中的&#x200B;*廣告是[!DNL OpenAI]*&#x200B;的試行功能

[!DNL ChatGPT Ads]畫素會測量[!DNL ChatGPT Ads]帳戶的網站活動。 建立並實作畫素之後，您可以將其用作[轉換事件](conversion-event-chatgpt-create.md)的資料來源。 系統會為選取的廣告商儲存每個畫素，且無法在廣告商之間共用。

開始之前，[將您的廣告帳戶](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account)連結至Search、Social和Commerce。 建立畫素需要編輯轉換的許可權。

如需轉換測量如何在[!DNL ChatGPT Ads]中運作以及如何改善測量品質的詳細資訊，請參閱轉換測量[&#128279;](https://help.openai.com/en/articles/20001409-conversion-measurement)的[!DNL ChatGPT Ads] 檔案。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Goals]>[!UICONTROL Conversions]**。

1. 按一下「**[!UICONTROL ChatGPT Ads]**」標籤。

1. 從&#x200B;**[!UICONTROL ChatGPT ad account]**&#x200B;清單中選取帳戶。

1. 按一下&#x200B;**[!UICONTROL Pixel]**，然後按一下右上方的&#x200B;**[!UICONTROL Create pixel]**。

1. 輸入包含3到30個字元的&#x200B;**[!UICONTROL Pixel name]**。

1. 按一下&#x200B;**[!UICONTROL Create pixel]**。

1. 在&#x200B;**[!UICONTROL Copy Pixel Code]**&#x200B;對話方塊中，按一下代碼旁的![複製畫素代碼](/help/search-social-commerce/assets/clone-new.png "複製畫素代碼&#x200B;")**[!UICONTROL Copy pixel code]**。

   若要單獨複製&#x200B;**[!UICONTROL Pixel ID]**，請按一下該ID旁的![複製畫素ID](/help/search-social-commerce/assets/clone-new.png "複製畫素ID ")**[!UICONTROL Copy pixel ID]**。

1. 將複製的程式碼新增至您要測量活動和轉換的網站每個頁面。 依照[!DNL OpenAI] [轉換測量指示](https://help.openai.com/en/articles/20001409-conversion-measurement)實作您要追蹤的畫素和事件。

接著，[建立使用畫素作為其資料來源的轉換事件](conversion-event-chatgpt-create.md)。

>[!MORELIKETHIS]
>
>* [建立 [!DNL ChatGPT Ads] 轉換事件](conversion-event-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] 行銷活動設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
