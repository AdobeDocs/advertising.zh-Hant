---
title: '[!DNL ChatGPT Ads]行銷活動設定'
description: 參考[!DNL ChatGPT Ads]行銷活動的設定。
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '543'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]行銷活動設定

[!DNL ChatGPT]中的&#x200B;*廣告是[!DNL OpenAI]*&#x200B;的試行功能

## [!UICONTROL Basic Settings]索引標籤

*僅限新行銷活動*

**[!UICONTROL Network]：**&#x200B;廣告網路。

**[!UICONTROL Account]：**&#x200B;廣告網路帳戶。

**[!UICONTROL Campaign Type]：**&#x200B;放置廣告的位置：唯一選項是[!DNL ChatGPT]中顯示廣告的&#x200B;*[!UICONTROL Standard]*。

## [!UICONTROL Campaign Details]索引標籤

**[!UICONTROL Campaign Name]：**&#x200B;帳戶中唯一的促銷活動名稱。

**[!UICONTROL Status]：**&#x200B;行銷活動的顯示狀態： *作用中*&#x200B;或&#x200B;*已暫停*。 新廣告行銷活動的預設值為&#x200B;*作用中*。

**[!UICONTROL Objective]：**&#x200B;行銷活動目標： *[!UICONTROL Reach]*、*[!UICONTROL Clicks]*&#x200B;或&#x200B;*[!UICONTROL Conversions]*。 目標決定可用的[廣告群組競標選項](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md)：點選支援目標CPC競標，轉換支援目標CPA競標。 Target CPC和Target CPA競標不適用於觸及行銷活動。 儲存行銷活動後，您無法變更目標。

**[!UICONTROL Billing Event]：** （具有目標[!UICONTROL Conversions]的行銷活動）是根據&#x200B;*[!UICONTROL Impressions (CPM)]*&#x200B;還是&#x200B;*[!UICONTROL Clicks (CPC)]*&#x200B;向您收費。 新行銷活動的預設值為&#x200B;*[!UICONTROL Impressions (CPM)]*。 目標會決定促銷活動的最佳化用途；帳單事件會決定您的收費方式。

**[!UICONTROL Conversion events]：**&#x200B;要與行銷活動建立關聯的帳戶現有轉換事件：

* 對於目標為&#x200B;*[!UICONTROL Conversions]*&#x200B;的新行銷活動，請只選取一個事件。 儲存行銷活動後，就無法變更事件。

* 對於目標&#x200B;*[!UICONTROL Clicks]*&#x200B;或&#x200B;*[!UICONTROL Reach]*&#x200B;的行銷活動，您可以選擇選取多個事件。

您可以從[!UICONTROL Goals] > [!UICONTROL Conversions] > [!UICONTROL ChatGPT Ads] [建立轉換事件](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)。 若要檢視績效，請[將轉換量度新增至行銷活動檢視](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md)。

**[!UICONTROL Location Targets]：**&#x200B;支援的使用者地理位置，可包含為目標或從行銷活動中排除。 依預設，會鎖定所有支援的位置。

* 若要鎖定所有位置，請勿選取任何位置。

* 若要包含位置及其子位置，請按一下鄰接的圓圈。

* 若要排除位置及其子位置，請按兩次鄰接的圓。

* 若要將位置展開至其子元件（例如地區、地區或城市），請按一下位置名稱。

* 若要搜尋位置，請在輸入欄位中輸入或貼上位置的前三個字元。

**[!UICONTROL Platform Targets]：** （選擇性）廣告可以執行的裝置平台： *[!UICONTROL Android app]*、*[!UICONTROL Android web]*、*[!UICONTROL Desktop web]*、*[!UICONTROL iOS app]*&#x200B;以及&#x200B;*[!UICONTROL iOS web]*。 依預設，會選取所有平台。 若要縮小目標範圍，請移除您不想要鎖定的平台。 您必須至少鎖定一個平台。

**[!UICONTROL Landing Page Suffix]：** （選用）任何要附加至登陸頁面URL結尾以追蹤資訊的引數。 範例： `param1=value1&param2=value2`。

**[!UICONTROL Include audience]：** （選用）使用者有資格在行銷活動中看到廣告的帳戶的現有[自訂對象](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create)。 只有已就緒且至少有25,000名相符使用者的對象才可供選取。 對象人數會顯示為範圍，而非確切計數。

**[!UICONTROL Exclude audience]：** （選用）其使用者不應在行銷活動中看到廣告的帳戶的現有[自訂對象](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create)。 只有準備就緒的對象才可供選取。 可以排除相符使用者少於25,000人的就緒受眾，即使他們不能包括在內。

仍在處理、沒有相符的使用者或處理失敗的對象無法用於包含或排除。

**[!UICONTROL Budget type]：**&#x200B;行銷活動預算的型別： *[!UICONTROL Daily budget]*&#x200B;或&#x200B;*[!UICONTROL Campaign total budget]*。 儲存行銷活動後，您無法變更預算型別。

**[!UICONTROL Budget]：**&#x200B;指定預算型別的預算（以帳戶的幣別表示）。 每日預算的最小值為25，行銷活動總預算的最小值為100。

<!-- **[!UICONTROL Start Date]:** -->

{{$include /help/_includes/start-date.md}}

<!-- **[!UICONTROL End Date]:** -->

{{$include /help/_includes/end-date.md}}

## [!UICONTROL Campaign Tracking]索引標籤

**[!UICONTROL Enable Tracking]：**&#x200B;是否啟用促銷活動[!UICONTROL Search, Social, & Commerce Tracking]的登陸頁面尾碼型追蹤。 新行銷活動最初使用帳戶的追蹤設定。 您可以變更個別行銷活動的設定。

若要將行銷活動資料傳送至[!DNL Adobe Analytics]，請在帳戶設定[&#128279;](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#adobe-analytics)的[!UICONTROL Set up Adobe Analytics]索引標籤上選取報表套裝。

>[!MORELIKETHIS]
>
>* [管理行銷活動](campaign-manage.md)
>* [建立 [!DNL ChatGPT Ads] 畫素](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)
>* [建立 [!DNL ChatGPT Ads] 轉換事件](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)
