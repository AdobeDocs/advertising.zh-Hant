---
title: 建立[!DNL ChatGPT Ads]轉換事件
description: 瞭解如何建立[!DNL ChatGPT Ads]帳戶的轉換事件，並將其與行銷活動建立關聯。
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
source-wordcount: '314'
ht-degree: 0%
---
# 建立[!DNL ChatGPT Ads]轉換事件

[!DNL ChatGPT]中的&#x200B;*廣告是[!DNL OpenAI]*&#x200B;的試行功能

轉換事件會定義您要測量的動作，例如購買或註冊。 為[!DNL ChatGPT Ads]帳戶建立事件，然後將其與行銷活動建立關聯。

開始之前，[建立並實作帳戶的畫素](conversion-pixel-chatgpt-create.md)。 建立轉換事件需要編輯轉換的許可權。

## 建立轉換事件

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Goals]>[!UICONTROL Conversions]**。

1. 按一下「**[!UICONTROL ChatGPT Ads]**」標籤。

1. 從&#x200B;**[!UICONTROL ChatGPT ad account]**&#x200B;清單中選取帳戶。

1. 按一下&#x200B;**[!UICONTROL Conversion Events]**，然後按一下右上方的&#x200B;**[!UICONTROL Create conversion event]**。

1. 指定[轉換事件設定](#conversion-event-settings)。

1. 按一下&#x200B;**[!UICONTROL Create event]**。

在「搜尋」、「社交」和「Commerce」中建立事件時，不會在網站上實作該事件。 依照[!DNL OpenAI] [轉換測量指示](https://help.openai.com/en/articles/20001409-conversion-measurement)操作，從您的網站傳送對應的事件。

## 轉換事件設定 {#conversion-event-settings}

**[!UICONTROL Conversion name]：**&#x200B;含有1-30個字元的名稱。 該名稱會出現在報告和行銷活動設定中。

**[!UICONTROL Data source]：**&#x200B;傳送事件的畫素。 Select是帳戶的現有畫素。 如果沒有可用的畫素，請[先建立畫素](conversion-pixel-chatgpt-create.md)。

**[!UICONTROL Base event]：**&#x200B;要追蹤的動作，例如&#x200B;*[!UICONTROL Order created]*&#x200B;或&#x200B;*[!UICONTROL Registration completed]*。

若要指定自訂事件，請選取&#x200B;*[!UICONTROL Enter custom event]*&#x200B;並輸入事件名稱。 使用1-64個小寫字母、數字、底線或連字型大小。 名稱不得為內建事件名稱，且必須符合從您的網站傳送的自訂事件。

**[!UICONTROL Attribution window]：**&#x200B;用來將轉換歸因於廣告互動的期間： *[!UICONTROL 7 days]*、*[!UICONTROL 14 days]*&#x200B;或&#x200B;*[!UICONTROL 30 days]*。 預設值為&#x200B;*[!UICONTROL 30 days]*。

## 將事件與行銷活動建立關聯

當您[建立或編輯行銷活動](/help/search-social-commerce/manage/campaigns/campaign-manage.md)時，請在&#x200B;**[!UICONTROL Campaign Details]**&#x200B;索引標籤上的&#x200B;**[!UICONTROL Conversion events]**&#x200B;中選取事件。

* 對於目標為&#x200B;*[!UICONTROL Conversions]*&#x200B;的新行銷活動，請只選取一個事件。 儲存行銷活動後，就無法變更事件。

* 對於目標&#x200B;*[!UICONTROL Clicks]*&#x200B;或&#x200B;*[!UICONTROL Reach]*&#x200B;的行銷活動，您可以選擇選取多個事件。

若要檢視轉換效能，請[將轉換量度新增至行銷活動檢視](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md)。

>[!MORELIKETHIS]
>
>* [建立 [!DNL ChatGPT Ads] 畫素](conversion-pixel-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] 行銷活動設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
