---
title: 關於報表目的地
description: 瞭解如何管理自訂報告的傳送位置。
feature: DSP Custom Reports
exl-id: f1cc7a0d-13cb-4a27-816b-897f373984a6
TQID: 'https://experienceleague.adobe.com/l9Fbughu2gYhR6rZujlWI0NNXtvMXtk3flVcmYZTceQ'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '223'
ht-degree: 3%
---
# 關於報表目的地

您可以建立和管理自訂報告的傳遞位置，稱為&#x200B;*[!DNL report destinations]*。 設定報表目的地後，您可以將每個自訂報表設定為傳送到單一目的地型別的一個或多個位置。 儲存報表後，您就無法變更目的地型別。

## 可用[!UICONTROL Destination Types]

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL （測試版）
* [!DNL Google Sheets]：儲存的目的地包含服務帳戶認證。 每個報表會分別指定其目標試算表和工作表，而報表表單會接受一個使用中的目標。 若要在[!DNL Google Data Studio]個儀表板中使用傳送的資料，請參閱「[在Google Data Studio中使用自訂報表資料](/help/dsp/reports/report-google-data-studio.md)」。
* SFTP

>[!NOTE]
>
> 您也可以將自訂報表傳送給不需要已儲存報表目的地的電子郵件收件者。 您可以在報表設定中指定電子郵件收件者，而非已儲存的目標。

## [!UICONTROL Report Destinations]檢視

[!UICONTROL Report Destinations]檢視會顯示您所有現有的目的地，以及連結至每個目的地的報表數目。 您可以依目的地型別篩選清單。

您可以從此檢視建立新目的地，以及編輯和刪除現有目的地。

>[!NOTE]
>
>只要認證有效，更新現有報表目的地的認證就不會中斷報表傳送。

![報告目的地](/help/dsp/assets/report-destinations.png)

>[!MORELIKETHIS]
>
>* [建立報告目的地](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [報告目的地設定](/help/dsp/reports/report-destinations/report-destination-settings.md)
>* [編輯[!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [刪除報告目的地](/help/dsp/reports/report-destinations/report-destination-delete.md)
