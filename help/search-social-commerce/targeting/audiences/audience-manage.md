---
title: 管理對象
description: 瞭解對象庫以及如何管理[!DNL Google Ads]、[!DNL Microsoft Advertising]和[!DNL ChatGPT Ads]的支援對象。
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
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 939c2d3f0d6f9230313d7f68423a05bb39512c08
workflow-type: tm+mt
source-wordcount: '2146'
ht-degree: 0%
---
# 管理對象

僅&#x200B;*[!DNL Google Ads]、[!DNL Microsoft Advertising]和[!DNL ChatGPT Ads]帳戶*

對象是使用者群組，您可以將其用作[目標](audience-targets-manage.md)或相同廣告網路上受支援行銷活動和廣告群組的[排除專案](audience-exclusions.md)。 廣告網路會決定要鎖定目標對象的大小。

針對[!DNL ChatGPT Ads]，選取要在[行銷活動設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)中包含或排除的對象，而非[!UICONTROL Targets]與[!UICONTROL Exclusions]檢視。

## 關於[!UICONTROL Library]檢視 {#audience-view-about}

[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Library]檢視會列出所選廣告商的對象。

### 依網路區分的對象

使用&#x200B;**[!UICONTROL Network]**&#x200B;功能表選擇要檢視的對象：

* **[!UICONTROL All Other Network]：** [!DNL Google Ads]和[!DNL Microsoft Advertising]個對象，包括：

  * **[!DNL Google Ads]：**&#x200B;以客戶資料為基礎、市場內和類似的對象。

  * **[!DNL Microsoft Advertising]：**&#x200B;再行銷、動態再行銷、自訂、客戶比對、市場內和類似的對象。

* **[!UICONTROL ChatGPT Ads]：**&#x200B;屬於個別[!DNL ChatGPT Ads]帳戶的客戶清單對象。

### 必要許可權

* **[!UICONTROL View Audiences]：**&#x200B;檢視對象資料。

* **[!UICONTROL Edit Audience Library]：**&#x200B;建立及編輯支援的對象、選取列，以及刪除支援的對象。

### 可用動作

* [從客戶清單建立 [!DNL ChatGPT Ads] 自訂對象](#audience-chatgpt-create)

* [從客戶資料清單建立客戶比對對象](#audience-customer-list-create)

* [從 [!DNL Adobe] 個對象中建立 [!DNL Google Ads] 個對象](#audience-adobe-create)

* [建立Microsoft Advertising動態再行銷對象](#audience-dynamic-create)

* [使用客戶資料清單更新客戶比對對象](#audience-customer-list-edit)

* [編輯動態再行銷對象](#audience-dynamic-edit)

* [刪除動態再行銷對象](#audience-delete)

* [將選取列中的所有資料複製到剪貼簿](#copy-to-clipboard)

## 對象資料來源 {#audience-data-sources}

您可以根據下列資料來源使用對象：

* **Adobe對象區段：**&#x200B;選擇加入Adobe Audience Manager或Adobe Analytics帳戶的廣告商可以根據其現有的[!DNL Adobe]區段使用[!DNL Google Ads]個客戶比對對象。

  * 對於沒有Audience Manager且擁有[!DNL Analytics]帳戶之廣告商，對象會使用與Adobe CX Enterprise共用之[!DNL Analytics]區段中的使用者ID。

  * 對於具有Audience Manager帳戶的廣告商，受眾會使用來自Audience Manager區段的使用者ID，這些區段將「搜尋」、「社交」和「Commerce」當作目的地。 這些可能包括發佈至Adobe CX Enterprise的[!DNL Analytics]區段，以及使用Adobe CX Enterprise對象庫建立的區段。

  [!DNL Google Ads]帳戶必須[符合客戶符合](https://support.google.com/adspolicy/answer/6299717)的資格，並且已選擇加入[使用者ID區段](https://support.google.com/google-ads/answer/9199250)。 搜尋、社交和Commerce中的廣告商帳戶也必須設定為允許建立客戶相符對象。 請聯絡您的Adobe客戶團隊以啟用此功能。

  客戶資料型對象的[!DNL Adobe]區段資料和Cookie同步檔案每天都會同步至[!DNL Google Ads]。

* **Adobe Campaign電子郵件清單：**&#x200B;您的Adobe客戶團隊可以協助您設定工作流程，以從[!DNL Campaign]的電子郵件清單建立和更新[!DNL Google Ads]個客戶相符對象。 工作流程是在[!DNL Campaign]中設定，而不是在對象庫中設定。 請參閱&quot;[從Adobe Campaign電子郵件清單](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/google-audience-from-campaign-email-list.md)建立客戶比對對象。&quot;

* **客戶資料清單：**&#x200B;具有合格[!DNL Google Ads]或[!DNL Microsoft Advertising]帳戶的廣告商，可依據包含其客戶關係管理(CRM)系統之主要識別碼的CSV檔案，使用符合客戶條件的對象。 [!DNL ChatGPT Ads]帳戶支援[從CSV或TXT客戶清單建立的自訂對象](#audience-chatgpt-create)。

* **動態再行銷清單：**&#x200B;擁有[!DNL Microsoft Advertising]帳戶的廣告商可以根據最近與其產品互動的使用者來使用對象，例如產品檢視者或過去的購買者。 這些對象需要在相關網頁上使用廣告網路的JavaScript轉換和對象追蹤標籤。

  動態再行銷對象可搭配搜尋和對象網路上的購物行銷活動，以使用產品廣告重新鎖定使用者，並搭配搜尋行銷活動，以使用文字廣告和動態搜尋廣告重新鎖定使用者。

  >[!NOTE]
  >
  >動態再行銷對象目標的競標修飾詞未在具有[!UICONTROL Auto-optimize Bid Adjustment Values]設定的組合中進行最佳化。

>[!NOTE]
>
>對於[!DNL Google Ads]和[!DNL Microsoft Advertising]對象，搜尋、社交和Commerce不會儲存您上傳的客戶資料，或用來建立或編輯對象之[!DNL Adobe]區段的客戶資料。

## 從客戶清單建立[!DNL ChatGPT Ads]自訂對象 {#audience-chatgpt-create}

[!DNL ChatGPT]中的&#x200B;*廣告是[!DNL OpenAI]*&#x200B;的試行功能

從客戶清單建立自訂對象，以定位或排除[!DNL ChatGPT Ads]行銷活動中的人員。 建立對象需要[!UICONTROL Edit Audience Library]許可權。

建立[!DNL ChatGPT Ads]對象後，您就無法再編輯該對象。 若要使用其他客戶清單，請建立新對象並更新[行銷活動設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)。

### 準備對象檔案

使用大小上限500 MB的CSV或TXT檔案。 支援的識別碼包括原始或SHA-256雜湊電子郵件地址和電話號碼，以及原始Android廣告ID (GAID)。

* **CSV：**&#x200B;包含可識別每欄資料的標題。 支援的標頭是`email`、`phone_number`、`phone`、`email_sha256`、`phone_number_sha256`和`gaid`。

* **TXT：**&#x200B;每行包含一個識別碼，沒有標頭列。 上傳檔案時，您將選取識別碼型別。

### 上傳清單並建立對象

1. 在主功能表中，按一下「**[!UICONTROL Targeting]>[!UICONTROL Audiences]**」，然後按一下「**[!UICONTROL Library]**」標籤。

1. **[!UICONTROL Network]**&#x200B;功能表中的Select **[!UICONTROL ChatGPT Ads]**。

1. 按一下&#x200B;**[!UICONTROL Create Audience]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，選取[!DNL ChatGPT Ads]和帳戶。

1. 在&#x200B;**[!UICONTROL Audience Details]**&#x200B;中，輸入&#x200B;**[!UICONTROL Audience Name]**&#x200B;和選擇性的&#x200B;**[!UICONTROL Description]**。

1. 閱讀連結的[!DNL Adobe]和[!DNL ChatGPT]隱私權原則，然後選取核取方塊以表示您同意其條款。

1. 針對&#x200B;**[!UICONTROL Audience file]**，從您的裝置或網路選取檔案。

1. （僅限TXT檔案）Select **[!UICONTROL Identifier type]**： *[!UICONTROL Email]*、*[!UICONTROL Phone]*、*[!UICONTROL Android advertising ID (GAID)]*、*[!UICONTROL Hashed Email (SHA-256)]*&#x200B;或&#x200B;*[!UICONTROL Hashed Phone (SHA-256)]*。

1. 按一下&#x200B;**[!UICONTROL Upload File]**&#x200B;並等待上傳完成。

1. 按一下&#x200B;**[!UICONTROL Review and Save]**。

1. 檢閱設定。 若要變更設定，請按一下適用區段中的&#x200B;**[!UICONTROL Edit]**。

1. 按一下&#x200B;**[!UICONTROL Create]**。

處理可能需要一些時間。 在[!UICONTROL Library]檢視中，按一下&#x200B;**[!UICONTROL Refresh]**&#x200B;以更新對象資料。

處理之後，請在[行銷活動設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)的&#x200B;**[!UICONTROL Include audience]**&#x200B;或&#x200B;**[!UICONTROL Exclude audience]**&#x200B;中選取對象。 對象必須屬於與行銷活動相同的帳戶，並符合納入或排除的資格要求。

## 從客戶資料清單建立客戶比對對象 {#audience-customer-list-create}

*[!DNL Google Ads]與[!DNL Microsoft Advertising]帳戶僅符合客戶相符的條件*

針對[!DNL Microsoft Advertising]，檔案可包含電子郵件地址。 若為[!DNL Google Ads]，檔案可包含電子郵件地址、郵寄地址、電話號碼、使用者ID或行動裝置ID。

1. 使用所需格式的客戶資料，準備最多10 MB的CSV檔案。

   名字和姓氏、電子郵件地址和電話號碼必須使用SHA-256進行雜湊處理。 請遵循選取之識別碼型別的廣告網路格式需求。 請參閱[Google廣告格式指南](https://support.google.com/google-ads/answer/7476159)或是[Microsoft Advertising說明來準備客戶比對清單](https://help.ads.microsoft.com/#apex/ads/en/56921)。

1. 在主功能表中，按一下「**[!UICONTROL Targeting]>[!UICONTROL Audiences]**」，然後按一下「**[!UICONTROL Library]**」標籤。

1. **[!UICONTROL Network]**&#x200B;功能表中的Select **[!UICONTROL All Other Network]**。

1. 按一下&#x200B;**[!UICONTROL Create Audience]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，選取廣告網路和帳戶。

1. 在&#x200B;**[!UICONTROL Data Source]**&#x200B;中，選取客戶清單選項。

1. 輸入&#x200B;**[!UICONTROL Audience Name]**&#x200B;並選取&#x200B;**[!UICONTROL Data Upload Type]**：

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**、**[!UICONTROL User IDs]**&#x200B;或&#x200B;**[!UICONTROL Mobile Device IDs]**。

     只有在[!DNL Google Ads]帳戶符合資格且選擇加入使用者ID區段時，才使用使用者ID清單。

1. （僅限行動裝置ID清單）Select **[!UICONTROL OS Type]**&#x200B;並輸入&#x200B;**[!UICONTROL App ID]**。

   若為Android應用程式，請在[!DNL Google Play]中使用其封裝名稱，例如來自`https://play.google.com/store/apps/details?id=com.example.game`的`com.example.game`。 若為iOS應用程式，請使用來自[!DNL App Store]的應用程式ID，例如`id284882215`。 您的開發團隊可提供ID。

1. 在&#x200B;**[!UICONTROL Select File]**&#x200B;中，從您的裝置或網路選取CSV檔案。

1. Select此核取方塊表示您同意[!DNL Adobe]和廣告網路隱私權原則。

1. （[!DNL Google Ads]；選擇性）如果您在歐洲經濟區(EEA)或英國(UK)經營業務，且已收集所有必要的使用者同意，請選取「同意」核取方塊，將同意狀態傳送為&#x200B;**[!UICONTROL GRANTED]**，以用於廣告和廣告個人化。

   如果您未選取核取方塊，則同意狀態會以&#x200B;**[!UICONTROL UNSPECIFIED]**&#x200B;傳送。 [!DNL Google Ads]會以未指定同意狀態忽略EEA和UK使用者的資料，而可能造成資料差異和效能問題。

1. 按一下&#x200B;**[!UICONTROL Upload File]**&#x200B;並等待上傳完成。

1. 設定任何剩餘的對象設定，包括可用時的&#x200B;**[!UICONTROL Membership Days]**。

   會籍天數指定使用者<!-- cookies -->在對象中停留的時間。 針對所選帳戶和受眾型別，請遵循表單中顯示的限制。

1. 按一下&#x200B;**[!UICONTROL Review and Save]**。

1. 檢閱設定。 若要變更設定，請按一下適用區段中的&#x200B;**[!UICONTROL Edit]**。

1. 按一下&#x200B;**[!UICONTROL Create]**。

廣告網路最多可能需要24小時的時間來處理檔案。 請參閱[Google Ads檔案，瞭解客戶相符專案及其限制](https://support.google.com/displayvideo/answer/9539301)。

## 從[!DNL Adobe]個對象中建立[!DNL Google Ads]個客戶相符對象 {#audience-adobe-create}

*僅具有Adobe Advertising-Adobe Audience Manager或Adobe Advertising-Adobe Analytics整合的廣告商*

為每個選取的[!DNL Adobe]區段分別建立[!DNL Google Ads]個對象。 每個新對象與原始[!DNL Adobe]對象具有相同名稱。 您無法在資料庫中編輯這些對象。

1. 完成必要條件：

   1. 請要求[!DNL Adobe]管理員或帳戶管理員為廣告商啟用客戶比對對象。

   1. 實作[Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=zh-Hant){target="_blank"} 2.0或更新版本。

   1. 在廣告商的網頁上儘可能部署以下標籤，以追蹤受眾：

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      將`Advertising_Cloud_UserID`取代為廣告商的不重複數值使用者ID。

   1. 讓授權的使用者[在Adobe CX Enterprise](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md)中設定與廣告商組織帳戶的同步。

1. 在主功能表中，按一下「**[!UICONTROL Targeting]>[!UICONTROL Audiences]**」，然後按一下「**[!UICONTROL Library]**」標籤。

1. 從&#x200B;**[!UICONTROL Network]**&#x200B;功能表選取Select **[!UICONTROL All Other Network]**，然後按一下&#x200B;**[!UICONTROL Create Audience]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，選取[!DNL Google Ads]和帳戶。

1. 在&#x200B;**[!UICONTROL Data Source]**&#x200B;中，選取[!DNL Adobe]對象選項。

   如果表單提示您聯絡Adobe客戶經理，則廣告商不會啟用此功能。 您必須等到啟用後才能繼續。

1. 在&#x200B;**[!UICONTROL Adobe Audience]**&#x200B;中，選取一或多個可用區段。 您可以搜尋清單。

1. 在&#x200B;**[!UICONTROL Audience Type]**&#x200B;中Select可用的客戶清單使用者ID選項。

1. Select此核取方塊表示您同意[!DNL Adobe]和廣告網路隱私權原則。

1. 設定任何剩餘的對象設定，包括可用時的&#x200B;**[!UICONTROL Membership Days]**。

   針對所選帳戶和受眾型別，請遵循表單中顯示的限制。

1. 按一下&#x200B;**[!UICONTROL Review and Save]**，檢閱設定，然後按一下&#x200B;**[!UICONTROL Create]**。

搜尋、Social和Commerce會自動將[!DNL Google]追蹤URL推送回每個來源區段，讓[!DNL Google]可以追蹤對象。 [!DNL Google]最多可能需要24小時來處理對象。

>[!TIP]
>
>如需即時細分，請使用Audience Manager建立的對象。 同步至Adobe CX Enterprise的[!DNL Analytics]區段可能會有較小的母體，因為它們每天都會同步。 符合區段資格的使用者可能直到第二天才會包括在內。

## 建立Microsoft Advertising動態再行銷對象 {#audience-dynamic-create}

您可以使用相同的追蹤標籤來建立多個動態再行銷對象。

1. 在相關網頁上，使用必要的產品ID和頁面型別引數[&#128279;](#exp85)實作Microsoft Advertising通用事件追蹤(UET)標籤。 識別標籤名稱。

1. 在主功能表中，按一下「**[!UICONTROL Targeting]>[!UICONTROL Audiences]**」，然後按一下「**[!UICONTROL Library]**」標籤。

1. 從&#x200B;**[!UICONTROL Network]**&#x200B;功能表選取Select **[!UICONTROL All Other Network]**，然後按一下&#x200B;**[!UICONTROL Create Audience]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，選取[!DNL Microsoft Advertising]和帳戶。

1. 在&#x200B;**[!UICONTROL Data Source]**&#x200B;中，選取動態再行銷清單選項。

1. 輸入&#x200B;**[!UICONTROL Audience Name]**。

1. 在&#x200B;**[!UICONTROL Tag Name]**&#x200B;中，選取其使用者組成對象之網頁上的UET標籤。

1. 在&#x200B;**[!UICONTROL Whom to add to your audience]**&#x200B;中，選取&#x200B;**[!UICONTROL General Visitors]**、**[!UICONTROL Product Searchers]**、**[!UICONTROL Product Viewers]**、**[!UICONTROL Past Buyers]**&#x200B;或&#x200B;**[!UICONTROL Shopping Cart Abandoners]**。

1. 設定任何剩餘的對象設定，包括可用時的&#x200B;**[!UICONTROL Membership Days]**。 請遵循表單中顯示的限制。

1. 按一下&#x200B;**[!UICONTROL Review and Save]**，檢閱設定，然後按一下&#x200B;**[!UICONTROL Create]**。

只要動態再行銷對象包含至少300名使用者，就符合鎖定目標的資格。

## 使用客戶資料清單更新客戶比對對象 {#audience-customer-list-edit}

僅&#x200B;*[!DNL Google Ads]和[!DNL Microsoft Advertising]帳戶*

您可以更新從資料檔案建立的客戶相符對象，但不能更新從[!DNL Adobe]對象建立的[!DNL Google Ads]對象。 您可以新增或刪除成員，或取代所有現有成員。 您無法一次編輯多個資料庫對象或變更&#x200B;**[!UICONTROL Audience Name]**、**[!UICONTROL Data Source]**&#x200B;或&#x200B;**[!UICONTROL Data Upload Type]**。

1. 使用與原始清單相同的資料型別，以所需格式準備最多10 MB的CSV檔案。

   名字和姓氏、電子郵件地址和電話號碼必須使用SHA-256進行雜湊處理。 請遵循選取之識別碼型別的廣告網路格式需求。 請參閱[Google廣告格式指南](https://support.google.com/google-ads/answer/7476159)或是[Microsoft Advertising說明來準備客戶比對清單](https://help.ads.microsoft.com/#apex/ads/en/56921)。

1. 在主功能表中，按一下「**[!UICONTROL Targeting]>[!UICONTROL Audiences]**」，然後按一下「**[!UICONTROL Library]**」標籤。

1. **[!UICONTROL Network]**&#x200B;功能表中的Select **[!UICONTROL All Other Network]**。

1. Select一個對象旁的核取方塊，然後按一下大量動作工具列中的&#x200B;**[!UICONTROL Edit]**。

1. （僅限行動裝置ID清單）使用與原始清單相同的應用程式和作業系統，Select **[!UICONTROL OS Type]**&#x200B;並再次輸入&#x200B;**[!UICONTROL App ID]**。

1. 在&#x200B;**[!UICONTROL Select Action]**&#x200B;中，選取：

   * **[!UICONTROL Add]：**&#x200B;從上傳的檔案新增不在對象中的成員。

   * **[!UICONTROL Delete]：**&#x200B;從對象中移除上傳檔案中的成員。

   * **[!UICONTROL Replace]：**&#x200B;以上傳的資料取代所有現有的對象成員。

1. 在&#x200B;**[!UICONTROL Select File]**&#x200B;中，選取CSV檔案、接受隱私權原則並設定適用的同意設定。

   每次更新對象時，都需要上傳新的檔案並接受隱私權政策。

1. 按一下&#x200B;**[!UICONTROL Upload File]**&#x200B;並等待上傳完成。

1. 按一下&#x200B;**[!UICONTROL Review and Save]**，檢閱設定，然後按一下&#x200B;**[!UICONTROL Update]**。

廣告網路可能需要一些時間來處理對象更新。

## 編輯動態再行銷對象 {#audience-dynamic-edit}

您可以變更[!DNL Microsoft Advertising]動態再行銷對象的名稱、UET標籤和訪客型別。 您無法一次編輯多個資料庫對象。

1. 在主功能表中，按一下「**[!UICONTROL Targeting]>[!UICONTROL Audiences]**」，然後按一下「**[!UICONTROL Library]**」標籤。

1. **[!UICONTROL Network]**&#x200B;功能表中的Select **[!UICONTROL All Other Network]**。

1. Select一個動態再行銷對象旁的核取方塊，然後按一下大量動作工具列中的「**[!UICONTROL Edit]**」。

1. 編輯&#x200B;**[!UICONTROL Audience Name]**、**[!UICONTROL Tag Name]**&#x200B;或&#x200B;**[!UICONTROL Whom to add to your audience]**。

1. 設定可在表單中編輯的任何其他設定。

1. 按一下&#x200B;**[!UICONTROL Review and Save]**，檢閱設定，然後按一下&#x200B;**[!UICONTROL Update]**。

## 刪除動態再行銷對象 {#audience-delete}

您可以一次刪除一個[!DNL Microsoft Advertising]動態再行銷對象。 您無法從資料庫中刪除其他[!DNL Google Ads]或[!DNL Microsoft Advertising]對象型別。

1. 在主功能表中，按一下「**[!UICONTROL Targeting]>[!UICONTROL Audiences]**」，然後按一下「**[!UICONTROL Library]**」標籤。

1. **[!UICONTROL Network]**&#x200B;功能表中的Select **[!UICONTROL All Other Network]**。

1. Select一個動態再行銷對象旁的核取方塊。

1. 在大量動作工具列中按一下&#x200B;**[!UICONTROL Delete]**。

1. 在確認訊息中，按一下&#x200B;**[!UICONTROL Confirm]**。

## 將選取列中的所有資料複製到剪貼簿 {#copy-to-clipboard}

根據已套用的篩選條件和在檢視中可見的欄，複製所選列中的可見資訊。 資訊會儲存為定位點分隔值(TSV)。

1. Select勾選您要複製其資料的每一列旁的核取方塊。

1. 在大量動作工具列中按一下&#x200B;**[!UICONTROL Copy]**。

>[!MORELIKETHIS]
>
>* [管理 [!DNL Google Ads] 和 [!DNL Microsoft Advertising]](audience-targets-manage.md)的對象目標
>* [管理 [!DNL Google Ads] 和 [!DNL Microsoft Advertising]](audience-exclusions.md)的對象排除
