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
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '334'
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
