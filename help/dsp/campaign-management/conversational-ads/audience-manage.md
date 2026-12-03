---
title: 管理[!DNL ChatGPT Ads]的自訂對象
description: 瞭解如何建立和刪除ChatGPT Ads行銷活動的客戶清單對象。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 0%
---
# 管理[!DNL ChatGPT Ads]的自訂對象

*Beta功能*

從客戶清單建立自訂對象，以在[!DNL ChatGPT Ads]行銷活動中定位或排除人員。 這些對象屬於選取的[對話式廣告帳戶](account-manage.md)，並與您的一般DSP對象分開管理。

[!UICONTROL Conversational Ads Beta] > [!UICONTROL Audiences]檢視會列出每個對象的狀態、相符使用者計數、說明和對象ID。 相符的使用者計數會顯示為範圍，而非您上傳的識別碼數量。

## 建立自訂對象 {#audience-create}

建立對象後，就無法再編輯對象。 若要使用其他客戶清單，請建立新對象並更新[行銷活動目標定位](campaign-manage.md#campaign-settings)。

### 準備對象檔案

使用最多500 MB的非空白CSV或TXT檔案。 支援的識別碼包括原始或SHA-256雜湊電子郵件地址和電話號碼，以及原始Android廣告ID (GAID)。

* **CSV：**&#x200B;包含可識別每欄資料的標題。 支援的標頭是`email`、`phone_number`、`phone`、`email_sha256`、`phone_number_sha256`和`gaid`。

* **TXT：**&#x200B;每行包含一個識別碼。 上傳檔案時，您將選取識別碼型別。

### 上傳清單並建立對象

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子功能表中，按一下&#x200B;**[!UICONTROL Audiences]**。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 按一下&#x200B;**[!UICONTROL Create audience]**。

1. 輸入&#x200B;**[!UICONTROL Audience name]**&#x200B;和選用的&#x200B;**[!UICONTROL Description]**。

1. 針對&#x200B;**[!UICONTROL Audience file]**，按一下&#x200B;**[!UICONTROL Choose file]**，然後尋找並選取檔案。

1. （僅限TXT檔案） Select **[!UICONTROL Identifier type]**： *電子郵件*、*電話*、*Android廣告ID (GAID)*、*雜湊電子郵件(SHA-256)*&#x200B;或&#x200B;*雜湊電話(SHA-256)*。

1. 閱讀連結的隱私權原則，然後選取&#x200B;**[!UICONTROL I agree to these privacy policies.]**。

1. 按一下&#x200B;**[!UICONTROL Create audience]**。

處理可能需要一些時間。 按一下&#x200B;**[!UICONTROL Refresh]**&#x200B;以更新對象狀態和相符的使用者計數。 如果建立時間比平常長，請在幾分鐘後再次檢視清單，然後再嘗試建立對象。

### 在行銷活動中使用對象 {#audience-eligibility}

在[行銷活動設定](campaign-manage.md#campaign-settings)中使用[!UICONTROL Include audience]和[!UICONTROL Exclude audience]欄位：

* **包含：**&#x200B;對象必須準備就緒，且至少有25,000個相符的使用者。

* **排除：**&#x200B;對象必須準備就緒，但沒有最低的相符使用者計數。

無法選取仍在處理、處理失敗或沒有相符使用者的對象。 您不能同時包含和排除相同的對象。

## 刪除自訂對象 {#audience-delete}

正在刪除在[!DNL OpenAI]中的對象封存。 您無法復原動作。

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子功能表中，按一下&#x200B;**[!UICONTROL Audiences]**。

1. 在右上角，選取廣告商和[!DNL ChatGPT Ads]帳戶。

1. 在對象的&#x200B;**[!UICONTROL Actions]**&#x200B;欄中，按一下&#x200B;**[!UICONTROL ...]>[!UICONTROL Delete]**。

1. 在確認訊息中，按一下&#x200B;**[!UICONTROL Delete audience]**。

>[!MORELIKETHIS]
>
>* 在DSP[&#128279;](about.md)中關於 [!DNL ChatGPT Ads] 
>* [管理對話式廣告行銷活動](campaign-manage.md)
>* [管理對話式廣告帳戶](account-manage.md)
