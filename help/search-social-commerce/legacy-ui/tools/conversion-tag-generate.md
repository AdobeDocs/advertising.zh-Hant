---
title: 產生和實作Adobe Advertising轉換追蹤標籤
description: 瞭解如何建立Adobe Advertising轉換標籤來追蹤您的轉換事件。
exl-id: 02492162-96a0-4a91-8896-dd0f72199f79
feature: Search Tools, Search Tracking
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 9f383e89-9ec3-5629-8dc3-d5aa5ab0be32
    internal-label: Search Tools
  - id: 2206c6aa-b5c2-51b3-88e0-706d57048fe4
    internal-label: Search Tracking
source-git-commit: ae9c98046013fddda4d90b2e1fc7f678049e56d6
workflow-type: tm+mt
source-wordcount: '1628'
ht-degree: 0%
---
# 產生和實作Adobe Advertising轉換追蹤標籤

*僅追蹤Adobe Advertising轉換的廣告商*

為您要追蹤的每組量度建立個別的轉換標籤。 您可以在「搜尋」、「社交」和「Commerce」中產生標籤，或將Adobe Experience Platform （先前稱為Adobe Experience Platform Launch）中的標籤與Adobe Advertising擴充功能搭配使用。

## （新UI）在「搜尋」、「社交」和「Commerce」中產生並實作轉換追蹤標籤

>[!NOTE]
>
>此功能不會將影像標籤或[!DNL JavaScript]標籤新增至廣告商的網頁。 提供標籤給廣告商或代理商，並附上要插入每個標籤的網頁清單。 標籤必須根據廣告商更新網頁的正常程式進行新增。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Goals]>[!UICONTROL Conversions]**。

1. 在主工具列中按一下&#x200B;**[!UICONTROL Conversion Tag]**。

1. 指定[轉換標籤設定](#conversion-tag-settings)。

1. 按一下&#x200B;**[!UICONTROL Generate]**。

1. 按一下「**[!UICONTROL Copy]**」以將標籤複製到剪貼簿。 將標籤提供給廣告商或代理商以進行實作。

>[!NOTE]
>
>新轉換標籤中的每個量度都會自動列在[!UICONTROL Goals] > [!UICONTROL Conversions]中，即使它尚未實作，或其所在的網頁尚未收到任何點按。 此行為不同於手動或其他方式建立之標籤中的量度行為，這些標籤不會列在[!UICONTROL Admin] > [!UICONTROL Conversions]中，直到其所在的其中一個網頁收到點按為止。 但在所有情況下，每個量度一開始都會從投資組合目標、報表和檢視中排除，直到您明確提供它們為止。 將量度新增至投資組合目標之前，請先讓量度可供使用，並將量度新增至報表，以驗證量度何時收到點按。

### Adobe Advertising轉換標籤設定 {#conversion-tag-settings}

**[!UICONTROL Tag Type]：**&#x200B;要建立的標籤型別：

* *[!UICONTROL JavaScript]：*&#x200B;若要建立JavaScript標籤。

* *[!UICONTROL Image]：*&#x200B;若要建立影像標籤以在網頁上顯示1畫素x 1畫素透明影像（畫素），一般使用者無法看到該影像。 最佳實務是只有在網站有原則禁止使用JavaScript標籤時，才使用影像標籤。

如需關於標籤型別之間差異的詳細資訊，請參閱[關於Adobe Advertising轉換和頁面檢視追蹤標籤的常見問題集](/help/search-social-commerce/tracking/faqs-conversion-page-view-tracking-tags.md)。

**[!UICONTROL Include unique transaction IDs]：** （選擇性）在標籤中包含交易ID屬性(`ev_transid=<transid>`)。 依預設，會選取選項。

選取此選項時，當交易完成時，廣告商必須產生`<transid>`的唯一值（例如實際訂單ID），並將其傳回Adobe Advertising，例如`ev_transid=0123`。 Adobe Advertising使用交易ID來消除具有相同交易ID和屬性值的重複交易。 交易ID不能包含保留為引數分隔符號的&amp;符號(`&`)。 交易ID包含在[的[!UICONTROL Transaction Report]](/help/search-social-commerce/legacy-ui/reports/management/basic-advanced/transaction-report.md)中，您可以使用它來驗證Search、Social和Commerce中與廣告商資料相關的資料。

如果資料並未包含每個交易的唯一ID，Adobe Advertising仍會根據交易時間產生唯一ID。

>[!NOTE]
>
>如果您傳送含有離線轉換轉換資料的[交易ID摘要](/help/search-social-commerce/tracking/feed-transaction-id.md)，則您必須針對交易離線部分的摘要資料中的線上部分提交交易ID (`ev_transid`)。

**[!UICONTROL JS Version]：** （僅限[!DNL JavaScript]個標籤）要建立的[!DNL JavaScript]標籤版本： *[!UICONTROL v2]* （預設）或&#x200B;*[!UICONTROL v3]*。

**[!UICONTROL Security]：**&#x200B;您網站的安全性通訊協定建立： *[!UICONTROL Standard]* （使用HTTP的網站）或&#x200B;*[!UICONTROL Secure]* （使用HTTP的網站）。

**[!UICONTROL Properties]：**&#x200B;當一般使用者檢視包含轉換標籤的頁面時，要追蹤的一或多個轉換量度。 若要新增量度至清單，請在&quot;[!UICONTROL Property name]&quot;欄位中輸入量度名稱，然後按一下&#x200B;**[!UICONTROL Add]**。

追蹤多個量度時，標籤中的&amp;符號(`&`)會加入這些量度，例如`ev_Property1=<Property1>&ev_Property2=<Property2>`。

>[!NOTE]
>
>新增至此清單的量度未儲存於任何位置，或與[!UICONTROL Admin]標籤上使用者端的[!UICONTROL Conversions]清單整合。 不過，當Adobe Advertising實際收集量度的資料後，量度就會自動新增到使用者端的[!UICONTROL Conversions]清單中，當轉換標籤在頁面上實作，且一般使用者完成開啟該頁面的交易時，就會發生這種情況。

## （舊版UI）在「搜尋」、「社交」和「Commerce」中產生並實作轉換追蹤標籤

>[!NOTE]
>
>此功能不會將影像標籤或[!DNL JavaScript]標籤新增至廣告商的網頁。 提供標籤給廣告商或代理商，並附上要插入每個標籤的網頁清單。 標籤必須根據廣告商更新網頁的正常程式進行新增。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Search, Social, & Commerce]> [!UICONTROL Tools] >[!UICONTROL Conversion Tags]**。

1. 指定[轉換標籤設定](#conversion-tag-settings-legacy)。

1. 產生標籤：

   * 如果網站使用HTTP，請按一下&#x200B;**[!UICONTROL Generate Conversion Tag]**。

   * 如果網站在安全伺服器(HTTPS)上執行，請按一下&#x200B;**[!UICONTROL Generate Secure Conversion Tag]**。

1. 從對話方塊複製標籤，然後視需要將其貼到適當的網頁中。

>[!NOTE]
>
>新轉換標籤中的每個量度都會自動列在[!UICONTROL Admin] > [!UICONTROL Conversions]中，即使它未實作或它所位於的網頁未收到任何點按。 此行為不同於手動或其他方式建立之標籤中的量度行為，這些標籤不會列在[!UICONTROL Admin] > [!UICONTROL Conversions]中，直到其中一個網頁收到點按為止。 但在所有情況下，每個量度一開始都會從投資組合目標、報表和檢視中排除，直到您明確提供它們為止。 不過，在將量度新增至投資組合目標之前，請考慮先使量度可供使用，並將量度新增至報表，以驗證量度何時收到點按。

### Adobe Advertising轉換標籤設定 {#conversion-tag-settings-legacy}

**[!UICONTROL Tag Type]：**&#x200B;要建立的標籤型別：

* *[!UICONTROL Image]：*&#x200B;若要建立影像標籤以在網頁上顯示1畫素x 1畫素透明影像（畫素），一般使用者無法看到該影像。 最佳實務是只有在網站有原則禁止使用JavaScript標籤時，才使用影像標籤。

* *[!UICONTROL JavaScript]：*&#x200B;若要建立JavaScript標籤。

如需關於標籤型別之間差異的詳細資訊，請參閱[關於Adobe Advertising轉換和頁面檢視追蹤標籤的常見問題集](/help/search-social-commerce/tracking/faqs-conversion-page-view-tracking-tags.md)。

**[!UICONTROL Tag Properties]：**&#x200B;當一般使用者檢視包含轉換標籤的頁面時，要追蹤的一或多個轉換量度。 若要新增量度至清單，請在&quot;[!UICONTROL Add new property]&quot;欄位中輸入量度名稱，然後按一下&#x200B;**[!UICONTROL Add]**。

追蹤多個量度時，標籤中的&amp;符號(`&`)會加入這些量度，例如`ev_Property1=<Property1>&ev_Property2=<Property2>`。

>[!NOTE]
>
>新增至此清單的量度未儲存於任何位置，或與[!UICONTROL Admin]標籤上使用者端的[!UICONTROL Conversions]清單整合。 不過，當Adobe Advertising實際收集量度的資料後，量度就會自動新增到使用者端的[!UICONTROL Conversions]清單中，當轉換標籤在頁面上實作，且一般使用者完成開啟該頁面的交易時，就會發生這種情況。

**[!UICONTROL Include unique transaction IDs]：** （選擇性）在標籤中包含交易ID屬性(`ev_transid=<transid>`)。 依預設，會選取選項。

選取此選項時，當交易完成時，廣告商必須產生`<transid>`的唯一值（例如實際訂單ID），並將其傳回Adobe Advertising，例如`ev_transid=0123`。 Adobe Advertising使用交易ID來消除具有相同交易ID和屬性值的重複交易。 交易ID不能包含保留為引數分隔符號的&amp;符號(`&`)。 交易ID包含在[的[!UICONTROL Transaction Report]](/help/search-social-commerce/legacy-ui/reports/management/basic-advanced/transaction-report.md)中，您可以使用它來驗證Search、Social和Commerce中與廣告商資料相關的資料。

如果資料並未包含每個交易的唯一ID，Adobe Advertising仍會根據交易時間產生唯一ID。

>[!NOTE]
>
>如果您傳送含有離線轉換轉換資料的[交易ID摘要](/help/search-social-commerce/tracking/feed-transaction-id.md)，則您必須針對交易離線部分的摘要資料中的線上部分提交交易ID (`ev_transid`)。

**[!UICONTROL Page is inside FB app]：**&#x200B;已過時

**[!UICONTROL Segment users]：**&#x200B;已過時

**[!UICONTROL JS Version]：** （僅限[!DNL JavaScript]個標籤）要建立的[!DNL JavaScript]標籤版本： *[!UICONTROL v2]* （預設）或&#x200B;*[!UICONTROL v3]*。

請參閱[關於Adobe Advertising轉換和頁面檢視追蹤標籤的常見問題集](/help/search-social-commerce/tracking/faqs-conversion-page-view-tracking-tags.md)。 以取得差異的詳細資訊。

## 使用Adobe Experience Platform標籤和Adobe Advertising擴充功能實作轉換追蹤標籤

您可以使用Adobe Experience Platform中的標籤來設定「搜尋」、「社交」和「Commerce」的轉換追蹤。 Adobe CX Enterprise客戶可使用標籤內含的增值功能。

從Experience Platform使用者介面或Experience Platform資料收集使用者介面設定搜尋、社交和Commerce的轉換追蹤標籤時，需要執行下列工作。 如需設定標籤的完整資訊與指示，請參閱Experience Platform標籤指南，從&quot;[標籤總覽](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/tags/home)&quot;和&quot;[快速入門手冊](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/tags/get-started/quick-start)&quot;開始。

>[!PREREQUISITES]
>
>若要安裝必要的標籤擴充功能，請要求您的組織管理員存取使用者介面中的資料收集功能，包括`manage_properties`許可權。

1. 從[資料彙集UI](https://experience.adobe.com/#/data-collection/)，安裝Adobe Advertising [擴充功能](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/tags/ui/extensions/overview)：

   1. 從適用的屬性中，開啟擴充功能目錄並選取&#x200B;**Adobe Advertising**。

   1. 從下拉式功能表中選取&#x200B;**SSC** （適用於「搜尋」、「社交」和「Commerce」）。

   1. 在&#x200B;**SSC UserID**&#x200B;欄位中，輸入您組織的Search、Social和Commerce帳戶的數位使用者ID。

      如果您不知道使用者ID，請聯絡您的Adobe帳戶團隊。

   1. 按一下&#x200B;**儲存**。

1. 建立新規則（例如「form_completes」）以觸發搜尋、社交和Commerce轉換標籤：

   1. 在「事件設定」區段中：

      1. Select的下列值：

         **副檔名：** `Core`

         **事件型別：** `Library Loaded (Page Top)`

      1. 按一下&#x200B;**保留變更**。

   1. 在「條件設定」區段中：

      1. 指定下列值：

         **邏輯型別：** `Regular`

         **副檔名：** `Core`

         **條件型別：** `Path Without Query String`

         **如果路徑等於：**&#x200B;應追蹤轉換的路徑（例如，`/form_complete`），則傳回true。

      1. 按一下&#x200B;**保留變更**。

   1. 在「動作組態」段落中：

      1. 指定下列值：

         **副檔名：** `Adobe Advertising`

         **動作型別：** `AMO Measurement`

         **轉換屬性名稱：**&#x200B;轉換屬性的名稱（例如，`form_completes`）。

         **值：**&#x200B;轉換屬性的數值（例如`1`以追蹤form_completes），或選擇現有的[資料元素](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/tags/ui/data-elements)。

      1. 按一下&#x200B;**保留變更**。

   1. 儲存規則。

1. 發佈變更。

>[!MORELIKETHIS]
>
>* [關於Adobe Advertising轉換追蹤標籤](/help/search-social-commerce/tracking/conversion-tracking-advertising.md)
>* [關於建立和解碼追蹤標籤的工具](tracking-tools-about.md)
>* 有關轉換和頁面檢視追蹤標籤的[常見問題集](/help/search-social-commerce/tracking/faqs-conversion-page-view-tracking-tags.md)
>* [JavaScript轉換追蹤標籤格式3](/help/search-social-commerce/tracking/format-conversion-tag-jsv3.md)
>* [JavaScript轉換追蹤標籤2](/help/search-social-commerce/tracking/format-conversion-tag-jsv2.md)版的格式
>* [影像轉換追蹤標籤的格式](/help/search-social-commerce/tracking/format-conversion-tag-image.md)
>* [Adobe Advertising JavaScript轉換對應標籤](/help/search-social-commerce/tracking/itp-conversion-mapping-tag.md)
>* [關於管理廣告商的轉換量度](/help/search-social-commerce/legacy-ui/admin/conversion-metrics/conversion-metric-about.md)
