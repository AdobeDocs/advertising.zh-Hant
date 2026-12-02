---
title: （新UI）管理廣告網路帳戶
description: 瞭解如何透過廣告網路API同步的廣告網路在新UI中設定和管理帳戶詳細資訊。
feature: Search Campaign Management
exl-id: a50b2943-7568-401c-be5b-ff6f62629488
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '3377'
ht-degree: 0%
---
# （新UI）透過API連線管理廣告網路帳戶

這些指示說明如何透過API管理搜尋、社交和Commerce同步的廣告網路帳戶，包括驗證、連線重新整理和狀態檢查。

若要建立、編輯或重新驗證帳戶，您必須擁有編輯帳戶的許可權。

如需每個廣告網路可用功能的詳細資訊，請參閱[支援的詳細目錄](/help/search-social-commerce/introduction/supported-inventory.md)。

## 關於[!UICONTROL Accounts]檢視 {#account-view-about}

[!UICONTROL Manage] > [!UICONTROL Accounts]檢視會在篩選的檢視中，列出所選廣告商帳戶的所有廣告網路帳戶。 按一下帳戶名稱以開啟為該帳戶篩選的[!UICONTROL Campaigns]檢視。

### 帳戶驗證和存取狀態 {#authentication-status}

驗證和存取詳細資訊會依廣告網路和帳戶可用的資訊而有所不同。 已啟用或已成功驗證的帳戶仍可能缺少許可權。

以下欄顯示帳戶狀態、驗證和存取詳細資訊：

* **[!UICONTROL Status]：**&#x200B;帳戶的作業狀態（不同於其驗證和許可權）。 啟用的帳戶可與廣告網路同步資料，並使用支援的帳戶管理和最佳化功能。 停用的帳戶會停止Search、Social和Commerce中的活動。 帳戶狀態顯示為&#x200B;**[!UICONTROL Enabled]**&#x200B;使用綠色指示器，**[!UICONTROL Disabled]**&#x200B;使用紅色指示器，而&#x200B;**[!UICONTROL Pending]**&#x200B;使用琥珀色指示器。 您可以從檢視或帳戶設定[啟用或停用帳戶](#enable-disable-account)。

* **[!UICONTROL Authenticated]：**&#x200B;帳戶是否已驗證：

  * **[!UICONTROL Yes]：**&#x200B;帳戶已驗證。

  * **[!UICONTROL No]：**&#x200B;帳戶未驗證。 當驗證錯誤可用時，將游標停留在紅色警告圖示上以檢視錯誤。

  * **[!UICONTROL Not Applicable]：**&#x200B;驗證不適用，因為您為帳戶上傳資料，而不是透過API連線。

  * **[!UICONTROL Expiring in N days]**、**[!UICONTROL Expiring today]**&#x200B;或&#x200B;**[!UICONTROL Expired]：**&#x200B;當到期資訊可用，且權杖在14天或更短時間內到期或已經到期時，權杖到期警告會取代&#x200B;**[!UICONTROL Yes]**。 按一下警告圖示以檢視帳戶的存取詳細資料，並[重新驗證](#reauthenticate)。

* **[!UICONTROL Manager Account for Cross-Account Conversions]：** （僅限[!DNL Google Ads]個帳戶）用於跨帳戶轉換上傳的相關管理員帳戶識別碼。 當管理員帳戶出現錯誤時，ID旁邊會出現警告圖示。 若要檢視錯誤，請將游標停留在圖示上。 管理員帳戶的認證與廣告網路帳戶的認證不同。 若要新增或重新整理管理員帳戶認證，請使用&#x200B;**[!UICONTROL Setup]** > **[!UICONTROL Manager Accounts]**。 請參閱[管理管理員帳戶](/help/search-social-commerce/set-up/manager-account-manage.md)。

* **[!UICONTROL Access Level]：**&#x200B;報告的帳戶存取層級，例如&#x200B;**[!UICONTROL Full]**、**[!UICONTROL Limited]**&#x200B;或&#x200B;**[!UICONTROL None]**，或是在沒有可用的存取層級值時&#x200B;**[!UICONTROL Not Applicable]**。

  當缺少許可權時，按一下警告圖示以檢視帳戶的存取詳細資訊。 **[!UICONTROL Access]**&#x200B;區段會將許可權列為&#x200B;**[!UICONTROL Granted]**&#x200B;或&#x200B;**[!UICONTROL Missing]**。 當影響詳細資料可供使用時，**[!UICONTROL Not working]**&#x200B;區段會列出受影響的功能。 若要[重新驗證](#reauthenticate)並更新許可權，請按一下&#x200B;**[!UICONTROL Update Access]**。

### 可用動作

可用的動作取決於您的許可權和帳戶型別。

* [建立廣告網路帳戶詳細資料](#create-account)

* [編輯廣告網路帳戶詳細資料](#edit-account)

* [重新驗證廣告網路帳戶](#reauthenticate)

* [啟用或停用廣告網路帳戶](#enable-disable-account)

* [將帳戶資料與廣告網路同步](sync-api-accounts.md)

* [在[!UICONTROL Accounts]檢視中檢視效能圖表](#account-performance-graph)

* [從[!UICONTROL Accounts]檢視管理資料檢視報告](#account-reports)

## [!DNL Meta Ads]權杖延伸與到期通知 {#meta-token-expiration}

對於[!DNL Meta Ads]帳戶，搜尋、社交和Commerce會自動嘗試在到期前14天延長驗證Token。 如果擴充功能成功，則不會傳送任何警報，且不需要使用者採取任何動作。

如果擴充功能失敗，[!UICONTROL Accounts]檢視會顯示權杖到期警告，且[!UICONTROL Notification Center]會在到期前7、5、2和1天，將電子郵件通知傳送給有權存取該帳戶的所有使用者。

每封電子郵件都包含：

* 帳戶名稱和權杖到期前的天數。

* 已驗證的使用者名稱和電子郵件地址，讓收件者知道哪些人需要採取行動。

* [的直接連結重新驗證帳戶](#reauthenticate)。

* 權杖過期時將停止運作的功能。

## 建立廣告網路帳戶詳細資料 {#create-account}

若要啟用帳戶同步，您必須建立包含帳戶存取認證和追蹤選項且狀態為&#x200B;*已啟用*&#x200B;的對應帳戶記錄。

>[!NOTE]
>
>若要在廣告網路上建立實際帳戶，請前往廣告網路的網站。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**。

1. 按一下&#x200B;**[!UICONTROL Create Account]**。

1. 按一下廣告網路的名稱，以開啟帳戶設定。

1. （除[!DNL ChatGPT Ads]和[!DNL Yandex]以外的所有廣告網路）在&#x200B;**[!UICONTROL Authenticate]**&#x200B;標籤上，使用廣告商的認證在快顯視窗中完成登入，並授與要求的帳戶存取權。

   設定畫面會自動更新，驗證成功時顯示&#x200B;**[!UICONTROL Authentication Successful]**。 如果您需要重新開啟登入視窗，請按一下&#x200B;**[!UICONTROL Open login again]**。 如果您的瀏覽器封鎖視窗，請編輯您的瀏覽器設定以允許網站的快顯視窗。

   針對[!DNL Meta Ads]，警告會識別任何遺失的許可權及其影響。 成功的驗證不一定表示已授與所有要求的許可權。

   按一下&#x200B;**[!UICONTROL Next]**&#x200B;以繼續。

1. 在每個可用的索引標籤上指定[帳戶設定](#account-settings-api)。 對於在快顯視窗中驗證的帳戶，請在&#x200B;**[!UICONTROL Select Accounts]**&#x200B;索引標籤上選取要從&#x200B;**[!UICONTROL Linked Ad Accounts]**&#x200B;同步處理的帳戶。

1. 按一下&#x200B;**[!UICONTROL Save]**。

   帳戶中所有促銷活動的最近成本和點選資料，會每小時在「搜尋」、「社交」和「Commerce」中更新。 依預設，可使用過去5至10天的資料，視廣告網路而定。 不過，如有必要，專案啟動團隊最多可以擷取過去60天的資料。

## 編輯廣告網路帳戶詳細資料 {#edit-account}

若要啟用或停用帳戶上的活動、變更帳戶上的預設追蹤引數，或變更要用於追蹤和報表的[!DNL Analytics]報表套裝，請編輯帳戶詳細資料。 若要重新整理連線或更新許可權，您可以從帳戶設定或[!UICONTROL Accounts]檢視[重新驗證帳戶](#reauthenticate)。

>[!NOTE]
>
>若要編輯廣告網路上的實際帳戶，請前往廣告網路的網站。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**。

1. 透過下列其中一種方式Select該帳戶：

   * Select帳戶名稱旁的核取方塊，然後按一下大量動作工具列中的&#x200B;**[!UICONTROL Edit]**。

   * 將游標放在帳戶名稱上，按一下&#x200B;**...**，然後按一下&#x200B;**[!UICONTROL Edit]**。

1. 編輯可用標籤上的[帳戶設定](#account-settings-api)。

1. 按一下&#x200B;**[!UICONTROL Save]**。

   >[!NOTE]
   >
   >搜尋、社交和Commerce必須將新帳戶資料與廣告網路上的資料同步。 這會每天自動發生一次，或在Search、Social和Commerce偵測到廣告網路上的變更時更頻繁。

## 重新驗證廣告網路帳戶 {#reauthenticate}

*針對使用彈出式驗證的帳戶；不適用於[!DNL ChatGPT Ads]或[!DNL Yandex]帳戶*

若要重新整理廣告網路連線或更新帳戶的許可權，請重新驗證帳戶。

1. （如果您為同一瀏覽器應用程式中的相同廣告網路登入其他帳戶），請登出廣告商帳戶以外的任何帳戶。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**。

1. 以下列其中一種方式開啟驗證：

   * （當帳戶的&#x200B;**[!UICONTROL Authenticated]**&#x200B;值為&#x200B;**[!UICONTROL No]**&#x200B;時）將游標放在帳戶名稱上，按一下&#x200B;**...**，然後按一下&#x200B;**[!UICONTROL Re authenticate]** （可用時）。

   * （當顯示權杖到期警告時）按一下&#x200B;**[!UICONTROL Authenticated]**&#x200B;欄中的警告圖示，然後按一下&#x200B;**[!UICONTROL Reauthenticate]**。

   * （當缺少許可權時）按一下&#x200B;**[!UICONTROL Access Level]**&#x200B;欄中的警告圖示，然後按一下&#x200B;**[!UICONTROL Update Access]**。

   * （從帳戶設定）Select帳戶名稱旁的核取方塊，然後按一下大量動作工具列中的&#x200B;**[!UICONTROL Edit]**，或將游標停留在帳戶名稱上，按一下&#x200B;**...**，然後按一下&#x200B;**[!UICONTROL Edit]**。 在&#x200B;**[!UICONTROL Account Details]**&#x200B;索引標籤的&#x200B;**[!UICONTROL Account Authentication]**&#x200B;中，按一下&#x200B;**[!UICONTROL Re authenticate]**。

1. 使用廣告商的憑證在快顯視窗中完成登入，並授予要求的帳戶存取許可權。

   當重新驗證成功時，會自動儲存新的存取權杖。 如果您也變更其他帳戶設定，請按一下&#x200B;**[!UICONTROL Save]**&#x200B;以儲存這些變更。

   針對[!DNL Meta Ads]，資訊訊息會識別在成功重新驗證後仍然遺失的任何許可權。 若要識別受影響的功能，請檢閱[存取詳細資料](#authentication-status)。

## 啟用或停用廣告網路帳戶 {#enable-disable-account}

當您啟用廣告網路帳戶時，搜尋、社交和Commerce會與帳戶同步行銷活動資料（若有支援），並針對產品組合中的行銷活動推送自動競標和/或行銷活動預算。 當您停用廣告網路帳戶時，搜尋、社交和Commerce會停止該帳戶上的所有活動。 系統會儲存帳戶作用中時收集的資料，但行銷活動管理檢視和報告不會包含帳戶停用期間的資料。 您稍後可以重新啟用帳戶，以繼續使用該帳戶的活動。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**。

1. 執行下列任一項作業：

   * （從[!UICONTROL Accounts]檢視）：

     * （若要啟用帳戶） Select帳戶名稱旁的核取方塊，然後按一下大量動作工具列中的&#x200B;**[!UICONTROL Enable]**。

     * （若要停用帳戶） Select會勾選帳戶名稱旁的核取方塊，然後按一下大量動作工具列中的&#x200B;**[!UICONTROL Disable]**。

   * （從帳戶設定）：

     1. 透過下列其中一種方式Select該帳戶：

        * 將游標放在帳戶名稱上，按一下&#x200B;**...**，然後按一下&#x200B;**[!UICONTROL Edit]**。

        * Select帳戶名稱旁的核取方塊，然後按一下大量動作工具列中的&#x200B;**[!UICONTROL Edit]**。

     1. 在&#x200B;**[!UICONTROL Account Details]**&#x200B;標籤上，開啟&#x200B;**[!UICONTROL Account Enabled]**&#x200B;以啟用帳戶，或關閉它以停用帳戶。

     1. 按一下&#x200B;**[!UICONTROL Save]**。

## 在[!UICONTROL Accounts]檢視中檢視效能圖表 {#account-performance-graph}

針對指定的日期範圍和貨幣，開啟並設定效能圖表，該圖表最多可包含三個在篩選檢視中跨帳戶總計的測量結果。

### 檢視效能圖表

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**。

1. 指定日期範圍，並為您要檢視其效能的帳戶套用任何篩選器。

1. 在資料表的上方，按一下![圖表](/help/search-social-commerce/assets/charts.png "圖表")。

1. （選用）使用&#x200B;**[!UICONTROL Currency]**&#x200B;和&#x200B;**[!UICONTROL Metrics]**&#x200B;來指定貨幣，以及最多三個要包含在圖表中的量度。

### 隱藏可見的效能圖表

* 在資料表的上方，按一下![圖表](/help/search-social-commerce/assets/charts.png "圖表")。

## 從[!UICONTROL Accounts]檢視管理資料檢視報告 {#account-reports}

在[!UICONTROL Accounts]檢視中產生包含一或多個帳戶資料列的報表，然後以Microsoft Excel工作表檔案（XLSX格式）格式下載報表。 報表包含檢視中指定日期範圍的可見欄。

您可以刪除無法產生的已完成報表和報表。

### 產生含有已篩選資料列的報表

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**。

1. 指定日期範圍，並為您要下載的資料套用任何篩選器。

1. 指定要下載其資料的帳戶：

   * 若要下載特定帳戶的資料，請選取帳戶旁的核取方塊。

   * 若要下載篩選檢視中所有帳戶的資料，請清除所有核取方塊。

1. 在資料表上方的工具列中，按一下![下載報表](/help/search-social-commerce/assets/download.png "下載報表") **[!UICONTROL Reports]**。

1. 在[!UICONTROL Grid Reports]對話方塊中，保留預設值&#x200B;**[!UICONTROL Report Name]**&#x200B;或輸入其他名稱，然後按一下&#x200B;**[!UICONTROL Generate]**。

   報告已新增至&#x200B;**[!UICONTROL Recently Generated]**&#x200B;清單。

1. （選擇性）若要在檔案完成後下載檔案，請按一下檔案名稱旁的![下載](/help/search-social-commerce/assets/download.png "下載")。

   檔案會依照瀏覽器的正常程式下載。

### 下載完成的報表

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**。

1. 在資料表上方的工具列中，按一下![下載報表](/help/search-social-commerce/assets/download.png "下載報表") **[!UICONTROL Reports]**。

1. 在[!UICONTROL Grid Reports]對話方塊的&#x200B;**[!UICONTROL Recently Generated]**&#x200B;清單中，按一下檔案名稱旁的![下載](/help/search-social-commerce/assets/download.png "下載")。

   檔案會依照瀏覽器的正常程式下載。

### 刪除報告

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**。

1. 在資料表上方的工具列中，按一下![下載報表](/help/search-social-commerce/assets/download.png "下載報表") **[!UICONTROL Reports]**。

1. 在[!UICONTROL Grid Reports]對話方塊的&#x200B;**[!UICONTROL Recently Generated]**&#x200B;清單中，按一下已完成報告或無法產生之報告名稱旁的![刪除](/help/search-social-commerce/assets/delete-new.png "刪除")。

1. 確認刪除。

## 廣告網路帳戶設定 {#account-settings-api}

帳戶設定會依廣告網路而有所不同。 您可能無法看見下列所有設定。

### [!UICONTROL Authenticate]索引標籤

（在您建立使用快顯視窗驗證的帳戶時可見）使用廣告商的憑證連線至廣告網路。 索引標籤會顯示連線狀態，並包含重新開啟登入快顯視窗的&#x200B;**[!UICONTROL Open login again]**。

### [!UICONTROL Select Accounts]/[!UICONTROL Account Details]索引標籤 {#account-details}

對於[!DNL ChatGPT Ads]帳戶，索引標簽名稱為&#x200B;**[!UICONTROL Enter Account Details]**。

**[!UICONTROL Account Name]：**&#x200B;要顯示在Search、Social和Commerce中的帳戶名稱。

>[!NOTE]
>
>如果您已整合「搜尋」、「社交」和「Commerce-Adobe Analytics」，並變更搜尋帳戶的名稱，請要求您的Adobe帳戶團隊更新對應。

**[!UICONTROL Linked Ad Accounts]：** （在您建立使用快顯視窗驗證的帳戶時可見）要同步處理的廣告網路帳戶。 從連結至您網路登入的廣告帳戶中選擇。

**[!UICONTROL Access Key]：** （僅限[!DNL ChatGPT Ads]個帳戶；必要）用來連線至廣告帳戶的存取金鑰。 [!DNL ChatGPT Ads]帳戶不使用快顯驗證。

**[!UICONTROL Search, Social, & Commerce Tracking]> [!UICONTROL Enable Tracking]：** （僅限[!DNL ChatGPT Ads]個帳戶）是否啟用登入頁面尾碼型追蹤。 新帳戶的追蹤預設為關閉。 您也可以在[促銷活動的[!UICONTROL Campaign Tracking]標籤](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)上設定個別促銷活動的追蹤。

若要指定其他登陸頁面URL引數，請使用[行銷活動層級[!UICONTROL Landing Page Suffix]](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)或[廣告群組層級[!UICONTROL Landing Page Suffix]](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md)。

>[!NOTE]
>
>對於[!DNL ChatGPT Ads]，此追蹤設定與建立[畫素](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)和[轉換事件](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)是分開的。 若要將行銷活動資料傳送至[!DNL Adobe Analytics]，請在[[!UICONTROL Set up Adobe Analytics]索引標籤](#adobe-analytics)上選取報表套裝。

**[登入詳細資料]：** （僅限[!DNL Yandex]個帳戶）要使用的帳戶認證：

* **[!UICONTROL Login]：**&#x200B;啟用帳戶API存取權的登入名稱或ID。

* **[!UICONTROL Password]：**&#x200B;帳戶的密碼。

* **[!UICONTROL Access Key]：**&#x200B;要使用的開發人員帳戶的存取金鑰。

* **[!UICONTROL Application ID]：**&#x200B;要用於帳戶的開發人員權杖。 所有[!DNL Yandex]帳戶都使用相同的權杖。

* **[!UICONTROL Purse Campaign ID]：** （僅停用[!DNL Yandex]個共用帳戶設定的帳戶；選擇性）促銷活動的數值ID，用於支付帳戶中所有廣告促銷活動。

* **[!UICONTROL Finance Token]：** （[!DNL Yandex]個共用帳戶設定的帳戶僅停用；選用）財務相關API呼叫的開發人員權杖，例如在廣告商行銷活動之間重新分配金額，以最佳化組合。

**[!UICONTROL Currency]：** （唯讀）帳戶所用貨幣的縮寫。 儲存記錄後，此值會自動以廣告網路上的帳戶所設定的貨幣填入。

**[!UICONTROL Time Zone]：**&#x200B;廣告商的時區。 儲存記錄後，此值會自動填入為廣告商的Search、Social和Commerce帳戶設定的時區。

**[!UICONTROL Login]：** （唯讀）用來登入帳戶的使用者帳戶。

**[!UICONTROL Account Synchronization and Management]> [!UICONTROL Account Enabled]：**&#x200B;搜尋、Social和Commerce會與帳戶同步行銷活動資料（若有支援），並針對產品組合中的行銷活動推送自動競標和/或行銷活動預算。

**[!UICONTROL Account Authentication]> [!UICONTROL Re authenticate]：** （在您編輯使用快顯視窗驗證的帳戶時可見）重新整理連線或更新帳戶許可權。 當重新驗證成功時，會自動儲存新的存取權杖。

## [!UICONTROL Setup Tracking]索引標籤

*不適用於[!DNL ChatGPT Ads]帳戶。 改為在[[!UICONTROL Enter Account Details]索引標籤](#account-details)上設定追蹤。*

<!-- This should be the name of the whole left side of options -- they're all enabled/disabled depending on whether you enable our tracking -->

**[!UICONTROL Search, Social, & Commerce Tracking]：**&#x200B;是否要使用Adobe Advertising轉換追蹤服務來啟用追蹤。 此方法會產生唯一的點選追蹤ID，並將使用者重新導向至Adobe Advertising伺服器以供追蹤，然後再傳送至使用者端的登陸頁面。 此方法有預設的追蹤選項，您可以選擇性地加以自訂，您也可以指定要附加至每個URL的引數。

若要啟用此功能，請開啟&#x200B;**[啟用追蹤]**。

>[!NOTE]
>
>* 如果您變更此設定，則必須重新產生帳戶的追蹤URL。
>* 行銷活動層級追蹤選項會覆寫帳戶層級設定。

**[!UICONTROL Tracking Type]：** （啟用搜尋、社交和Commerce追蹤時）將一般使用者重新導向至最終URL或目的地URL的方法。 選取的選項適用於帳戶或行銷活動中的所有競標單位。 預設帳戶層級設定繼承自廣告商的追蹤設定，而預設行銷活動層級設定繼承自帳戶設定。

* *[!UICONTROL Standard]：*&#x200B;若要將一般使用者重新導向至指定的URL。

* *[!UICONTROL Token]：*&#x200B;若要將一般使用者重新導向至URL，並將點選(`ef_id`)的搜尋、社交和Commerce ID記錄為查詢字串引數（用作Token）。 如果您要報告離線交易、希望Search、Social和Commerce與Adobe Analytics交換資料，或希望追蹤[!DNL Apple Safari]瀏覽器內發生的所有轉換，請選擇此選項。

>[!NOTE]
>
>* 如果您從[!UICONTROL Standard]切換至[!UICONTROL Token] （或反之），則必須重新產生帳戶的追蹤URL。
>* 您可以在行銷活動層級覆寫帳戶層級設定。

**[!UICONTROL Auto Update]：** （啟用搜尋、社交和Commerce追蹤時）將追蹤URL標準化，以便跨瀏覽器和伺服器相容。 搜尋、Social和Commerce會在下次同步期間自動將以下內容上傳到廣告網路：(a)追蹤範本的搜尋、Social和Commerce追蹤引數，以及附加至最終URL的相同引數，或(b)內嵌搜尋、Social和Commerce追蹤程式碼的新目的地URL。 對於具有[Adobe Advertising-Adobe Analytics整合](https://experienceleague.adobe.com/docs/advertising/integrations/analytics/overview.html?lang=zh-Hant)和伺服器端AMO ID (s_kwcid)設定的廣告商，上傳也包含您[!DNL Google Ads]和[!DNL Microsoft Advertising]帳戶的[AMO ID引數](/help/integrations/analytics/ids.md#amo-id)。 預設帳戶層級設定繼承自廣告商的追蹤設定。 您可以在行銷活動層級覆寫帳戶層級設定。

追蹤URL只會每天針對不同步的實體更新（亦即已新增的新實體和屬性已變更的現有實體）。 因此，如果您將現有廣告商/帳戶/促銷活動的此設定從「停用」變更為「啟用」，則不會為已同步的現有實體更新追蹤URL。 若要將追蹤新增至現有非同步實體的URL，請連絡您的Adobe客戶團隊，申請一次性手動同步程式。 自動上傳程式會處理日後的變更。

**[!UICONTROL URL Encoding]：** （啟用搜尋、社交和Commerce追蹤時；帳戶僅具有目的地URL）編碼一般使用者瀏覽器位址列中的基底URL （例如`%3D`而非`=`）：

**[!UICONTROL Tracking Level]：** （當搜尋、社交和Commerce追蹤已啟用時；可在帳戶和促銷活動層級使用；不適用於已啟用平行追蹤的廣告網路）將重新導向及附加引數新增至相關URL，以追蹤點按次數和收入的層級：

* *[!UICONTROL Keyword]：*&#x200B;只追蹤關鍵字層級的資料。 [!DNL Yandex]無法使用。

* *[!UICONTROL Ad]：*&#x200B;只追蹤廣告層級的資料。 [!DNL Naver]無法使用。

* *[!UICONTROL Keyword and Ad]：*&#x200B;若要同時追蹤關鍵字和廣告層級的資料。 [!DNL Naver]和[!DNL Yandex]無法使用。

**[!UICONTROL Landing Page Suffix]** （僅限[!DNL Google Ads]和[!DNL Microsoft Advertising]帳戶；選擇性）任何要附加至要追蹤資訊之最終URL結尾的引數；包含您的企業必須追蹤的所有引數。

範例： `param1=value1&param2=value2`

使用Adobe Advertising點選追蹤的帳戶必須在尾碼中包含廣告網路的點選識別碼（[!DNL Microsoft Advertising]為`msclkid`； Google為`gclid`）。 具有Adobe Analytics整合的帳戶必須使用AMO ID引數（以`s_kwcid`開頭）。 如果帳戶具有伺服器端AMO ID實作，則當使用者按一下廣告時，引數會自動新增；否則，您必須在此處手動新增。 檢視 [!DNL Google Ads]&#x200B;[&#128279;](/help/search-social-commerce/tracking/formats-click-tracking-google.md)的[必要尾碼格式和 [!DNL Microsoft Advertising]](/help/search-social-commerce/tracking/formats-click-tracking-microsoft.md)的必要尾碼格式。

>[!NOTE]
>
>* [!UICONTROL Auto Update]追蹤設定未更新此欄位。
>* 較低層級的最終URL尾碼會覆寫帳戶層級的尾碼。 為方便維護，除非需要對個別帳戶元件進行不同追蹤，否則請僅使用帳戶層級的尾碼。 若要在廣告群組層級或更低層級設定尾碼，請使用廣告網路的編輯器。

**帳戶追蹤URL**： （僅限[!DNL Google Ads]、[!DNL LY Ads]和[!DNL Microsoft Advertising]帳戶；選擇性）帳戶的預設追蹤範本，會指定所有離登陸網域重新導向和追蹤引數，並將最終/登陸頁面URL內嵌在引數中。 範例： `{lpurl}?source={network}&id=5`或`http://www.trackingservice.example.com/?url={lpurl}?source={network}&id=5`以包含重新導向。

* 若要內嵌最終URL：

  * （僅限[!DNL Google Ads]和[!DNL Microsoft Advertising]）如需表示追蹤範本中最終URL的引數清單，請參閱[[!DNL Google Ads] 檔案](https://support.google.com/google-ads/answer/6305348)中「可用的[!DNL ValueTrack]引數」一節中的（[!DNL Microsoft Advertising]僅限） [[!DNL Microsoft Advertising] 檔案](https://help.ads.microsoft.com/#apex/3/en/56799)或（[!DNL Google Ads]僅限）「追蹤範本」引數。

  * （僅限[!DNL LY Ads]）使用引數`!{lpurl}`來指示登陸頁面URL。

* 您可以選擇加入URL引數以及針對促銷活動定義的任何自訂引數，以&amp;分隔，例如`{lpurl}?matchtype={matchtype}&device={device}`。

* 您可以選擇新增第三方重新導向和追蹤。

* 當行銷活動設定包含&quot;[!UICONTROL EF Redirect]&quot;和&quot;[!UICONTROL Auto Upload]&quot;時，搜尋、社交和Commerce會在您儲存記錄時自動為其自己的重新導向和追蹤代碼加上前置詞。

>[!NOTE]
>
>* 對於[!DNL Google Ads]，請避免使用巨集，這些巨集不會取代來自啟用平行追蹤之來源的點按。 如果廣告商必須使用巨集，Adobe帳戶團隊會與客戶支援或實作團隊合作來新增巨集。
>* 最精細層級的追蹤範本會覆寫所有較高層級的值。 例如，如果帳戶設定和關鍵字設定都包含值，則會套用關鍵字值。
>* 如果您在廣告、網站連結或關鍵字層級更新追蹤範本，則會重新提交相關廣告以供檢閱。 您可以在帳戶、行銷活動或廣告群組層級更新追蹤範本，無需重新提交廣告進行核准。

## [!UICONTROL Set up Adobe Analytics]索引標籤 {#adobe-analytics}

這些設定可供具有[[!DNL Adobe Analytics for Advertising] 整合](/help/integrations/analytics/overview.md)的廣告商使用。

**[!UICONTROL Adobe Analytics Report Suite]：** （選用）一或多個Analytics報表套裝，Search、Social和Commerce會將其從廣告網路收集到的資料（包括帳戶的實體分類和點選資料）傳送至這些報表套裝。 此功能僅適用於支援的廣告網路。<!-- What are the repercussions of changing the suites? Timing of updated data? -->

針對[!DNL ChatGPT Ads]帳戶，選取要接收行銷活動資料的報表套裝，並在[[!UICONTROL Enter Account Details]索引標籤](#account-details)上開啟&#x200B;**[!UICONTROL Enable Tracking]**。

若要讓資料顯示在報表套裝中，(a)必須為帳戶設定伺服器端AMO ID功能，或(b)必須啟用&quot;[!UICONTROL Enable Advertising reporting in Analytics]&quot;的廣告商層級設定。 此外，廣告商的[!DNL Analytics]帳戶必須設定為從Search、Social和Commerce接收資料。 如需詳細資訊，請聯絡您的Adobe客戶團隊。

**[!UICONTROL Adobe Analytics Conversion Reporting]： [!UICONTROL Enable conversion reporting in Adobe Analytics]：** （[!DNL Meta Ads]個帳戶；選擇性）將[AMO ID (s_kwcid)追蹤引數](/help/search-social-commerce/tracking/amo-id-tracking-parameter.md)附加至行銷活動中的所有廣告。 引數可讓Adobe Analytics將轉換與指定報表套裝中的Meta Ads促銷活動建立關聯，以及實體分類和點選資料。

>[!MORELIKETHIS]
>
>* [關於廣告網路帳戶](../ad-network-account-about.md)
>* [管理商家中心帳戶](/help/search-social-commerce/set-up/manager-account-manage.md)
>* [更新 [!DNL Google Ads] 帳戶的s_kwcid追蹤代碼](/help/search-social-commerce/legacy-ui/campaign-management/accounts/update-amo-id-google.md)
