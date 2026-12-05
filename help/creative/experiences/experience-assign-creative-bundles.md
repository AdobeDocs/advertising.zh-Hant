---
title: 指派和取消指派創意套件組合至體驗中的最終節點
description: 瞭解如何將創意內容指派給廣告體驗中的每個目標。
feature: Creative Experiences
exl-id: 5449a760-6ade-41c0-9cab-bd92026b150b
TQID: 'https://experienceleague.adobe.com/HqTq2fiJadk-QIBwYkOxC2N9sTMm29LIXRzSubPuv9M'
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
source-git-commit: e62c50e9c4086c66f28fce1885f1dde2e2ecee4c
workflow-type: tm+mt
source-wordcount: '460'
ht-degree: 0%
---
# 指派和取消指派創意套件組合至體驗中的最終節點

*僅使用決策樹定位的體驗*

您可以在體驗決策樹的最底層將創意套件組合指派給目標節點。 對於您尚未設定目標的體驗，最下層位於「全部」下。

針對標準廣告體驗，您只能指派標準創意組合。 針對動態廣告體驗，您只能指派動態創意組合。

>[!NOTE]
>
>如果您未指派至少一個創意組合至每個最終節點，則可在您[儲存體驗](experience-create-targeting.md)時，選擇使用每個未指派節點的預設創意。 若要發佈體驗，您必須指派組合或針對每個最終節點使用預設創意。

## 使用AI導向編輯器(Beta) {#ai-editor}

當您[建立](experience-create-targeting.md#ai-editor)或[編輯](experience-edit-targeting.md#ai-editor)體驗時，請使用畫布控制項：

1. 執行下列任一項作業：

   * 若要取得不含組合的最終節點，請按一下&#x200B;**[!UICONTROL Assign Bundles]**。

   * 針對具有現有套裝的節點，在其創意分葉節點上按一下&#x200B;**[!UICONTROL ...]** > **[!UICONTROL Edit Bundles]**。

1. 在&#x200B;**[!UICONTROL Assign Bundles]**&#x200B;標籤上，選取要指派的每個組合旁的核取方塊，並取消選取要取消指派的每個組合旁的核取方塊。

   只會列出體驗（標準或動態）的相關型別組合。

1. （選擇性）開啟&#x200B;**[!UICONTROL Creative optimisation]**&#x200B;標籤以[自訂循環與排程](experience-optimization-scheduling-targeting.md)。

1. 在對話方塊中按一下&#x200B;**[!UICONTROL Save]**&#x200B;以更新工作樹狀結構。

1. （選用） [自訂追蹤URL](experience-tracking-urls-targeting.md#ai-editor)。

1. 從樹狀結構標頭[儲存體驗](#save)以保留您的變更。

## 使用手動編輯器 {#manual-editor}

[在執行這些步驟之前，請先開啟手動編輯器](experience-edit-targeting.md#experience-open)。

1. 執行下列任一項作業：

   * （沒有創意的最終節點）在節點底下，按一下&#x200B;**[!UICONTROL Assign Bundles]**。

   * （具有現有創意的節點）將游標停留在目標節點下方的創意組合方塊上，然後按一下&#x200B;**[!UICONTROL ...]** > **[!UICONTROL Edit Bundles]**。

1. Select要指派至目標節點的每個束旁的核取方塊，並取消選取要取消指派的每個束旁的核取方塊。

   只會列出體驗（標準或動態）的相關套件組合型別的套件組合。

1. 按一下&#x200B;**[!UICONTROL Save]**。

1. （選擇性） [自訂指派的組合之創意最佳化與排程](experience-optimization-scheduling-targeting.md)。

1. （選擇性） [自訂指派的組合中創作的追蹤URL](experience-tracking-urls-targeting.md)。

## 儲存體驗 {#save}

以下步驟適用於兩個編輯器。 單獨儲存組合對話方塊不會儲存或發佈體驗。

{{$include /help/_includes/experience-save.md}}

>[!MORELIKETHIS]
>
>* [儲存並指派根據建議產生的廣告](experience-performance-based-recommendations.md#save-targeted)
>* [新增目標節點至最終層級](experience-target-node-add-final.md)
>* [在節點之間插入目標節點](experience-target-node-add-inner.md)
>* [在節點之間新增同層級目標節點](experience-target-node-add-sibling.md)
>* [將子節點和創意內容複製到相同層級的另一個節點](experience-target-node-copy.md)
>* [建立決策樹定位的體驗](experience-create-targeting.md)
>* [編輯決策樹定位的體驗](experience-edit-targeting.md)
>* [目標體驗設定](experience-settings-targeting.md)
>* [匯出並實作即時體驗的廣告體驗標籤](experience-tag-export.md)
>* [檢視體驗的變更記錄](/help/creative/experiences/experience-view-change-log.md)
