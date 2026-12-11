---
title: 管理商家中心帳戶
description: 瞭解如何建立及管理Google商家中心和Microsoft商家中心帳戶的詳細資訊。
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 0%
---
# 管理商家中心帳戶

搜尋、Social和Commerce可以每天下載並顯示廣告商的[!DNL Google Merchant Center]和[!DNL Microsoft Merchant Center]帳戶的產品資料。 若要直接在Search、Social和Commerce中處理產品資料，請建立包含帳戶存取認證且已啟用存取權的對應帳戶記錄。

若要檢視商家中心帳戶，您必須擁有[!UICONTROL View Products]許可權。 若要建立、編輯或重新驗證帳戶，您必須擁有[!UICONTROL Edit Products]許可權。

## 關於[!UICONTROL Accounts]索引標籤 {#account-view-about}

在[!UICONTROL Library] > [!UICONTROL Products]中，[!UICONTROL Accounts]索引標籤會列出您的商家中心帳戶。 從此索引標籤，您可以建立及編輯帳戶詳細資料。 [!UICONTROL Products]索引標籤會列出產品資料。

### 可用動作

* [建立商家帳戶詳細資料](#create-merchant-account)

* [編輯商家帳戶詳細資料](#edit-merchant-account)

* [重新驗證商家帳戶](#reauthenticate)

* [啟用或停用對商家帳戶的存取](#enable-disable-merchant-account)

## 建立商家帳戶詳細資料 {#create-merchant-account}

若要擷取商家帳戶的產品資料，請建立對應的帳戶記錄並啟用該帳戶的存取權。

>[!NOTE]
>
>若要在商家網路上建立實際帳戶，請前往該網路的網站。

1. 在主功能表中，按一下「**[!UICONTROL Library]>[!UICONTROL Products]**」，然後按一下「**[!UICONTROL Accounts]**」標籤。

1. 按一下&#x200B;**[!UICONTROL Create Account]**&#x200B;或&#x200B;**[!UICONTROL +]**。

   顯示的按鈕視瀏覽器寬度而定。

1. Select **[!UICONTROL Google Merchant Center]**&#x200B;或&#x200B;**[!UICONTROL Bing Merchant Center]** （針對[!DNL Microsoft Merchant Center]），然後按一下&#x200B;**[!UICONTROL Next]**。

1. 在[!UICONTROL Authenticate]標籤上，使用廣告商的認證在快顯視窗中完成登入，並授與要求的帳戶存取權。

   設定畫面會自動更新，驗證成功時顯示[!UICONTROL Authentication Successful]。 如果您需要重新開啟登入視窗，請按一下&#x200B;**[!UICONTROL Open login again]**。 如果您的瀏覽器封鎖視窗，請編輯您的瀏覽器設定以允許網站的快顯視窗。

1. 按一下&#x200B;**[!UICONTROL Next]**。

1. 在[!UICONTROL Create Account]標籤上，指定[商家帳戶設定](#merchant-account-settings)，包括帳戶名稱和商店ID。 保留&#x200B;**[!UICONTROL EF Account Type]**&#x200B;設為&#x200B;**[!UICONTROL Enabled]**&#x200B;以擷取產品資料。

1. 按一下&#x200B;**[!UICONTROL Save]**。

   在下次每日同步後即可使用產品資料。

## 編輯商家帳戶詳細資料 {#edit-merchant-account}

若要變更帳戶名稱、啟用或停用存取權，或重新整理連線，請編輯帳戶詳細資料。 您一次只能編輯一個商家帳戶。

>[!NOTE]
>
>若要編輯商家網路上的實際帳戶，請前往該網路的網站。

1. 在主功能表中，按一下「**[!UICONTROL Library]>[!UICONTROL Products]**」，然後按一下「**[!UICONTROL Accounts]**」標籤。

1. 透過下列其中一種方式Select該帳戶：

   * Select帳戶名稱旁的核取方塊，然後按一下大量動作工具列中的&#x200B;**[!UICONTROL Edit]**。

   * 將游標放在帳戶名稱上，按一下&#x200B;**[!UICONTROL ...]**，然後按一下&#x200B;**[!UICONTROL Edit]**。

1. 在[!UICONTROL Account Details]標籤上，編輯[商家帳戶設定](#merchant-account-settings)。

   您無法變更現有帳戶的產品來源、商店ID或時區。

1. 按一下&#x200B;**[!UICONTROL Save]**。

## 重新驗證商家帳戶 {#reauthenticate}

若要重新整理連線或更新許可權，請重新驗證帳戶。

1. [開啟商家帳戶設定以進行編輯](#edit-merchant-account)。

1. 在[!UICONTROL Account Details]標籤上的[!UICONTROL Account Authentication]中，按一下&#x200B;**[!UICONTROL Re authenticate]**。

1. 在快顯視窗中完成登入，並授與要求的帳戶存取權。

   驗證成功時，會儲存新的認證。

1. 如果您也變更了帳戶名稱或啟用狀態，請按一下&#x200B;**[!UICONTROL Save]**&#x200B;以儲存這些變更。

## 啟用或停用對商家帳戶的存取 {#enable-disable-merchant-account}

當您停用商家帳戶時，搜尋、社交和Commerce不會登入該帳戶，因此不會擷取更新的產品資料。 帳戶啟用時收集的資料仍會儲存，且使用產品資料建立的現有廣告不會根據摘要範本和摘要資料設定進行更新、暫停或刪除。 您稍後可以啟用帳戶以繼續擷取產品資料。

1. [開啟商家帳戶設定以進行編輯](#edit-merchant-account)。

1. 在[!UICONTROL Account Details]標籤上的[!UICONTROL Account Synchronization and Management]中，開啟或關閉&#x200B;**[!UICONTROL Account Enabled]**。

1. 按一下&#x200B;**[!UICONTROL Save]**。

## 商家帳戶設定 {#merchant-account-settings}

### [!UICONTROL Create Account]索引標籤

*僅限新帳戶*

**[!UICONTROL Account Name]：** （必要）在Search、Social和Commerce中為帳戶顯示的名稱。

**[!UICONTROL Store ID]：** （必要）商家中心帳戶或商店的識別碼。

**[!UICONTROL EF Account Type]：**&#x200B;搜尋、社交和Commerce是否存取該帳戶：

* *[!UICONTROL Enabled]* （預設）： Search、Social和Commerce可以登入帳戶以擷取產品資料。

* *[!UICONTROL Disabled]：*&#x200B;搜尋、社交和Commerce未登入帳戶或擷取更新的產品資料。

**[!UICONTROL Time Zone]：**&#x200B;帳戶的時區。 在有相符時區可用時，預設會選取廣告商的時區。 您無法變更現有帳戶的值。

### [!UICONTROL Account Details]索引標籤

*僅限現有帳戶*

**[!UICONTROL Account Name]：**&#x200B;在Search、Social和Commerce中為帳戶顯示的名稱。

**[!UICONTROL Store ID]：** （唯讀）商家中心帳戶或商店的識別碼。

**[!UICONTROL Time Zone]：** （唯讀）帳戶的時區。

**[!UICONTROL Account Enabled]：**&#x200B;搜尋、社交和Commerce是否存取帳戶以擷取產品資料。

**[!UICONTROL Re authenticate]：**&#x200B;使用重新整理連線或更新許可權。

>[!MORELIKETHIS]
>
>* [關於廣告網路帳戶](/help/search-social-commerce/manage/accounts/ad-network-account-about.md)
>* [實作 [!DNL Google Ads] 購物行銷活動](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
>* [實作 [!DNL Microsoft Advertising] 購物行銷活動](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)
