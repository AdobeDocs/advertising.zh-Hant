---
title: 實施[!DNL Google Ads]購物行銷活動
description: 瞭解設定[!DNL Google Ads]購物行銷活動的工作流程。
exl-id: d80370d9-534d-4854-b7d3-1384a84320ad
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/9xk2sCRBNJdRI1az99RyUkAlL-8P9s3OD70Htmnt4r8'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '467'
ht-degree: 0%
---
# 實施[!DNL Google Ads]購物行銷活動

購物行銷活動中的廣告會使用您現有[!DNL Google Merchant Center]產品摘要中的產品相關資料（而非關鍵字），來決定顯示廣告的方式和位置。

[!DNL Google Ads]行銷活動可使用[!UICONTROL Campaign Type] &quot;[!UICONTROL Shopping Network]&quot;鎖定目標[!DNL Google Shopping Network]。 [!DNL Google Shopping]行銷活動的設定包含優先順序（[!UICONTROL High]、[!UICONTROL Medium]或[!UICONTROL Low]）。 您可以選擇使用行銷活動層級設定，在購物廣告中顯示當地詳細目錄資訊。

您可以在廣告群組層級設定多重層級&#x200B;*[產品群組](/help/search-social-commerce/manage/product-groups-manage.md)*，以控制哪些產品會與您的購物廣告一起顯示。 產品群組是以任何產品屬性（類別、產品型別、品牌、條件、產品ID和自訂標籤）為基礎，您最多可以建立7個層級的產品群組，以納入或排除出價，不包括&quot;[!UICONTROL All Products]&quot;。 您可以針對所有相符產品使用相同出價，在最低層級產品群組設定出價。 當同一個產品包含在多個行銷活動中時，[!DNL Google Ads]會先使用行銷活動層級的優先順序來判斷哪個行銷活動（及相關競標）符合廣告拍賣的資格。 當所有行銷活動具有相同的優先順序時，則適用最高競價的行銷活動。

## 設定[!DNL Google Ads]購物行銷活動的步驟

您可以使用適用於[!DNL Google Shopping] （舊版UI）的[詳細目錄摘要範本](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md)、使用[大量表單](/help/search-social-commerce/set-up/bulksheets/about.md)或個別使用，以設定購物行銷活動。 下列指示包含建立個別實體的連結。

1. 設定您的[!DNL Google Merchant Center]帳戶，並填入產品資料。

1. [允許搜尋、社交和Commerce從 [!DNL Google Merchant Center] 帳戶](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account)下載資料。

1. [在[!UICONTROL Basic Settings]索引標籤上建立&#x200B;**[!UICONTROL Campaign Type]**&#x200B;設為&#x200B;**[!UICONTROL Shopping Network]**&#x200B;的行銷活動](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create)。

1. [在行銷活動中建立廣告群組](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create)，並在[!UICONTROL Budget Options]索引標籤上設定預設值&#x200B;**[!UICONTROL Bid]**。

   您可以覆寫個別產品群組的預設競標。

1. 為廣告群組建立產品群組：

   1. [建立[!UICONTROL All Products]產品群組](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products)。

   1. （選擇性） [建立子產品群組](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child)。

   >[!NOTE]
   >您不需要建立購物廣告。 即使廣告群組不包含廣告實體，[!DNL Google Ads]仍會顯示產品的廣告。

1. （選擇性）若要追蹤廣告的點按次數，請使用[購物廣告的追蹤範本格式](/help/search-social-commerce/tracking/formats-click-tracking-google.md)建立追蹤URL，然後將其新增至帳戶、行銷活動或產品群組設定中的&#x200B;**[!UICONTROL Tracking Template]**。

1. 透過[產生報告](/help/search-social-commerce/reports/management/report-manage.md)監視效能： &quot;[[!UICONTROL AdWords Shopping Performance Report]](/help/search-social-commerce/reports/management/specialty/adwords-shopping-performance-report.md)&quot;和&quot;[[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md)&quot;。

1. 必要時：

   1. [編輯行銷活動設定](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit)以調整行銷活動預算。

      如果行銷活動屬於產品組合的一部分，則產品組合設定&quot;[!UICONTROL Auto adjust campaign budget limits]&quot;可讓Search、Social和Commerce最佳化產品組合中所有行銷活動的預算。

   1. [調整現有產品群組的最高出價](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc)、[刪除您不再想要建立廣告的產品群組](/help/search-social-commerce/manage/product-groups-manage.md#node-delete)，或新增[新的「[!UICONTROL All Products]」產品群組](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products)或[新的子產品群組](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child)以建立其他產品的廣告。

>[!NOTE]
>
>* 檢視使用[大量表單](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-google.md)和[詳細目錄摘要範本](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-google-shopping.md)管理[!DNL Google Shopping]行銷活動和產品群組的必要欄位（舊版UI）。
>* 如需[!DNL Google Shopping]行銷活動的詳細資訊，請參閱[[!DNL Google Ads] 檔案](https://support.google.com/google-ads/answer/2454022)。
