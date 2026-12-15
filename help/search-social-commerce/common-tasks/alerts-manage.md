---
title: （新UI）管理自訂警報
description: 瞭解如何建立、設定、暫停、啟用、刪除、檢視和匯出自訂警報和警報範本。
feature: Search Alerts
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d26a7c77-52b3-5c68-80ee-315aaaaee689
    internal-label: Search Alerts
source-git-commit: 6254e9c53aecc39b28ce288927d3647655f84f1a
workflow-type: tm+mt
source-wordcount: '1867'
ht-degree: 0%
---
# （新UI）管理自訂警報

建立警報範本，以識別任何投資組合、帳戶、行銷活動、廣告群組、廣告、關鍵字或產品群組在指定期間符合特定條件（例如績效量度）的情況，然後產生警報。 警示功能適用於單一廣告商。 警示包含相關預設檢視中的所有欄。 例如，行銷活動層級警示包含預設[!UICONTROL Campaigns]檢視中的所有欄。

您可以從[!UICONTROL Custom Alerts]面板的[!UICONTROL Alert Templates]標籤或任何頁面頂端建立警報範本。

觸發警示範本的警示執行個體時：

* 指定的收件者會收到電子郵件通知。 當警示最多包含1000筆記錄時，電子郵件通知會包含含有警示資料的[CSV](/help/search-social-commerce/glossary.md#c-d)檔案，其中包含觸發警示之所有實體的資料。

* 警示列在[!UICONTROL Custom Alert Templates]面板的[!UICONTROL Triggered Alerts]標籤中。<!-- Not available as of 5/22 for alerts triggered the day before:  A downloadable report is available for ten days after the alert is triggered. -->

<!-- This doesn't seem to be true as of 5/22 -- check on this behavior:    * The alert is listed in the [!UICONTROL Notifications] center in the applicable entity view, which is available from the right toolbar. Notifications remain in the [!UICONTROL Notifications] center unless you delete them or mark them as read. -->

## 範例使用案例

使用下列範例來找出效能問題和帳戶設定差距。 將範例臨界值取代為您的企業適當的值，然後選取代表您目標的轉換量度。

[!UICONTROL Alert me when]下可用的欄位取決於廣告商和在[!UICONTROL What entity to monitor?]下選取的實體。 僅使用該實體可用的欄和運運算元。 針對CPA、ROI或追蹤比率等計算量度，請選取現有量度，或先[建立自訂量度](/help/search-social-commerce/common-tasks/custom-metrics/custom-metric-create.md)，並確認其出現在條件清單中。 您不能在警示條件中直接輸入公式。

使用AND聯結警示中的所有條件。 若要在符合多個條件的任何一個時觸發警報，請為每個條件建立個別的警報範本。

在下列運算式中，*X*&#x200B;代表您的臨界值，*轉換*&#x200B;代表您選取的轉換量度。 運算式會摘要要在UI中選取的條件；它們不是要輸入的公式。

| 使用案例 | 要監視的實體 | 條件和資料視窗範例 | 用途 |
|---|---|---|---|
| 高CPA或低ROI | [!UICONTROL Campaign]或[!UICONTROL Ad Group] | CPA `>` *X*<br>&#x200B;個別警報： ROI `<` *X*<br>&#x200B;視窗： [!UICONTROL Last 7 Days]或其他具有足夠轉換數的範圍。 比對每個臨界值與所選量度的定義和單位。 | 識別不符合效率目標的行銷活動或廣告群組。 對於沒有轉換的支出，請使用「沒有轉換的高成本」範例，而不是使用零分母的CPA比率。 |
| 不需轉換的高成本 | [!UICONTROL Campaign]或[!UICONTROL Ad Group] | [!UICONTROL Cost] `>` *X*&#x200B;和&#x200B;*轉換* `= 0`<br>視窗： [!UICONTROL Last 7 Days]。 | 識別未產生所需轉換的支出。 |
| 適用於品牌流量的高CPC | [!UICONTROL Campaign]、[!UICONTROL Ad Group]或[!UICONTROL Keyword] | [!UICONTROL CPC] `>` *X*&#x200B;和名稱`contains "brand"`<br>視窗： [!UICONTROL Last 7 Days]。 以您的品牌命名慣例或可用的標籤分類條件來取代名稱條件。 | 識別您的品牌流量所增加的點選成本。 使用能可靠區分品牌流量的命名慣例或標籤。 |
| 關鍵字點選次數不進行轉換 | [!UICONTROL Keyword] | [!UICONTROL Clicks] `>` *X*&#x200B;和&#x200B;*轉換* `= 0`<br>視窗： [!UICONTROL Last 7 Days]。 | 識別吸引點按的關鍵字，而不會產生所需的轉換。 |
| 沒有點按的關鍵字曝光次數 | [!UICONTROL Keyword] | [!UICONTROL Impressions] `>` *X*&#x200B;和[!UICONTROL Clicks] `= 0`<br>視窗： [!UICONTROL Last 7 Days]。 | 識別具有曝光但沒有點進活動的關鍵字。 |
| 無成本的廣告印象 | [!UICONTROL Ad] | [!UICONTROL Impressions] `>` *X*&#x200B;和[!UICONTROL Cost] `= 0`<br>視窗： [!UICONTROL Last 7 Days]。 | 識別有曝光次數但沒有記錄成本的廣告。 檢閱點按次數和點進率，以評估參與情形。 |
| 無花費的作用中行銷活動 | [!UICONTROL Campaign] | [!UICONTROL Status] `= active`和[!UICONTROL Cost] `= 0`<br>視窗： [!UICONTROL Yesterday]。 | 識別未預期的閒置狀態。 視需要調查傳遞、核准、預算、帳單和資料同步處理。 |
| 沒有轉換的有效行銷活動 | [!UICONTROL Campaign] | 轉換量較低的行銷活動有[!UICONTROL Status] `= active`和&#x200B;*轉換* `= 0`<br>視窗： [!UICONTROL Yesterday]或[!UICONTROL Last 7 Days]。 | 識別可能的傳遞、網站或追蹤問題。 在得出結論之前，請先檢閱流量和一般轉換量。 |
| Adobe Analytics例項與點按數的比率偏低 | [!UICONTROL Campaign] | 執行個體與點按數的比率`< 0.5`和[!UICONTROL Clicks] `> 0`<br>視窗： [!UICONTROL Yesterday]。 首先使用可用的[!DNL Analytics]執行個體量度建立`instances / clicks`的自訂數值量度。 | 標幟低於50%的比率以進行調查。 使用實際匯入的量度名稱，並確認自訂量度可作為警報條件使用。 |
| 無Adobe Analytics頁面檢視 | [!UICONTROL Campaign] | 頁面檢視`= 0`<br>視窗： [!UICONTROL Yesterday]。 需要匯入的[!DNL Analytics]頁面檢視量度才能作為警示條件。 | 識別沒有記錄頁面檢視的行銷活動。 審查流量和資料可用性，以區分非使用狀態與可能的網站或追蹤問題。 |
| 沒有產品組合的作用中行銷活動 | [!UICONTROL Campaign] | [!UICONTROL Status] `= active`和[!UICONTROL Portfolio] `=` [!UICONTROL unassigned]。 | 識別可能需要指派至產品組合的促銷活動。 檢閱缺少指派是否為刻意的。 |
| 無標籤的作用中行銷活動 | [!UICONTROL Campaign] | [!UICONTROL Status] `= active`和標籤分類`=` [!UICONTROL unassigned]。 需要可以使用分類欄和運運算元。 | 識別可能導致報表分段不完整的遺漏標籤。 為您需要獨立檢查的每個分類建立個別的範本。 |

例如，使用轉換或[!DNL Analytics]量度的範例，可在選擇資料視窗和通知時間時，允許正常的報告和歸因延遲。 警報會識別相符條件，但不會建立問題的原因。

## [!UICONTROL Custom Alerts]檢視

若要開啟[!UICONTROL Custom Alerts]面板，請按一下右上角的![自訂警報](/help/search-social-commerce/assets/custom-alert.png "自訂警報")。

[!UICONTROL Custom Alerts]面板包含[!UICONTROL Alert Templates]檢視，其中列出為帳戶建立的所有警報範本，您可從其中建立、編輯、暫停、重新啟用和刪除警報範本。 [!UICONTROL Triggered Alerts]檢視會列出產生的警示執行個體。

## 可用動作

* [檢視觸發的警報](#alert-view)

* [檢視自訂警報範本](#alert-template-view)

* [建立自訂警報範本](#alert-template-create)

* [編輯自訂警報範本](#alert-template-edit)

* [暫停自訂警報範本](#alert-template-pause)

* [啟動自訂警報範本](#alert-template-activate)

* [刪除自訂警報範本](#alert-template-delete)

<!-- Not available as of 5/22:  * [Export data for triggered alerts](#alert-export-data) -->

## 檢視觸發的警報 {#alert-view}

1. 按一下任何頁面右上角的![自訂警報](/help/search-social-commerce/assets/custom-alert.png "自訂警報")。

1. 按一下「**[!UICONTROL Triggered Alerts]**」標籤。

1. （可選）篩選清單以包含特定實體型別的警示，或搜尋範本名稱中的文字字串。 搜尋查詢不區分大小寫。

## 檢視自訂警報範本 {#alert-template-view}

1. 在任何頁面的右上角，按一下![自訂警報](/help/search-social-commerce/assets/custom-alert.png "自訂警報")，這會開啟至[!UICONTROL Alert Templates]索引標籤。

1. （可選）篩選清單以包含特定實體型別的警示，或搜尋範本名稱中的文字字串。 搜尋查詢不區分大小寫。

1. （選擇性）若要檢視警示範本的所有條件，請按一下條件數目（例如![範例自訂警示條件按鈕](/help/search-social-commerce/assets/custom-alert-criteria.png "範例自訂警示條件按鈕")）。

## 建立自訂警報範本 {#alert-template-create}

新通知範本的狀態為&quot;[!UICONTROL Active]&quot;。

1. 執行下列任一項作業：

   * 在任何頁面的右上方，按一下![自訂警報](/help/search-social-commerce/assets/custom-alert.png "自訂警報") > **[!UICONTROL Create Custom Alert]**。

   * 在任何頁面的右上方，按一下![自訂警報](/help/search-social-commerce/assets/custom-alert.png "自訂警報") > **[!UICONTROL View Custom Alerts]**，這會開啟至[!UICONTROL Alert Templates]索引標籤。 按一下&#x200B;**[!UICONTROL Create Alert]**。

1. 在[!UICONTROL Create Custom Alert]表單中指定[警示設定](#alert-template-settings)： **[!UICONTROL Alert name]**、**[!UICONTROL What entity to monitor?]**、**[!UICONTROL Alert me when]**、**[!UICONTROL Data Window]**&#x200B;和&#x200B;**[!UICONTROL Notify me]**。

1. 按一下&#x200B;**[!UICONTROL Create Alert]**。

## 編輯自訂警報範本 {#alert-template-edit}

1. 在右上角，按一下![自訂警報](/help/search-social-commerce/assets/custom-alert.png "自訂警報") > **[!UICONTROL View Custom Alerts]**，這會開啟至[!UICONTROL Alert Templates]索引標籤。

1. （可選）篩選清單以包含特定實體型別的警示，或搜尋範本名稱中的文字字串。 搜尋查詢不區分大小寫。

1. 在範本名稱旁邊，按一下![編輯](/help/search-social-commerce/assets/edit-new.png "編輯")。

1. 在[!UICONTROL Edit Custom Alert]表單中，編輯[警示設定](#alert-template-settings)，包括&#x200B;**[!UICONTROL Alert name]**&#x200B;以及&#x200B;**[!UICONTROL Alert me when]**、**[!UICONTROL Data Window]**&#x200B;和&#x200B;**[!UICONTROL Notify me]**&#x200B;下的設定。

   編輯警示範本時，您無法變更受監視的實體型別。

1. 按一下&#x200B;**[!UICONTROL Update Alert]**。

## 暫停自訂警報範本 {#alert-template-pause}

1. 在右上角，按一下![自訂警報](/help/search-social-commerce/assets/custom-alert.png "自訂警報") > **[!UICONTROL View Custom Alerts]**，這會開啟至[!UICONTROL Alert Templates]索引標籤。

1. （可選）篩選清單以包含特定實體型別的警示，或搜尋範本名稱中的文字字串。 搜尋查詢不區分大小寫。

1. 在範本列中，選取&#x200B;*[!UICONTROL Paused]*。

## 啟動自訂警報範本 {#alert-template-activate}

1. 在右上角，按一下![自訂警報](/help/search-social-commerce/assets/custom-alert.png "自訂警報") > **[!UICONTROL View Custom Alerts]**，這會開啟至[!UICONTROL Alert Templates]索引標籤。

1. （可選）篩選清單以包含特定實體型別的警示，或搜尋範本名稱中的文字字串。 搜尋查詢不區分大小寫。

1. 在範本列中，選取&#x200B;*[!UICONTROL Active]*。

## 刪除自訂警報範本 {#alert-template-delete}

您只能刪除您建立的警示範本。

1. 在右上角，按一下![自訂警報](/help/search-social-commerce/assets/custom-alert.png "自訂警報") > **[!UICONTROL View Custom Alerts]**，這會開啟至[!UICONTROL Alert Templates]索引標籤。

1. （可選）篩選清單以包含特定實體型別的警示，或搜尋範本名稱中的文字字串。 搜尋查詢不區分大小寫。

1. 在範本列中，按一下![刪除](/help/search-social-commerce/assets/delete-new.png "刪除")。

1. 在確認訊息方塊中，按一下&#x200B;**[!UICONTROL Delete]**。

## 自訂警報範本設定 {#alert-template-settings}

| 章節 | 引數 | 說明 |
|--- |--- |--- |
| | [!UICONTROL Alert name] | 警示的唯一名稱。 它必須至少包含五個字元。 |
| | [!UICONTROL What entity to monitor?] | （僅限新警報範本）要評估的實體型別： <i>[!UICONTROL Portfolio]</i>、<i>[!UICONTROL Campaign]</i>、<i>[!UICONTROL Ad Group]</i>、<i>[!UICONTROL Keyword]</i>、<i>[!UICONTROL Ad]</i>、<i>[!UICONTROL Account]</i>或<i>[!UICONTROL Product Group]</i>。 |
| [!UICONTROL Alert me when] | \[定義的條件\] | 在[!UICONTROL Notify me]下指定的時間觸發警示的條件。 可用的欄會因圖元型別而異。 所有條件都使用布林函式AND連結，這表示必須符合所有指定的條件。<ul><li><p>若要定義條件，請執行下列動作：</p><ol><li><p>在[!UICONTROL Select Condition]功能表中，選取欄名稱。 選擇性地輸入文字字串以篩選欄名稱。</p></li><li><p>定義欄的條件：</p><ul><li><p>（沒有輸入欄位的條件）按一下第二個功能表旁的![向下箭頭](/help/search-social-commerce/assets/arrow-down-expand.png "向下箭頭")，然後選取要包含的每個值旁的核取方塊。</p></li><li><p>（包含輸入欄位的所有其他條件）從第二個選單Select運運算元，然後輸入適用的值。</p><p>例如，如果您已選取[!UICONTROL Clicks]欄，且只想傳回點按超過100次的列，請選取[!UICONTROL greater than]並在輸入欄位中輸入100。</p><p>根據資料型別，可用的運運算元可能包括<i>[!UICONTROL greater than]</i>、<i>[!UICONTROL less than]</i>、<i>[!UICONTROL equals]</i>、<i>[!UICONTROL contains]</i>、<i>[!UICONTROL doesn't contain]</i>、<i>[!UICONTROL starts with]</i>、<i>[!UICONTROL ends with]</i>、<i>[!UICONTROL no value]</i>、<i>[!UICONTROL has value]</i>、<i>[!UICONTROL before]</i>、<i>[!UICONTROL after]</i>或<i>[!UICONTROL no date]</i>。</p><p>若為支援的數值量度，您也可以選取[!UICONTROL increases by]或[!UICONTROL decreases by]來比較不同日期範圍的績效。 這些運運算元不適用於[!UICONTROL Budget]之類的屬性。 輸入正數金額，以識別至少該金額的增加或減少，然後選取下面描述的[!UICONTROL Date comparison format]。</p><p>**注意：**&#x200B;文字值不區分大小寫。 例如，如果您依名稱含有「貸款」的行銷活動進行篩選，結果可能包含「消費者貸款」和「貸款申請」。</p></li></ul></li></ol></li><li><p>若要新增其他條件，請按一下[!UICONTROL Add Condition]並在新列中定義條件。</p></li><li><p>若要移除條件，請按一下條件旁的![刪除](/help/search-social-commerce/assets/delete.png "刪除")。</p></li></ul> |
| [!UICONTROL Alert me when] | [!UICONTROL Date comparison format] | （至少有一個條件使用[!UICONTROL increases by]或[!UICONTROL decreases by]時）如何表示所選期間與比較期間之間的變更：<ul><li><i>[!UICONTROL Variance(#)]</i> （預設值）：將變更表示為數值。 比較條件值會顯示#個字尾。</li><li><i>[!UICONTROL Percentage(%)]</i>：以百分比表示變更。 比較條件值會顯示%尾碼。</li></ul>選取的格式會套用至使用警示中日期比較的所有量度。 它不會影響其他條件。 變更格式不會轉換您輸入的值；請視需要複查並調整比較條件值。 |
| [!UICONTROL Data Window] | [!UICONTROL Select date range] | 要評估警示條件的滾動日期範圍。 量度會在日期範圍內以彙總方式評估。 Select預設集，從&#x200B;*[!UICONTROL Yesterday]*&#x200B;到&#x200B;*[!UICONTROL Last 180 Days]*，或選取&#x200B;*[!UICONTROL Custom]*&#x200B;以指定[!UICONTROL Window length]和[!UICONTROL Starting from]位移。 自訂視窗是相對間隔，而不是固定的行事曆日期，並在警報執行時前進。<br><br>對於使用[!UICONTROL increases by]或[!UICONTROL decreases by]的條件，Search、Social和Commerce會自動選取相同長度的前一個比較期間。 例如，它會比較[!UICONTROL Last 7 Days]與[!UICONTROL Previous 7 Days]。 七天的自訂期間會與緊接該期間之前的七天進行比較。 |
| [!UICONTROL Data Window] | [!UICONTROL Window length] | （選取[!UICONTROL Custom]時）滾動間隔中的天數。 輸入至少1的整數。 初始值為7天。 |
| [!UICONTROL Data Window] | [!UICONTROL Starting from] | （選取[!UICONTROL Custom]時）用來定位滾動間隔的位移（以天為單位）。 輸入至少1的整數。 初始值為1天。 檢閱自訂視窗欄位下方顯示的計算間隔。 儲存的值會在您編輯警示範本時還原。 |
| [!UICONTROL Notify me] | [!UICONTROL Trigger frequency] | 警報檢查指定條件的頻率，並在符合所有條件時傳送電子郵件通知。 Select [!UICONTROL Daily]、[!UICONTROL Weekly]或[!UICONTROL Every month]，然後選取適用的日期和時間。 **注意：**&#x200B;此值不會影響評估期間。 |
| [!UICONTROL Notify me] | [!UICONTROL Email Recipients] | （只有警報範本的建立者可編輯；其他所有人只能唯讀）觸發警報時，要傳送通知的已註冊搜尋、社交和Commerce使用者。 依預設，會選取使用者帳戶的名稱。 可選擇新增或移除有權存取廣告商資料的使用者。<br><br>當警示包含最多1000筆記錄時，會將CSV版本的警示附加至電子郵件訊息。 |

<!-- Confirm the intended Starting from offset before adding a dated example. The current UI derives the window start by adding Window length and Starting from, rather than treating Starting from as the window's ending date. -->

<!--

Not available as of 5/22:

## Export data for triggered alerts {#alert-export-data}

You can export data for a triggered alert or data for the most recently triggered alert for an alert template as a [!DNL Microsoft Excel] workbook ([XLS](/help/search-social-commerce/glossary.md#w-x) file), a tab-separated values ([TSV](/help/search-social-commerce/glossary.md#s-t)) file, or a comma-separated values ([CSV](/help/search-social-commerce/glossary.md#c-d)) file. Downloadable reports are available for ten days after the alert is triggered and are then automatically deleted.

1. Do either of the following:

   * (To export data for the most recently triggered alert for an alert template) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

   * (To export data for a specific triggered alert) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"). Click **[!UICONTROL Triggered Alerts]**.

1. In the [!UICONTROL Export] column next to the template or report name, click the name of a format, and then open or save the file according to your browser's normal procedure:

   * **[!UICONTROL XLS]:** For an [!DNL Excel] workbook with a single worksheet (XLS). The report includes one worksheet, labeled at the top with the parameters, with one row for each included component when data for the component is available. Rows with no data are omitted. Basic reports include a total for each numeric column.

   * **[!UICONTROL TSV]:** For a TSV file. The report includes the parameters and one row for each included component.

   * **[!UICONTROL CSV]:** For a CSV file. The report includes the parameters and one row for each included component.

-->
