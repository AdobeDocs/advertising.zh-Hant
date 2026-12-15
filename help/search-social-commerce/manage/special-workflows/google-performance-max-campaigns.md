---
title: 實施[!DNL Google Ads]個最高成效行銷活動
description: 瞭解設定[!DNL Google Ads]最高成效行銷活動的工作流程。
exl-id: 4208774c-e4dd-499d-987e-933fe073c04f
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2vNnyo0W66ZuIZ3cY1nlSYWTjEPOiNXkc-ppbuxNMnI'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: e8b0ea68e69738457b4cd7b7384209ff92216736
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# 實施[!DNL Google Ads]個最高成效行銷活動

在[!DNL Google Ads]個最高成效行銷活動中，您未設定廣告群組、廣告或關鍵字。 反之，在行銷活動設定中，您需指定一或多個資產群組，包括標題、說明、以及上傳的影像、標誌和[!DNL YouTube videos]。 [!DNL Google Ads]會自動結合資產，以根據頻道（例如[!DNL YouTube]、[!DNL Gmail]或[!DNL Search]）提供廣告。

您現在可以在[!UICONTROL Manage] > [!UICONTROL Campaigns]檢視中，檢視現有的最高成效行銷活動，以表格和趨勢圖表格式呈現成效資料。 行銷活動層級的成效資料也可在報告和Adobe Analytics中使用（適用於具有[Analytics整合](/help/integrations/analytics/overview.md)的廣告商）。 資產群組效能資料可在「[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)」中使用。 若要在[!DNL Analytics]中檢視最高成效行銷活動的績效資料，行銷活動必須使用[升級的AMO ID追蹤代碼](https://experienceleague.adobe.com/zh-hant/docs/analytics/components/dimensions/amo-id#dimension-items) （追蹤行銷活動ID和廣告群組ID）。

>[!NOTE]
>
>* 您可以上傳影像和標誌，或從[!UICONTROL Asset Library]中選取。 不支援[!DNL Google Merchant Center]產品摘要的連結。
>* 只有必要的設定可供使用。 如需選擇性設定，請登入[!DNL Google Ads]編輯器。
>* 不支援列出群組。 若要管理和檢視清單群組的資料，請登入[!DNL Google Ads]編輯器。

## 設定[!DNL Google Ads]最高成效行銷活動的步驟

您可以從[!UICONTROL Manage] > [!UICONTROL Campaigns]檢視個別設定最高成效行銷活動。

1. [在[!UICONTROL Basic Settings]索引標籤上建立&#x200B;**[!UICONTROL Campaign Type]**&#x200B;設為&#x200B;**[!UICONTROL Performance Max]**&#x200B;的行銷活動](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create)。

   在[!UICONTROL Campaign Details]、[!UICONTROL Budget Options]、[!UICONTROL Campaign Targeting]和[!UICONTROL URL Options]索引標籤上指定設定。 在[!UICONTROL Additional Campaign Information]索引標籤上，選擇性地輸入&#x200B;**[!UICONTROL Negative Keywords]**、輸入&#x200B;**[!UICONTROL Negative Websites]**&#x200B;和/或覆寫&#x200B;**[!UICONTROL Campaign Tracking]**&#x200B;選項。

1. 在行銷活動設定的[!UICONTROL Asset Groups]區段中，建立資產群組並指定行銷活動的資產：

   1. 指定第一個資產群組的設定，包括影像、標誌和選用的[!DNL YouTube]影片。 您可以上傳影像和標誌，或是從[!UICONTROL Asset Library]中選取；視訊可以輸入URL或從[!UICONTROL Asset Library]中選取視訊。

      請參閱資產群組設定[&#128279;](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md)的說明，瞭解需求和規格。

   1. 視需要新增其他資產群組。

1. 按一下&#x200B;**[!UICONTROL Review and Save]**，檢閱設定，然後按一下&#x200B;**[!UICONTROL Create]**。

1. （選用）將行銷活動新增至混合專案組合以進行最佳化。

## 最佳實務

* 圍繞共同主題組織每個資產群組，例如產品類別或服務型別。 您可以組合相同群組中的資產以建立廣告，因此請確定它們一起運作。 提供各種高品質文字、影像和視訊資產，以支援更多廣告格式和詳細目錄。 請參閱[!DNL Google Ads]說明&quot;[資產群組如何運作](https://support.google.com/google-ads/answer/10724748?hl=en)&quot;。

* 執行新的行銷活動至少六週，讓[!DNL Google Ads]個機器學習時間來收集資料並最佳化效能，然後再評估結果。 避免在最初的學習期間經常變更預算、競標策略或行銷活動狀態。 請參閱[!DNL Google Ads]說明&quot;[所有企業型別效能最高行銷活動的最佳化秘訣](https://support.google.com/google-ads/answer/11385582?hl=en)&quot;。

## 與搜尋行銷活動的互動

最高成效行銷活動可補充以關鍵字為基礎的搜尋行銷活動。 [!DNL Google Ads]會決定當相同帳戶中的多個行銷活動可以比對搜尋時，要提供哪個合格的廣告：

* 與搜尋字詞相同的合格完全相符關鍵字的優先順序高於最高成效行銷活動。 這並非每個相符型別的搜尋關鍵字的概括性偏好設定。

* 相同的短語和廣泛的相符關鍵字以及效能最大搜尋主題具有下一層級的優先順序。 對於與搜尋字詞不相同的候選者，[!DNL Google Ads]會考量相關性。 當候選者具有相同優先順序時，具有最高廣告排名的廣告會優先處理。

* 針對同時符合[!DNL AI Max]個搜尋字詞相符和最高績效的搜尋，[!DNL Google Ads]會使用廣告排名來選取所提供的廣告。

這些偏好設定視資格而定。 預算限制、目標定位、低搜尋量或不核准的廣告或登陸頁面，可能會妨礙搜尋促銷活動提供服務。 偏好設定也不適用於購物廣告格式。

如需詳細資訊和例外，請參閱[!DNL Google Ads]說明「[關於Google Ads帳戶內的廣告群組和資產群組優先順序](https://support.google.com/google-ads/answer/2756257?hl=en)」和「[有關Search促銷活動AI Max的常見問題集](https://support.google.com/google-ads/answer/15913066?hl=en)」。

## [!DNL Google Ads]中旅行目標的最高效能

[!DNL Google Ads]也提供旅行目標的最高效能，以協助酒店促進其廣告頻道上的預訂。 這些行銷活動會使用特定屬性的資產群組，並可建議來自飯店資料的影像、標題、說明和URL。 您可以在[!DNL Google Ads]中建立屬性清單，或連結現有的[!DNL Hotel Center]帳戶，並使用屬性特定報告來評估每個飯店的績效。 直接在[!DNL Google Ads]中設定旅行目標行銷活動。 如需屬性特定的設定和報告，請參閱[!DNL Google Ads]說明&quot;[關於旅行目標的效能最大值](https://support.google.com/google-ads/answer/12200336?hl=en)&quot;和&quot;[關於上線的旅行目標](https://support.google.com/google-ads/answer/12415140?hl=en)&quot;。
