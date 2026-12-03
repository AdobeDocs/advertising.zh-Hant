---
title: 管理[!DNL ChatGPT Ads]個對話式廣告行銷活動
description: 瞭解如何建立和管理[!DNL ChatGPT Ads]行銷活動、廣告群組和聊天卡廣告，這是一項Beta版功能，可在AI助理對話中放置廣告。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '1660'
ht-degree: 0%
---
# 管理[!DNL ChatGPT Ads]對話式廣告行銷活動、廣告群組和廣告

*Beta功能*

在[對話式廣告帳戶](account-manage.md)中管理[!DNL ChatGPT Ads]行銷活動、廣告群組和聊天卡廣告。

當月月底您的其他發票中有[!DNL ChatGPT Ads]個使用量需要付費。 如有計費問題，請聯絡您的Adobe客戶團隊。

## [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns]檢視 {#campaign-views-about}

[!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns]檢視包含三個索引標籤： [!UICONTROL Campaigns]、[!UICONTROL Ad Groups]和[!UICONTROL Ads]。 每個索引標籤都會列出所選帳戶的促銷活動、廣告群組或廣告，以及所選日期範圍的績效資料。 行銷活動、廣告群組和廣告層級的效能資料包含[!UICONTROL Impressions]、[!UICONTROL Clicks]、[!UICONTROL Conversions]、[!UICONTROL Media Cost]、[!UICONTROL Total Cost]、[!UICONTROL CTR]、[!UICONTROL Avg CPC]和[!UICONTROL Avg CPM]。

[!UICONTROL Media Cost]是媒體支出。 [!UICONTROL Total Cost]包括媒體支出、[!DNL Adobe]技術費用及預估稅金。 成本值使用[!DNL ChatGPT Ads]帳戶的貨幣。

### 可用動作

<!-- * [Refresh information about your campaigns](#refresh) -- Add topic below. -->

* [建立](#campaign-create)或[編輯](#campaign-edit)行銷活動

* [建立](#ad-group-create)或[編輯](#ad-group-edit)現有行銷活動的廣告群組

* [建立](#ad-create)或[編輯](#ad-edit)現有廣告群組的廣告

* [啟動或暫停行銷活動、廣告群組或廣告](#pause-activate)

* [封存行銷活動、廣告群組或廣告](#archive)

* [從行銷活動向下展開至廣告群組和廣告](#drill-down)

* [重新整理行銷活動、廣告群組或廣告清單](#refresh)

## 行銷活動

### 建立[!DNL ChatGPT Ads]對話式廣告行銷活動 {#campaign-create}

建立行銷活動時，您可以選擇建立其第一個廣告群組和廣告。 每個步驟會在您按一下&#x200B;**[!UICONTROL Next]**&#x200B;後立即建立該實體，因此您無法返回上一個步驟 — 如果您之後需要變更某些專案，請在精靈關閉後加以編輯。

針對具有[!UICONTROL Conversions]目標的行銷活動，請先為帳戶[建立轉換事件](conversion-event-create.md)。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子功能表中，按一下「**[!UICONTROL Campaigns]**」標籤。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 按一下右上角的&#x200B;**[!UICONTROL Create]>[!UICONTROL Campaign]**。

1. 指定[行銷活動設定](#campaign-settings)。

1. 按一下&#x200B;**[!UICONTROL Next]**&#x200B;以儲存行銷活動設定。

1. 執行下列任一項作業：

   * 如果您不想要建立行銷活動的廣告群組，請按一下&#x200B;**[!UICONTROL Close]**。

     >[!TIP]
     >
     >若要稍後建立廣告群組或廣告，請參閱&quot;[建立廣告群組](#ad-group-create)&quot;或&quot;[建立廣告](#ad-create)&quot;。

   * （選用）建立廣告群組：

     1. 指定[廣告群組設定](#ad-group-settings)。

     1. 按一下&#x200B;**[!UICONTROL Next]**&#x200B;儲存廣告群組設定。

     1. （選擇性）如果您不想為行銷活動建立廣告，請按一下&#x200B;**[!UICONTROL Close]**。

   * （建立廣告群組後為選用）建立廣告：

     1. 指定[廣告設定](#ad-settings)。

     1. 按一下&#x200B;**[!UICONTROL Create ad]**。

### 編輯[!DNL ChatGPT Ads]對話式廣告行銷活動設定 {#campaign-edit}

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在左側的子功能表中，按一下&#x200B;**[!UICONTROL Campaigns]**。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. （如有必要）在資料表上方，按一下&#x200B;**[!UICONTROL Campaigns]**&#x200B;標籤。

1. 將游標停留在資料列上，然後按一下&#x200B;**[!UICONTROL ...]>[!UICONTROL Edit]**。

1. 編輯[行銷活動設定](#campaign-settings)。

1. 按一下&#x200B;**[!UICONTROL Save]**。

### [!DNL ChatGPT Ads]對話式廣告行銷活動設定 {#campaign-settings}

**[!UICONTROL Campaign name]：**&#x200B;促銷活動的唯一名稱。 名稱必須至少包含三個字元。

**[!UICONTROL Campaign type]：** （唯讀） *Standard*&#x200B;是唯一可用的型別。

**[!UICONTROL Objective]：**&#x200B;促銷活動要聚焦的量度： *達到*、*點按*，或&#x200B;*轉換*。 目標決定可用的[廣告群組競標策略](#ad-group-settings)。 您無法在建立行銷活動後變更目標。

**[!UICONTROL Billing event]：** （僅具有[!UICONTROL Conversions]目標的行銷活動）收費方式： *點按數(CPC)* （預設）或&#x200B;*曝光數(CPM)*。 建立行銷活動後，您無法變更計費事件。 具有[!UICONTROL Reach]目標的行銷活動會針對曝光數計費，而具有[!UICONTROL Clicks]目標的行銷活動會針對點按計費。

**[!UICONTROL Conversion event]**&#x200B;或&#x200B;**[!UICONTROL Conversion events]：**&#x200B;要用於行銷活動的帳戶[轉換事件](conversion-event-create.md)：

* 具有[!UICONTROL Conversions]目標的行銷活動需要最佳化一個事件。 建立行銷活動後，就無法變更事件。

* 具有[!UICONTROL Reach]或[!UICONTROL Clicks]目標的行銷活動可選擇追蹤多個事件。 您稍後可以變更選取的事件。

**[!UICONTROL Enable Tracking]：**&#x200B;是否要為行銷活動啟用登入頁面尾碼型追蹤。 新行銷活動預設使用[帳戶的追蹤設定](account-manage.md#account-settings)。 您可以變更個別行銷活動的追蹤設定。

當您啟用追蹤時，DSP會管理其傳送至[!DNL OpenAI]之登陸頁面尾碼中的`ef_id`追蹤引數。 對於與Adobe Analytics整合的帳戶，DSP也會管理AMO ID (`s_kwcid`)引數。 針對Adobe Analytics測量，您可以確認在[帳戶設定](account-manage.md#account-settings)中將[!DNL ChatGPT Ads]帳戶資料傳送至的[!DNL Analytics]報表套裝。

[!UICONTROL Enable Tracking]設定與[!DNL OpenAI]追蹤畫素和轉換事件不同。

**[!UICONTROL Landing page suffix]：** （選用）附加至登陸頁面URL的其他引數，例如`utm_source=chatgpt&utm_medium=cpc`。 輸入引數為`key=value`對，以`&`分隔，不含前置`?`或`&`，不含空格。

**[!UICONTROL Locations]：** （選用）要鎖定的一或多個國家、州或城市。 若要鎖定所有支援的位置（不包括任何排除專案），請將此設定留空。 若要尋找位置，請在名稱中輸入至少兩個字元，然後在搜尋結果中選取位置。

**[!UICONTROL Excluded locations]：** （選用）您不想執行廣告的一或多個國家、州或城市。 以與[!UICONTROL Locations]相同的方式搜尋及選取位置。

**[!UICONTROL Platforms]：**&#x200B;執行廣告的平台： *Android應用程式*、*Android網頁*、*案頭網頁*、*iOS應用程式*&#x200B;以及&#x200B;*iOS網頁*。 預設會選取所有平台。 Select至少一個平台。

**[!UICONTROL Include audience]：** （選用）要鎖定的一或多個[自訂對象](audience-manage.md)。 只能包含具有至少25,000個相符使用者的就緒受眾。

**[!UICONTROL Exclude audience]：** （選用）要排除的一或多個[自訂對象](audience-manage.md)。 對象必須準備就緒，但沒有排除專案的最低相符使用者計數。 您不能同時包含和排除相同的對象。

**[!UICONTROL Budget type]：** *每日預算*&#x200B;或&#x200B;*期限預算*。

**[!UICONTROL Budget]：**&#x200B;指定預算型別的預算（以帳戶的幣別表示）。 值必須大於零(0)。

**[!UICONTROL Start date]：**&#x200B;行銷活動開始的日期（以帳戶的時區表示）。

**[!UICONTROL Set an end date]：** （選用）可讓您指定行銷活動的結束日期。 選取此選項時，請指定&#x200B;**[!UICONTROL End date]**。

## 廣告群組

### 為現有的行銷活動建立[!DNL ChatGPT Ads]廣告群組 {#ad-group-create}

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子功能表中，按一下「**[!UICONTROL Campaigns]**」標籤。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 按一下右上角的&#x200B;**[!UICONTROL Create]>[!UICONTROL Ad Group]**。

1. 指定[廣告群組設定](#ad-group-settings)，包括父促銷活動。

1. 按一下&#x200B;**[!UICONTROL Create ad group]**。

## 編輯[!DNL ChatGPT Ads]廣告群組 {#ad-group-edit}

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在左側的子功能表中，按一下&#x200B;**[!UICONTROL Campaigns]**。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 在資料表上方，按一下&#x200B;**[!UICONTROL Ad Groups]**&#x200B;標籤。

1. 將游標停留在資料列上，然後按一下&#x200B;**[!UICONTROL ...]>[!UICONTROL Edit]**。

1. 編輯[廣告群組](#ad-group-settings)設定。

1. 按一下&#x200B;**[!UICONTROL Save]**。

### [!DNL ChatGPT Ads]廣告群組設定 {#ad-group-settings}

**[!UICONTROL Parent campaign]：** （僅現有行銷活動的廣告群組）廣告群組所屬的行銷活動。

**[!UICONTROL Ad group name]：**&#x200B;廣告群組的唯一名稱。 名稱必須至少包含三個字元。

**[!UICONTROL Bid strategy]：** （僅具有[!UICONTROL Clicks]或[!UICONTROL Conversions]目標的行銷活動）競標設定方式：

* **[!UICONTROL Autobid]：** （新廣告群組的預設值）在行銷活動預算內，根據行銷活動目標自動設定競標，以取得最多點按次數或轉換次數。

* **[!UICONTROL Target CPC]：** （僅具有[!UICONTROL Clicks]目標的行銷活動）最佳化為每次點按的平均成本。

* **[!UICONTROL Target CPA]：** （僅具有[!UICONTROL Conversions]目標的行銷活動）最佳化成每次轉換的平均成本。

使用手動最高競價的現有廣告群組也會顯示[!UICONTROL Manual: Max bid]。 競標金額是唯讀的，除非您切換為[!UICONTROL Autobid]、[!UICONTROL Target CPC]或[!UICONTROL Target CPA] （如適用），否則會保留。

**[!UICONTROL Target CPC]**&#x200B;或&#x200B;**[!UICONTROL Target CPA]：** （當您選取目標競標策略時）您要以帳戶的貨幣支付每次點按或轉換的平均金額。 值必須大於零(0)。 個別點按或轉換的成本可能高於或低於目標；目標不是最高出價。

**[!UICONTROL Maximum CPM bid]：** （僅具有[!UICONTROL Reach]目標的行銷活動）您以帳戶的貨幣支付的1,000次曝光次數的最大金額。 值必須大於零(0)。 較高的出價可能會贏得更多拍賣。

**[!UICONTROL Context hints]：** （選擇性）與您產品或服務相關的交談、主題或關鍵字的說明。 這些提示會指導比對，但並非完全符合目標規則。

## 廣告

### 為現有的廣告群組建立[!DNL ChatGPT Ads]聊天卡廣告 {#ad-create}

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子功能表中，按一下「**[!UICONTROL Campaigns]**」標籤。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 按一下右上角的&#x200B;**[!UICONTROL Create]>[!UICONTROL Ad]**。

1. 指定[廣告設定](#ad-settings)，包括父行銷活動和廣告群組。

1. 按一下&#x200B;**[!UICONTROL Create ad]**。

## 編輯[!DNL ChatGPT Ads]聊天卡廣告 {#ad-edit}

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在左側的子功能表中，按一下&#x200B;**[!UICONTROL Campaigns]**。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 在資料表上方，按一下&#x200B;**[!UICONTROL Ads]**&#x200B;標籤。

1. 將游標停留在資料列上，然後按一下&#x200B;**[!UICONTROL ...]>[!UICONTROL Edit]**。

1. 編輯[ad](#ad-settings)設定。

1. 按一下&#x200B;**[!UICONTROL Save]**。

### [!DNL ChatGPT Ads]聊天卡廣告設定 {#ad-settings}

**[!UICONTROL Parent campaign]**&#x200B;和&#x200B;**[!UICONTROL Parent ad group]：** （僅現有廣告群組中的廣告）廣告所屬的行銷活動和廣告群組。

**[!UICONTROL Ad name]：**&#x200B;廣告的唯一名稱。 名稱必須至少包含三個字元。

**[!UICONTROL Ad URL (Link)]：**&#x200B;登陸頁面URL，從`http://`或`https://`開始。

**[!UICONTROL Title (headline)]：**&#x200B;廣告標題。 標題必須介於3到50個字元之間。 **注意：**&#x200B;某些位置型別的標題可能會被截斷。

**[!UICONTROL Description]：**&#x200B;廣告內文。 說明必須介於3到100個字元之間。

**[!UICONTROL Ad image]：**&#x200B;要包含在廣告中的JPG或PNG影像。 若要上傳影像，請按一下（新廣告） **[!UICONTROL Upload image (PNG/JPG)]**&#x200B;或&#x200B;**[!UICONTROL Change image]**，然後在您的裝置或網路上尋找並選取檔案。

**[!UICONTROL Preview]：**&#x200B;根據廣告設定的廣告預覽。

## 啟動或暫停[!DNL ChatGPT Ads]行銷活動、廣告群組或廣告 {#pause-activate}

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在左側的子功能表中，按一下&#x200B;**[!UICONTROL Campaigns]**。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 在&#x200B;**[!UICONTROL Campaigns]**、**[!UICONTROL Ad Groups]**&#x200B;或&#x200B;**[!UICONTROL Ads]**&#x200B;索引標籤上，尋找列。

1. 在&#x200B;**[!UICONTROL Active]**&#x200B;欄中，執行下列任一項作業：

   * 若要啟動暫停的專案，請開啟切換按鈕（向右）。

   * 若要暫停作用中專案，請關閉切換按鈕（向左）。

## 封存[!DNL ChatGPT Ads]行銷活動、廣告群組或廣告 {#archive}

封存會從[!UICONTROL Conversational Ads]檢視中永久移除行銷活動、廣告群組或廣告。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在左側的子功能表中，按一下&#x200B;**[!UICONTROL Campaigns]**。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 在&#x200B;**[!UICONTROL Campaigns]**、**[!UICONTROL Ad Groups]**&#x200B;或&#x200B;**[!UICONTROL Ads]**&#x200B;索引標籤上，將游標停留在資料列上，然後按一下&#x200B;**[!UICONTROL ...]>[!UICONTROL Archive]**。

## 從[!DNL ChatGPT Ads]個行銷活動向下展開至廣告群組和廣告 {#drill-down}

* 按一下行銷活動列，僅在&#x200B;**[!UICONTROL Ad Groups]**&#x200B;索引標籤上檢視其廣告群組，或按一下廣告群組列，僅在&#x200B;**[!UICONTROL Ads]**&#x200B;索引標籤上檢視其廣告。

若要移除篩選器並檢視檢視中的所有列，請按一下資料表格上方篩選器中的&#x200B;**X**。

## 重新整理行銷活動、廣告群組或廣告清單 {#refresh}

若其他使用者已進行變更或新增，則重新顯示促銷活動、廣告群組或廣告清單。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在&#x200B;**[!UICONTROL Campaigns]**、**[!UICONTROL Ad Groups]**&#x200B;或&#x200B;**[!UICONTROL Ads]**&#x200B;檢視中，按一下資料表上方的&#x200B;**[!UICONTROL Refresh]**。

>[!MORELIKETHIS]
>
>* 在DSP[&#128279;](about.md)中關於 [!DNL ChatGPT Ads] 
>* [管理對話式廣告帳戶](account-manage.md)
>* [建立轉換事件](conversion-event-create.md)
>* [管理自訂對象](audience-manage.md)
>* [檢視變更記錄](change-history-view.md)
