---
title: 標準廣告的效能型建議
description: 在Adobe Advertising Creative中檢閱及下載效能型建議、產生彈性的HTML5廣告變化，並將新廣告指派給體驗。
feature: Creative Experiences
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f89723691b6140a47782006518a8d49f1598ca09
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 0%
---
# 標準廣告的效能型建議

*Beta功能*

**[!UICONTROL Recommendations]**&#x200B;功能針對在您體驗中使用的標準廣告中，提供變更個別廣告元素（例如標題、CTA和背景影像）的建議。 檢閱建議及其對關鍵績效指標(KPI)的預計影響，然後使用[!UICONTROL Ad Variations Generator]建立合格彈性HTML5顯示創意的新變體。

Recommendations可協助您決定要變更哪些廣告內容。 它們不會自動變更您現有的廣告，或取代決定提供哪些廣告的[創意輪換和最佳化設定](experience-about.md#ad-serving-and-optimization)。

>[!NOTE]
>
>預計影響是估計值，而非改善行銷活動績效的保證。

## 可用性 {#availability}

必須為您的帳戶啟用&#x200B;**[!UICONTROL Recommendations]**&#x200B;功能。 **[!UICONTROL Recommendations]**&#x200B;欄在&#x200B;**[!UICONTROL Experiences]**&#x200B;的卡片檢視和資料表檢視中都可以供具有功能存取權的使用者使用，無論是否已啟用&#x200B;**[!UICONTROL Metrics]**。

基於建議的廣告產生可用於彈性的HTML5顯示創意。 針對決策樹定位的體驗，選取的套件組合必須至少包含一個彈性創意。 針對沒有決策樹定位的體驗，選取的創意內容必須靈活。

建議可用時，您可以檢閱其他標準創意的建議，但無法針對不包含彈性創意的選取專案開啟建議型產生器。 目前不支援動態廣告建議。

## 檢視建議 {#view-recommendations}

1. 在主功能表中，按一下&#x200B;**[!UICONTROL Creative]** > **[!UICONTROL Experiences]**。

1. 在體驗的&#x200B;**[!UICONTROL Recommendations]**&#x200B;欄中，按一下資訊圖示。

   摘要會顯示建議總數、**[!UICONTROL Addressed]**&#x200B;和&#x200B;**[!UICONTROL Open]**&#x200B;計數，以及最多三個具有最開放建議之組合或創意。

1. 按一下&#x200B;**[!UICONTROL View all recommendations]**。

   Recommendations檢視會開啟，並選取&#x200B;**[!UICONTROL Overall]**&#x200B;標籤。 它會顯示摘要計數和預計的KPI影響，接著會根據體驗結構編排建議：

   * **決策樹目標定位的體驗：**&#x200B;每個&#x200B;**[!UICONTROL Target]**&#x200B;群組都代表一個目標定位分支，並包含其創意組合的列。

   * **沒有決策樹定位的體驗：**&#x200B;每個&#x200B;**[!UICONTROL Tag]**&#x200B;群組都代表一個廣告標籤，並包含其創意的列。

1. 展開組合或創意列以檢閱其建議。

   每一列包含建議計數和效能量度，例如曝光數、點按數、CTR、點進和檢視轉換。 建議包括建議的變更和預計的提升度，當受影響的創意內容具有不同影響值時，這些提升度會顯示為範圍。

1. （選擇性）按一下截斷建議旁的&#x200B;**[!UICONTROL Show more]**&#x200B;以讀取全文。 按一下&#x200B;**[!UICONTROL Show less]**&#x200B;以收合它。

>[!NOTE]
>
>當體驗沒有開啟的建議時，**[!UICONTROL View all recommendations]**&#x200B;會停用。 此摘要會顯示建議是否尚未提供或所有建議是否已處理。

## 下載建議 {#download-recommendations}

1. [開啟建議檢視](#view-recommendations)。

1. 執行下列任一項作業：

   * 若要跨體驗下載建議，請按一下標題中的&#x200B;**[!UICONTROL Download]**。

   * 若要下載一個目標分支或廣告標籤的建議，請按一下該群組的下載圖示。

   建議會下載為CSV檔案。

## 從建議產生廣告變化 {#generate-variations}

### 開啟產生器 {#open-generator}

1. [開啟建議檢視](#view-recommendations)。

1. 按一下適用的組合或創意內容旁的&#x200B;**[!UICONTROL Apply Recommendations]**。

   [!UICONTROL Ad Variations Generator]會開啟來源創意內容。 若為具有決策樹定位的體驗，工作階段的範圍會設為選取的目標分支和套件。 對於沒有決策樹定位的體驗，其範圍會限定為所選的廣告標籤和創意。

   >[!NOTE]
   >
   >如果&#x200B;**[!UICONTROL Apply Recommendations]**&#x200B;已停用，請將游標停留在按鈕上以檢視原因。 選取範圍可能不包含彈性的創意，或可能沒有開啟產生器所需的定位詳細資訊。 僅暫停的套件組合無法防止您產生變數。

### Select並套用建議 {#apply-recommendations}

1. 在&#x200B;**[!UICONTROL AI Assistant]**&#x200B;面板中，按一下&#x200B;**[!UICONTROL Show me all the recommendations]**，或在聊天欄位中輸入要求。

   您也可以按一下「**[!UICONTROL Show me recommendations for specific creative]**」以開始個別創意內容的請求。

1. 檢閱建議檢查清單。 每個建議會顯示廣告元素、建議的變更、KPI影響和受影響的大小。 非英文變數包括語言。

   標示為&#x200B;**[!UICONTROL Out of scope]**&#x200B;的建議可見，但無法選取。

1. 檢閱選取的核取方塊，並取消選取您不想套用的任何建議。 依預設，會選取新檢查清單中的範圍內建議。

1. 按一下&#x200B;**[!UICONTROL Apply selected]**。

   選取的建議會傳送至AI助理以產生廣告變化。 檢閱畫布上產生的概念和變體。

1. （選用）透過在聊天中傳送後續追蹤請求來調整結果。 若要參考特定概念或變數，請使用其&#x200B;**[!UICONTROL Add to chat]**&#x200B;動作。

   如需一般畫布和編輯控制項，請參閱[在Creative Studio中管理標準廣告](/help/creative/creative-studio/creative-studio-manage-standard-ads.md#generate-standard-ads)。 在以建議為基礎的工作階段中，您可以刪除概念，但&#x200B;**[!UICONTROL Delete]**&#x200B;動作不適用於個別變數。 儲存方式也會不同，如下所述。

### 提供意見回饋或還原建議 {#recommendation-feedback}

* 若要將建議標示為實用，請將游標停留在建議上，然後按一下縮圖向上按鈕。 這會記錄意見反應，而不會產生或啟用廣告。

* 若要隱藏建議，請將游標停留在建議上，然後按一下向下縮圖按鈕。 要求會傳送給AI助理。

* 如果檢查清單顯示隱藏的建議並包含&#x200B;**[!UICONTROL Restore selected]**&#x200B;動作，您可以選擇選取要還原的建議，然後按一下&#x200B;**[!UICONTROL Restore selected]**。

在您套用建議或傳送另一個聊天訊息後，舊版核取清單會變成唯讀。 使用目前的檢查清單來選取建議。

## 儲存並指派產生的廣告 {#save-and-assign}

>[!IMPORTANT]
>
>儲存產生的廣告會在創意資料庫中建立新創意。 它不會自動將新創意或套件組合指派給體驗。 在體驗中使用新廣告之前，請先完成下列適用的指派和最佳化步驟。

### 使用決策樹定位的體驗 {#save-targeted}

1. 當您對產生的概念感到滿意時，請按一下標題中的&#x200B;**[!UICONTROL Save Standard Ads]**。

1. 在&#x200B;**[!UICONTROL Save Standard Ads]**&#x200B;對話方塊：

   * 檢閱&#x200B;**[!UICONTROL Advertiser]**&#x200B;和&#x200B;**[!UICONTROL Creative Library]**。 它們會從來源內容預先填入，且無法編輯。

   * Select要儲存的概念，並取消選取您不想儲存的概念。

   * 針對每個選取的概念，檢閱或變更新創意附加至的&#x200B;**[!UICONTROL Bundle name]**。 名稱會使用來源套件組合名稱及後面的`-recommendations-`和計數器預先填入。 每個選取的概念都會儲存至其已命名的套件組合中。

   * 檢閱或變更每個變數的&#x200B;**[!UICONTROL Name]**、**[!UICONTROL Language]**&#x200B;和點進URL。

1. 按一下&#x200B;**[!UICONTROL Save Standard Ads]**。

   創意和組合會儲存到來源創意程式庫，然後您會回到原始體驗。 對於已發佈的即時決策樹，分支的束指派和最佳化對話方塊會開啟。

1. 如果分支的束指派和最佳化對話方塊開啟：

   1. 在&#x200B;**[!UICONTROL Assign Bundles]**&#x200B;索引標籤上，選取要指派的每個新組合旁的核取方塊。

   1. （選擇性）在&#x200B;**[!UICONTROL Creative optimisation]**&#x200B;標籤上，檢閱或變更[輪換與排程設定](experience-optimization-scheduling-targeting.md#rotation-settings)。

   1. 按一下&#x200B;**[!UICONTROL Save]**&#x200B;以儲存分支變更。

   如果對話方塊未開啟，[編輯體驗](experience-edit-targeting.md)給[指派組合](experience-assign-creative-bundles.md)和[設定最佳化和排程](experience-optimization-scheduling-targeting.md)。 針對您使用的編輯器，請依照適用的儲存和發佈步驟操作。

### 沒有決策樹定位的體驗 {#save-nontargeted}

1. 當您對產生的概念感到滿意時，請按一下標題中的&#x200B;**[!UICONTROL Save Standard Ads]**。

1. 在&#x200B;**[!UICONTROL Save Standard Ads]**&#x200B;對話方塊：

   * 檢閱&#x200B;**[!UICONTROL Advertiser]**&#x200B;和&#x200B;**[!UICONTROL Creative Library]**。 它們會從來源內容預先填入，且無法編輯。

   * Select要儲存的概念，並取消選取您不想儲存的概念。

   * 檢閱或變更每個變數的&#x200B;**[!UICONTROL Name]**、**[!UICONTROL Language]**&#x200B;和點進URL。

1. 按一下&#x200B;**[!UICONTROL Save Standard Ads]**。

   新創意會儲存到來源創意程式庫中，而不會附加束附件，而且您會回到原始廣告標籤。

1. [將新創意指派給廣告標籤](experience-tag-assign-creatives.md)，然後檢閱[創意最佳化和排程設定](experience-optimization-scheduling-no-targeting.md)。

>[!MORELIKETHIS]
>
>* [關於Advertising Creative中的體驗](experience-about.md)
>* [在Creative Studio中管理標準廣告](/help/creative/creative-studio/creative-studio-manage-standard-ads.md)
>* [產生彈性HTML5創意的變體](/help/creative/creative-libraries/creative-generate-variations.md)
>* [指派和取消指派創意組合至最終節點](experience-assign-creative-bundles.md)
>* [將創意內容指派給體驗的廣告標籤，而不需鎖定目標](experience-tag-assign-creatives.md)
