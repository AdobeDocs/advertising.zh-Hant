---
title: 搜尋、社交和Commerce的轉換追蹤選項
description: 瞭解搜尋、社交和Commerce的轉換追蹤選項。
exl-id: 263da6a4-8d72-4882-8784-290a3be6f8fa
feature: Search Tracking
TQID: 'https://experienceleague.adobe.com/Zv-ncIkpwqM24hoF9I2T8Er9Qf8R0j2fJSSk4jI7HSo'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 2206c6aa-b5c2-51b3-88e0-706d57048fe4
    internal-label: Search Tracking
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: ae9c98046013fddda4d90b2e1fc7f678049e56d6
workflow-type: tm+mt
source-wordcount: '904'
ht-degree: 0%
---
# 搜尋、社交和Commerce的轉換追蹤選項

搜尋、社交和Commerce可使用轉換資料，並透過下列方式進行追蹤：

* **Adobe Advertising追蹤的轉換：**&#x200B;廣告商會在每個轉換頁面上插入Adobe Advertising轉換追蹤標籤。 標籤會將轉換資料傳送至追蹤伺服器。 您可以使用舊版協力廠商畫素或更新的第一方畫素。 請參閱[每個轉換追蹤方法](#conversion-tracking-comparison)的比較，以及[產生並實作Adobe Advertising轉換追蹤標籤](/help/search-social-commerce/goals/conversions/conversion-tag-generate.md)。

* **Adobe Analytics轉換：**&#x200B;廣告商對所有轉換都使用Adobe Analytics追蹤。 此選項需要Adobe Advertising-Adobe Analytics整合。 如需詳細資訊，請參閱&quot;[Adobe Analytics轉換追蹤](conversion-tracking-analytics.md)&quot;。

* **[!DNL Google Analytics]轉換：**&#x200B;廣告商使用[!DNL Google Analytics]標籤來追蹤所有轉換。 如需自動同步之轉換的詳細資訊，請參閱「搜尋、社交和Commerce中的[[!DNL Google Ads] 轉換資料](google-conversion-data.md)」。

* **[!DNL ChatGPT Ads]轉換：**&#x200B;廣告商[建立並實作a [!DNL ChatGPT Ads] pixel](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)，[為廣告帳戶建立轉換事件](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)。 [[!UICONTROL Campaigns]檢視](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-view-about)中有[!DNL ChatGPT Ads]個追蹤的轉換、點進轉換和瀏覽轉換。 此設定不同於[登陸頁面尾碼型追蹤和 [!DNL Analytics] 報表](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#account-details)。

* **追蹤廣告商的轉換：** （僅限Search、Social和Commerce使用者端）廣告商提供Search、Social和Commerce摘要檔案，其中包含任何線上和離線轉換資料的組合。 請參閱[使用EF ID摘要](feed-efid.md)的轉換追蹤[使用交易ID摘要](feed-transaction-id.md)的轉換追蹤。

## 每種轉換追蹤方法的比較 {#conversion-tracking-comparison}

隨著瀏覽器Cookie政策日益嚴格，瞭解您目前的追蹤功能，並找出您的最佳長期選項變得十分重要。

| 追蹤方法 | 說明 | 限制 | 優點 | 建議使用？ |
|----|----|----|----|----|
| Adobe Analytics | 使用Advertising適用的[Adobe Analytics](https://experienceleague.adobe.com/docs/advertising/integrations/analytics/overview.html?lang=zh-Hant)的廣告商會自動將其[!DNL Analytics]個標準和自訂事件匯入至Adobe Advertising，以進行報告和最佳化。 | <ul><li>[!DNL Safari]只允許七天的轉換回顧，這會在回顧期間重複造訪網站時重設。</li><li> 預期2024年[!DNL Chrome]會有類似的限制。</li></ul> | <ul><li>與[!DNL Analytics]緊密整合</li> <li>檢視[!DNL Analytics] Analysis Workspace中的付費搜尋資料</li><li>付費搜尋以外的好處</li></ul> | 是 |
| 舊版Adobe Advertising Pixel | 廣告商會將舊版Adobe Advertising影像或JavaScript畫素新增至其轉換頁面。 當使用者點按廣告到達頁面時，就會觸發畫素。 此方法需仰賴第三方Cookie。 | <ul><li>[!DNL Safari]封鎖使用此方法的所有轉換追蹤。</li><li>預期2024年[!DNL Chrome]會有類似的限制。</li></ul> | 已實作畫素。 不過，您仍必須[實作額外的ITP對應標籤](itp-conversion-mapping-tag.md)。<br><br>建議：切換至第一方畫素。 | 否 |
| Adobe Advertising第一方畫素 | 廣告商執行下列動作： <ul><li>在整個網站上實作[Adobe Experience Cloud ID (ECID) Service](https://experienceleague.adobe.com/docs/id-service/using/intro/overview.html?lang=zh-Hant)的JavaScript資料庫。</li><li>將具有ITP對應[&#128279;](itp-conversion-mapping-tag.md)的Adobe Advertising JavaScript標籤新增至搜尋點按後可能為登陸頁面的任何頁面（理想情況下，在所有頁面上，因為登陸頁面可能會隨著時間而變更）。 標籤可讓Adobe Advertising追蹤將大量數字轉換為登入頁面科學記號的頁面上發生的轉換事件。</li><li>將Adobe Advertising [JavaScript轉換追蹤標籤v3](format-conversion-tag-jsv3.md)新增至轉換頁面。</li></ul> | <ul><li>[!DNL Safari]只允許七天的轉換回顧，這會在回顧期間重複造訪網站時重設。</li><li>預期2022年[!DNL Chrome]會有類似的限制。</li></ul> | [!DNL Safari]會在七天回顧期間追蹤轉換。 由於回顧期間在重複網站造訪時重設回顧，因此該限制不會影響所有[!DNL Safari]使用者。 | 否 |
| EFID摘要 | 廣告商的搜尋帳戶已設定為產生具有Adobe Advertising唯一ID （權杖）的目的地URL/最終URL。 當使用者按一下廣告時，Adobe Advertising會建立唯一識別碼(`EFID`)，並在最終URL的結尾顯示。 廣告商的使用者端系統擷取EFID作為點按後轉換的唯一識別碼，並傳送至Adobe Advertising的收入摘要，包含EFID、交易日期和轉換量度。 Adobe Advertising接著會使用EFID來比對轉換與原始點選。 | <ul><li>廣告商必須具備每天擷取EFID並將自動化摘要傳送至Adobe Advertising的方法。</li><li>最多可追蹤180天的轉換（每個Adobe Advertising）或根據廣告商系統的限制。</li></ul> | <ul><li>此方法使用第一方轉換資料，因此不受第三方Cookie限制影響。</li><li>線上和離線轉換可在一個摘要中傳送。</li><li>網站不需要變更程式碼或標籤。</li></ul> | 是 |
| 交易ID摘要[組合摘要] | 廣告商會將包含唯一交易ID (`ev_transid=&lt;transid&gt;`)引數的Adobe Advertising畫素新增至其網頁，而Adobe Advertising會擷取畫素引發時建立的唯一交易ID。 廣告商的使用者端系統也會擷取[!UICONTROL Transaction ID]，並傳送Adobe Advertising收入摘要給具有相符[!UICONTROL Transaction ID]值的離線轉換 | <ul><li>如果廣告商正在使用舊版畫素（會阻隔引發[!DNL Safari]個畫素），則不會擷取該ID以用於離線資料。</li><li>摘要未自動化。</li></ul> | <ul><li>如果您實作第一方畫素，則會在[!DNL Safari]中擷取[!UICONTROL Transaction ID]。</li><li>提供離線/已核准轉換事件的追蹤功能。</li></ul> | 否 |
| [!DNL Google]個轉換 | 透過API連線將使用[!DNL Google Analytics]標籤追蹤的轉換自動匯入至Adobe Advertising。 每個轉換名稱都有`&quot;GGL_&quot;`首碼。 | <ul><li>[!DNL Google]通常不會追蹤離線資料。</li><li>未包含[!DNL Microsoft Advertising]個轉換。</li></ul> | [!DNL Google]使用機器學習來外推&quot;[模型化轉換](https://support.google.com/google-ads/answer/10081327)&quot;。 | 否 |

<!--
| [!DNL Microsoft Advertising] Conversions | Conversions tracked with [!DNL Microsoft Advertising] universal event tags (UET) are automatically imported to Adobe Advertising via an API connection. Each conversion name has a &quot;???&quot; prefix. | [!DNL Microsoft Advertising] typically doesn't track offline data. [!DNL Google] conversions aren't included. | ?? | No |
-->

>[!MORELIKETHIS]
>
>* [關於Adobe Advertising轉換追蹤標籤](/help/search-social-commerce/tracking/conversion-tracking-advertising.md)
>* [Adobe Analytics轉換追蹤](/help/search-social-commerce/tracking/conversion-tracking-analytics.md)
>* [使用EF ID摘要的轉換追蹤](/help/search-social-commerce/tracking/feed-efid.md)
>* [使用交易ID摘要的轉換追蹤](/help/search-social-commerce/tracking/feed-transaction-id.md)
