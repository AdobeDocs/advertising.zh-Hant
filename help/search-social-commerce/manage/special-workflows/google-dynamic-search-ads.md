---
title: 實作[!DNL Google Ads]動態搜尋廣告
description: 瞭解設定[!DNL Google Ads]動態搜尋廣告的工作流程。
exl-id: 69e5069f-3f82-4ee3-841a-0c1292677223
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2HsYFUdcvlEr9-LZHMtgS07jZ5A0DOMEj-byGZlf6aE'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '599'
ht-degree: 0%
---
# 實作[!DNL Google Ads]動態搜尋廣告

*[!DNL Google Ads]只搜尋含有創意層級或關鍵字及創意層級追蹤的行銷活動*

動態搜尋廣告會使用您網站的內容（而非關鍵字）來決定何時顯示您的廣告。 您可以為廣告群組設定個別的動態搜尋目標，或選擇行銷活動層級設定，使用您的網站內容來鎖定您的廣告，藉此定義網站中內容用於鎖定動態搜尋廣告的頁面。

您可以個別設定動態搜尋廣告，也可以使用大量表單來設定。 下列指示包含建立個別實體的連結。

## 設定[!DNL Google Ads]動態搜尋廣告的步驟

1. [為動態搜尋廣告建立行銷活動](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create)：

   1. 在[!UICONTROL Budget Options]標籤上，一開始會將行銷活動預算設定為您每日搜尋行銷活動支出的10%。

      您可以在廣告證實其價值後增加預算。

   1. （若您希望[!DNL Google Ads]根據您網站的內容顯示您的動態搜尋廣告）請在[!UICONTROL DSA Options]索引標籤上指定&#x200B;**[!UICONTROL Website Domain]**&#x200B;的根網域以及&#x200B;**[!UICONTROL DSA Language]**&#x200B;的網域語言。

      >[!NOTE]
      >
      >您的網域必須由[!DNL Google Ads]有機搜尋索引編制索引，才能定位。 此外，如果網域包含多種語言的頁面，而您想要鎖定所有頁面，請針對每種語言建立個別的行銷活動。

      如果您未使用網站網域來鎖定您的廣告，請為每個廣告群組建立動態搜尋目標（請參閱步驟4）。 您可以個別建立目標[&#128279;](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create)1&rbrace;或使用[Bulksheets](/help/search-social-commerce/set-up/bulksheets/about.md)。

   1. 在[!UICONTROL Basic Settings]標籤上，將&#x200B;**[!UICONTROL Campaign Type]**&#x200B;設定為&#x200B;**[!UICONTROL Search Network Only]** （不是顯示網路）。

   1. （選用）在[!UICONTROL Additional Campaign Information]索引標籤的&#x200B;**[!UICONTROL Negative Keywords]**&#x200B;中排除關鍵字。

   1. （選擇性）在[!UICONTROL URL Options]標籤上設定行銷活動層級&#x200B;**[!UICONTROL Tracking Template]**，這會覆寫帳戶層級追蹤範本，但可以在較低層級覆寫。

      （沒有伺服器端追蹤且使用Adobe Analytics的廣告商）若要將來自搜尋、社交和Commerce之資料摘要的追蹤加入[!DNL Analytics]，請將AMO ID追蹤程式碼新增至帳戶層級[!UICONTROL Landing Page Suffix]，這會將該程式碼附加至最終URL。 較低層級的尾碼會覆寫帳戶層級的尾碼，因此請將AMO ID納入任何覆寫尾碼中。 檢視 [!DNL Analytics]&#x200B;[&#128279;](/help/integrations/analytics/ids.md)使用的Adobe Advertising ID。

1. [在行銷活動中建立廣告群組](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create)，包括以下步驟：

   1. 在[!UICONTROL Ad Group Details]索引標籤上，將&#x200B;**[!UICONTROL Ad Group Type]**&#x200B;設定為&#x200B;**[!UICONTROL Search Dynamic]**。

   1. 在[!UICONTROL Budget Options]標籤上，設定所有廣告的預設&#x200B;**[!UICONTROL Bid]**。

      您可以覆寫個別動態搜尋目標的預設競標（如果設定）。

   1. （選用）在[!UICONTROL URL Options]索引標籤上設定廣告群組層級&#x200B;**[!UICONTROL Tracking Template]**，這會覆寫較高層級的任何追蹤範本，但可以在廣告層級覆寫。

1. [在廣告群組中建立每個動態搜尋廣告](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create)。

   在[!UICONTROL Basic Settings]中Select網路、帳戶、行銷活動、廣告群組和廣告型別，然後指定[展開的動態搜尋廣告設定](/help/search-social-commerce/manage/ads/ad-settings-google-dsa.md)。

   [!DNL Google Ads]會動態產生每個廣告的標題、顯示URL和登陸頁面URL。 您可以選擇將重新導向與追蹤新增至[!UICONTROL Tracking URL]中的廣告層級&#x200B;**[!UICONTROL Tracking Template]**，以覆寫較高層級的追蹤範本。

1. （當您在行銷活動設定的[!UICONTROL DSA Options]索引標籤上不包含根網域和網域的語言時，此為必要專案；否則為選用專案） [為廣告群組建立動態搜尋目標](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create)。 您可以選擇使用目標層級競標來覆寫廣告群組層級競標。

   目標會定義廣告網路是使用您網站中的所有頁面還是頁面子集來鎖定您的動態搜尋廣告。 若要最佳追蹤效能，請為每個動態搜尋目標設定一個廣告群組的行銷活動，並包含以所有條件為目標的廣告群組。

1. 必要時，[編輯行銷活動設定](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit)以調整行銷活動預算，並透過從行銷活動中排除其他關鍵字來調整流量。
