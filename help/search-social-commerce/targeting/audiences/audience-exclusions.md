---
title: 管理[!DNL Google Ads]和[!DNL Microsoft Advertising]的對象排除
description: 瞭解Google Ads和Microsoft Advertising對象排除，包括如何刪除Google Ads排除。
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: cab5e6126ed2f5a2a5a5e2c67a56f54f98363129
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 0%
---
# 管理[!DNL Google Ads]和[!DNL Microsoft Advertising]的對象排除

僅&#x200B;*[!DNL Google Ads]和[!DNL Microsoft Advertising]帳戶*

>[!NOTE]
>
>此頁面上的程式不適用於[!DNL ChatGPT Ads]。 若要從[!DNL ChatGPT Ads]行銷活動中排除自訂對象，請在[行銷活動設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)的「[!UICONTROL Exclude audience]」設定中選取它們，而非[!UICONTROL Exclusions]檢視。

對象排除可防止行銷活動或廣告群組中的廣告向特定[對象](audience-manage.md)中的使用者顯示。

您無法在此檢視中編輯現有的對象排除。

對於[!DNL Google Ads]帳戶，您可以排除任何對象型別。 對於[!DNL Microsoft Advertising]帳戶，您只能排除動態再行銷對象。

>[!NOTE]
>
>排除專案一律會覆寫[對象目標](audience-targets-manage.md)。

## 關於[!UICONTROL Exclusions]檢視 {#audience-exclusions-view-about}

「[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Exclusions]」檢視會在所選廣告商的篩選檢視中列出對象排除。

檢視資料需要[!UICONTROL View Audiences]許可權。 建立排除專案、選取資料列以及刪除支援的排除專案需要[!UICONTROL Edit Audience Exclusions]許可權。

### 可用動作

* [設定對象排除](#audience-exclusions-create)

* [刪除對象排除專案](#audience-exclusions-delete)

* [將選取列中的所有資料複製到剪貼簿](#copy-to-clipboard)

## 設定對象排除 {#audience-exclusions-create}

建立排除專案需要[!UICONTROL Edit Audience Exclusions]許可權。

1. 在主功能表中，按一下「**[!UICONTROL Targeting]>[!UICONTROL Audiences]**」，然後按一下「**[!UICONTROL Exclusions]**」標籤。

1. 按一下&#x200B;**[!UICONTROL Create Exclusion]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，選取廣告網路和帳戶。

1. 來自帳戶的一或多個受眾的Select。 您可以搜尋清單。

   [!DNL Google Ads]個客戶比對對象僅適用於搜尋和購物行銷活動。

1. Select至少要排除一個對象的促銷活動或廣告群組：

   * 若要選取行銷活動，請在&#x200B;**[!UICONTROL Campaigns]**&#x200B;欄中按一下行銷活動旁的選擇圓形。

   * 若要選取個別廣告群組，請按一下行銷活動旁的箭頭以顯示&#x200B;**[!UICONTROL Adgroups]**&#x200B;欄，然後按一下每個適用廣告群組旁的選取圓形。

   * 若要尋找特定促銷活動或廣告群組，請按一下適用欄標題中的篩選圖示，然後輸入搜尋文字。

   您的選取專案會顯示在&#x200B;**[!UICONTROL Selection]**&#x200B;區域的&#x200B;**[!UICONTROL Excluded]**&#x200B;下。 您可以獨立選取行銷活動及其廣告群組。

1. 按一下&#x200B;**[!UICONTROL Review and Save]**。

1. 檢閱選取專案。 若要進行變更，請按一下適用區段中的&#x200B;**[!UICONTROL Edit]**。

1. 按一下&#x200B;**[!UICONTROL Create]**。

## 刪除對象排除專案 {#audience-exclusions-delete}

僅&#x200B;*[!DNL Google Ads]個排除專案*

您可以刪除一或多個[!DNL Google Ads]對象排除。 此檢視中不支援刪除[!DNL Microsoft Advertising]排除專案。

1. 在主功能表中，按一下「**[!UICONTROL Targeting]>[!UICONTROL Audiences]**」，然後按一下「**[!UICONTROL Exclusions]**」標籤。

1. （選用）篩選清單以包含特定對象排除專案。

1. Select每個[!DNL Google Ads]要刪除的排除專案旁的核取方塊。 請勿在選取範圍中包含其他廣告網路的排除專案。

   如需選取多列的秘訣，請參閱&quot;[Select多列](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;。

1. 在大量動作工具列中按一下&#x200B;**[!UICONTROL Delete]**。

1. 在確認訊息中，按一下&#x200B;**[!UICONTROL Confirm]**。

## 將選取列中的所有資料複製到剪貼簿 {#copy-to-clipboard}

根據已套用的篩選條件和在檢視中可見的欄，複製所選列中的可見資訊。 資訊會儲存為定位點分隔值(TSV)。

1. Select勾選您要複製其資料的每一列旁的核取方塊。

1. 在大量動作工具列中按一下&#x200B;**[!UICONTROL Copy]**。

>[!MORELIKETHIS]
>
>* [管理對象](audience-manage.md)
>* [管理 [!DNL Google Ads] 和 [!DNL Microsoft Advertising]](audience-targets-manage.md)的對象目標
