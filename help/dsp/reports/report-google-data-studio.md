---
title: 在[!DNL Google Data Studio]中使用自訂報告資料
description: 瞭解如何將DSP自訂報告資料傳遞至[!DNL Google Sheets]，以便在[!DNL Google Data Studio]中使用。
feature: DSP Custom Reports
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '491'
ht-degree: 0%
---
# 在[!DNL Google Data Studio]中使用自訂報告資料

您可以將DSP自訂報告資料傳送至[!DNL Google Sheets]，並在[!DNL Google Data Studio]中使用原生[!DNL Google Sheets]聯結器來建立儀表板。 DSP會將報表資料傳送至試算表；[!DNL Google Data Studio]會讀取試算表，而非直接連線至DSP。

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied workflow specifies replacement rather than appending; the delivery implementation wasn't found for independent verification. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

[!UICONTROL Household Conversions]報告不支援[!DNL Google Sheets]目的地。

## 先決條件

* [!DNL Google Cloud]服務帳戶具有有效的JSON金鑰和編輯目標試算表的許可權。 檢視「[報告目的地設定](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)」中的「[!UICONTROL Google Sheets]目的地設定」。
* 報表資料的現有[!DNL Google Sheets]試算表和工作表。
* 使用可讀取試算表的[!DNL Google]帳戶存取[!DNL Google Data Studio]。

使用專用工作表進行DSP傳遞。 將擴充資料與公式保留在個別的工作表中，且不要將不同的報表設定為寫入相同的工作表。

## 設定報告傳遞

1. 依照「[建立報表目的地](/help/dsp/reports/report-destinations/report-destination-create.md)」中的程式，使用服務帳戶的&#x200B;**[!UICONTROL GCP Key (JSON content)]**&#x200B;來建立[!DNL Google Sheets]目的地。 檢視[認證需求](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)。

1. 請依照&quot;[建立自訂報表](report-create.md)&quot;中的程式來設定報表資料並排程傳送。 Select **[!UICONTROL Google Sheets]**&#x200B;作為&#x200B;**[!UICONTROL Destination Type]**，從&#x200B;**[!UICONTROL GCP Key]**&#x200B;中選擇已儲存的目的地，並輸入&#x200B;**[!UICONTROL Spreadsheet ID]**&#x200B;和&#x200B;**[!UICONTROL Sheet Name]**。 如需欄位需求，請參閱[傳遞設定](report-settings.md)。

1. 報表執行後，確認試算表中可以使用預期的資料。

每次傳送都會取代目標工作表中的現有報表資料，而非附加新列。

## 將試算表連線至[!DNL Google Data Studio]

若要在[!DNL Google Data Studio]中建立儀表板和視覺效果，請依照[連線至Google工作表](https://docs.cloud.google.com/data-studio/connect-to-google-sheets)中的[!DNL Google]指示，將[!DNL Google Data Studio]連線至DSP報表傳送設定中設定的工作表。

建立儀表板之前，請檢查傳送的DSP輸出。 如果報表說明列（例如報表名稱或層代時間戳記）出現在欄標題上方，則請將這些列置於聯結器的資料範圍之外。 確認在資料來源中正確解譯DSP日期和量度。

DSP報表產生與[!DNL Google Data Studio]資料新鮮度是分開的。 DSP報表排程可控制何時將新資料傳遞至試算表；並不保證開啟的控制面板會立即顯示新資料。

## 疑難排解

* **無法儲存目的地：**&#x200B;請檢查[服務帳戶金鑰需求](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)。
* **未列出已儲存的目的地：**&#x200B;請檢查[[!UICONTROL GCP Key]設定](report-settings.md#google-sheets-delivery)，瞭解帳戶需求與重新整理清單的指示。
* **試算表未更新：**&#x200B;請檢查報表狀態、試算表ID和正確的工作表名稱。 確認工作表仍然存在，且服務帳戶仍具有編輯試算表的許可權。 如果您還是沒有收到預期的資料，請聯絡您的Adobe客戶團隊。
* **儀表板顯示較舊的資料：**&#x200B;請先檢查試算表中最新的資料，然後再調查[!DNL Google Data Studio]中的資料來源新鮮度設定。
* **日期或量度的欄位型別不正確：**&#x200B;請檢查[!DNL Google Data Studio]中的來源值和欄位型別。 保持報表的欄名稱及順序與控制面板的資料來源一致。
* **服務帳戶金鑰變更：**&#x200B;使用[已更新的認證](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)，按照「[編輯報告目的地](/help/dsp/reports/report-destinations/report-destination-edit.md)」中的程式進行。

>[!MORELIKETHIS]
>
>* [關於自訂報告](report-about.md)
>* [自訂報告設定](report-settings.md)
>* [關於報告目的地](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [報告目的地設定](/help/dsp/reports/report-destinations/report-destination-settings.md)
