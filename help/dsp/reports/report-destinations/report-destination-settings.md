---
title: 報表目的地設定
description: 按目的地型別檢視報表目的地所需的詳細資料。
feature: DSP Custom Reports
exl-id: 1437ceea-111a-4c2e-a439-037b3a35865c
TQID: 'https://experienceleague.adobe.com/VB5UY9vm147LQJMKKyGOlhZdNcq6mVDYTT0Ef4RcwVs'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
  - id: e8b92199-d82f-4b20-9fc3-ffe694f93ce5
    internal-label: Planner
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d5a6146a6904947286f570f9acf0566b21d5b909
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---
# 報表目的地設定

非電子郵件報告目的地所需的詳細資訊因目的地型別而異。

>[!NOTE]
>
> 您也可以將自訂報表傳送給不需要已儲存報表目的地的電子郵件收件者。 您可以在報表設定中指定電子郵件收件者，而非已儲存的目標。

## [!UICONTROL FTP]

**[!UICONTROL Name]：**&#x200B;可協助您識別目的地的名稱。

**[!UICONTROL Server]：**&#x200B;伺服器的主機名稱。

**[!UICONTROL Port]：**&#x200B;伺服器上要使用的連線埠號碼。 預設值為&#x200B;*[!UICONTROL 21]*。

**[!UICONTROL Username]：**&#x200B;要登入伺服器的使用者名稱。

**[!UICONTROL Password]：**&#x200B;登入伺服器的密碼。

**[!UICONTROL Path (Optional)]：**&#x200B;檔案上傳到的伺服器路徑。

## [!UICONTROL FTP SSL]

**[!UICONTROL Name]：**&#x200B;可協助您識別目的地的名稱。

**[!UICONTROL Server]：**&#x200B;伺服器的主機名稱。

**[!UICONTROL Port]：**&#x200B;伺服器上要使用的連線埠號碼。 預設值為&#x200B;*[!UICONTROL 21]*。

**[!UICONTROL Username]：**&#x200B;要登入伺服器的使用者名稱。

**[!UICONTROL Password]：**&#x200B;登入伺服器的密碼。

**[!UICONTROL Path (Optional)]：**&#x200B;檔案上傳到的伺服器路徑。

## [!UICONTROL Google Sheets] {#google-sheets}

**[!UICONTROL Name]：**&#x200B;可協助您識別目的地的名稱。

**[!UICONTROL GCP Key (JSON content)]：**&#x200B;用於報告傳遞的[!DNL Google Cloud]服務帳戶的完整JSON金鑰內容，而非檔案名稱或路徑。 金鑰必須是[!DNL Google]接受的有效服務帳戶金鑰。 當您儲存目的地時，DSP會使用[!DNL Google]驗證金鑰，但不會檢查報表目標試算表或工作表的存取權。

展開&#x200B;**[!UICONTROL How to create a GCP key]**&#x200B;以取得啟用[!DNL Google Sheets API]、建立服務帳戶、下載其JSON金鑰，以及以&#x200B;*[!UICONTROL Editor]*&#x200B;形式與服務帳戶共用試算表的指示。

使用服務帳戶電子郵件地址（JSON索引鍵中的`client_email`值）共用每個目標試算表，並授予編輯許可權。 如果您將金鑰取代為其他服務帳戶的憑證，則授予新服務帳戶存取連結報表使用的所有試算表的許可權。

如果金鑰遭拒，請檢查JSON內容是否完整，並詢問您的[!DNL Google Cloud]管理員金鑰是否已停用、刪除或撤銷。 如果[!DNL Google]驗證逾時或無法使用，請再次嘗試儲存。

>[!IMPORTANT]
>
>JSON金鑰包含私人憑證。 請勿將其納入報表、試算表或熒幕擷取畫面中。

目的地只會儲存認證。 在[報表設定](/help/dsp/reports/report-settings.md#google-sheets-delivery)中指定目標試算表和工作表。 如需在[!DNL Google Data Studio]個儀表板中使用已傳遞資料的完整工作流程，請參閱「[在Google Data Studio中使用自訂報表資料](/help/dsp/reports/report-google-data-studio.md)」。

## [!UICONTROL S3]

**[!UICONTROL Name]：**&#x200B;可協助您識別目的地的名稱。

**[!UICONTROL S3 Bucket URL]：**&#x200B;報告上傳至的[!DNL Amazon Simple Storage Service] (S3)貯體上的資料夾完整路徑。 範例： `s3://dsp_account/reports`

**[!UICONTROL Access Key ID]：** ([!DNL Amazon S3])貯體的存取金鑰識別碼（由[!DNL Amazon]提供）。

**[!UICONTROL Secret Access Key]：** ([!DNL Amazon S3])貯體的秘密存取金鑰（由[!DNL Amazon]提供）。

## [!UICONTROL SFTP]

**[!UICONTROL Name]：**&#x200B;可協助您識別目的地的名稱。

**[!UICONTROL Server]：**&#x200B;伺服器的主機名稱。

**[!UICONTROL Port]：**&#x200B;伺服器上要使用的連線埠號碼。 預設值為&#x200B;*[!UICONTROL 21]*。

**[!UICONTROL Username]：**&#x200B;要登入伺服器的使用者名稱。

**[!UICONTROL Password]：**&#x200B;登入伺服器的密碼。

**[!UICONTROL Path (Optional)]：**&#x200B;檔案上傳到的伺服器路徑。

>[!MORELIKETHIS]
>
>* [關於報告目的地](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [建立報告目的地](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [編輯[!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [刪除報告目的地](/help/dsp/reports/report-destinations/report-destination-delete.md)
