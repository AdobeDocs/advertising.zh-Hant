---
title: 關於DSP中的[!DNL ChatGPT Ads]
description: 瞭解DSP中的ChatGPT廣告，包括資格、入門、Adobe Analytics追蹤、計費和促銷活動管理。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 0%
---
# 關於DSP中的[!DNL ChatGPT Ads]

*Beta功能*

透過[!DNL Adobe] DSP與[!DNL OpenAI Ads]的整合，您可以執行[!DNL ChatGPT Ads]個聊天卡廣告，這些廣告會顯示在[!DNL ChatGPT]個交談中。 針對此功能，DSP會建立對話式廣告帳戶，並代表貴組織購買媒體。 您將無法從ads.openai.com存取廣告帳戶。 使用此功能來測試AI媒體，而不與[!DNL ChatGPT Ads]建立直接關係。

您將與結構不同的一般DSP行銷活動分開管理[!DNL ChatGPT Ads]對話式廣告帳戶，包括其行銷活動、廣告群組和廣告。 您還將與您的DSP行銷活動分開[檢視 [!DNL ChatGPT Ads] 行銷活動、廣告群組和廣告](campaign-manage.md#campaign-views-about)的績效資料。

在[!UICONTROL Conversational Ads]內，您也可以[建立追蹤畫素](conversion-pixel-create.md)和[轉換事件](conversion-event-create.md)、[管理自訂對象](audience-manage.md)以及[檢視您帳戶的變更記錄](change-history-view.md)。

## 適用性 {#eligibility}

下列專案決定此功能的適用性：

* **現有[!DNL Search, Social, & Commerce]客戶：**&#x200B;如果您的廣告商已使用[!DNL Search, Social, & Commerce]，請在「搜尋」、「社交」和「Commerce」[&#128279;](/help/search-social-commerce/manage/campaigns/campaign-manage.md)中建立及管理其 [!DNL ChatGPT Ads] 行銷活動，而非DSP。

* **受限制的產業：**&#x200B;所有類別的廣告商都可以建立對話式廣告帳戶。 受限制的類別（例如金融服務和醫療保健）需要額外的[!DNL OpenAI]檢閱，且需逐案核准。 帳戶建立無法保證廣告傳遞。

如果選取的廣告商不合格，則[!UICONTROL Accounts]和[!UICONTROL Campaigns]標籤會指出原因。 您仍然可以使用廣告商選擇器切換到不同的廣告商。

若要使用此功能，請聯絡您的[!DNL Adobe]帳戶團隊以開始入門流程。

## [!DNL ChatGPT Ads]的[!DNL Adobe Analytics]追蹤 {#analytics-tracking}

透過[!DNL Adobe Analytics for Advertising]整合，您可以在[!DNL Analytics]中測量與您的[!DNL ChatGPT Ads]行銷活動相關聯的網站活動。 DSP傳送下列資訊至[!DNL Analytics]：您的彙總促銷活動量度（曝光數、點按數和媒體支出）和點按層級追蹤器（包括唯一識別碼[ef_id]和廣告層級識別碼[廣告ID、廣告群組ID、促銷活動ID和廣告帳戶ID]）。

請要求您的[!DNL Adobe]帳戶團隊確認廣告商的整合已設定為接收[!DNL ChatGPT Ads]資料。 若要追蹤及報告行銷活動資料，您將為每個[!DNL ChatGPT Ads]帳戶指定[!DNL Analytics]報表套裝，而不使用已針對廣告商的[!DNL Analytics]整合指定的報表套裝。

當您建立或編輯帳戶時，請啟用追蹤並在[帳戶設定](account-manage.md#account-settings)中指定報表套裝。 您也可以在[行銷活動設定](campaign-manage.md#campaign-settings)中啟用或停用個別行銷活動的追蹤。

此設定與建立[!DNL OpenAI] [追蹤畫素](conversion-pixel-create.md)和[轉換事件](conversion-event-create.md)不同。

## 帳單 {#billing}

您使用DSP帳戶的計費貨幣和計費時區（不論 [!DNL ChatGPT Ads] 帳戶[&#128279;](account-manage.md#account-settings)使用的貨幣和時區為何），在月底您的其他發票上已針對[!DNL ChatGPT Ads]使用情況計費。 如有帳單問題，請連絡您的[!DNL Adobe]帳戶團隊。

>[!MORELIKETHIS]
>
>* [管理 [!DNL ChatGPT Ads] 對話式廣告帳戶](account-manage.md)
>* [管理 [!DNL ChatGPT Ads] 對話式廣告行銷活動、廣告群組和廣告](campaign-manage.md)
