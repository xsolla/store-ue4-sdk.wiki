## Contents
- [Overview](#overview)
- [Integration](#integration)
- [Demo](#demo)
- [Installing the Plugin](#installing-the-plugin)
- [Setting up the Plugin](#setting-up-the-plugin)
- [Setting up Events Processing](#setting-up-events-processing)
- [Testing the Payment Process](#testing-the-payment-process)
- [Xsolla Store SDK Nodes](#xsolla-store-sdk-nodes)


## Overview

Xsolla Store UE4 SDK is used to integrate [Xsolla Store API](https://developers.xsolla.com/store-api/) methods with apps based on [Unreal Engine](https://www.unrealengine.com/).


The login Json Web Token (JWT) is used for authentication.


The solution is used for:
*   managing your in-game store
*   selling virtual items
*   managing user inventory
*   managing user attributes
*   cross-platform account linking. To enable this feature, please email the Xsolla integration team ([integration@xsolla.com](mailto:integration@xsolla.com)).


## Integration

Before using the plugin, you need to set up Store and Login in your [Publisher Account](https://publisher.xsolla.com/signup?store_type=sdk). For the integration you will need **Project ID** found in **Project settings >Project ID** and **Login ID** found in **Login settings > Login ID** in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.

To integrate the Store UE4 SDK:



1. Set up the Virtual Items module in your [Publisher Account](https://publisher.xsolla.com/signup?store_type=sdk):
    1. Go to **Store > Virtual Items**.
    2. Create item groups.
    3. Create items, specifying the following for each of them:
        1. one or more groups that the item should belong to
        2. SKU
        3. name and a short description
        4. prices in real and virtual currencies
        5. item property
        6. image
    4. Change the group status to **Enabled**. Turn on group display in Store.
2. [Install](#Installing-the-Plugin) and [set up](#Setting-up-the-Plugin)  the plugin for your UE project.


## Demo

The integration demo is available in the **Content Browser > Xsolla Content > Maps** folder. You can use it as an example.

Please note that the correct work of the demo maps is provided for the latest versions of UE.

By default, demo uses Xsolla **Project ID** and **Login ID** of the pre-set Publisher Account project that has a fully configured store.

Three demo maps are provided:
*   **Demo_Login** with the use of the Login module only.
*   **Demo_Store** with the use of the Store module only. No registration required to test the Store module.
*   **Demo** with Login and Store modules connected.

Default values for the Demo maps:
*   login ID: e6dfaac6-78a8-11e9-9244-42010aa80004
*   username: xsolla
*   email: support@xsolla.com
*   password: xsolla
*   project ID = 44056


## Installing the Plugin


Xsolla Store UE SDK is available via the [Unreal Engine Marketplace](https://www.unrealengine.com/marketplace/en-US/store) and GitHub repository.


To install the plugin via the Unreal Engine Marketplace:
1. Download the [Epic Games Launcher](https://www.epicgames.com/unrealtournament/download).
2. Go to **Epic Games Launcher > Unreal Engine > Marketplace** and search for the Xsolla SDK there.
3. **Download** the plugin and click **Install to Engine**.

To install the plugin via the GitHub repository:
1. **Clone or download **Xsolla Store plugin for UE repository on [GitHub](https://github.com/xsolla/store-ue4-sdk).
2. Add a folder with the Xsolla Store plugin for UE to your UE project.


## Setting up the Plugin


To set up the plugin:
1. Open your UE project in Unreal Editor.
2. **For Blueprint projects only:**
    1. Compile your UE project.
    2. Go to the Content Browser and add a New C++ Class with the None parent node.
3. Go to **Settings > Plugins > Installed >Xsolla SDK**, put the tick to the **Enabled** checkbox, and save the settings by clicking the **Restart Now** button.
4. Go to **Settings > Project Settings > Plugins > Xsolla Login** and fill in the **Login ID** found in **Publisher Account > Login settings > Login ID** in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
5. Go to **Settings > Project Settings > Plugins > Xsolla Login** and fill in the **Project ID** found in **Publisher Account > Project settings > Project ID** and the **Login ID** found in **Publisher Account > Login settings > Login ID**in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
6. Go to **Content Browser > View Options** and put the ticks to the **Show Engine Content** and **Show Plugin Content** checkbox.
7. Go to **Content Browser > Xsolla Content > Maps**and launch the Demo map of the game.
8. Customize the integration demo settings if needed:
    3. Follow [documentation](https://docs.unrealengine.com/en-US/Engine/UMG/index.html) to customize the user interface.
    4. Set up [events processing](#Settingup-Events-Processing).
9. Go to **Content Browser > Xsolla Content > Demo > Maps > Demo_Login** and create a new user. Check for confirmation email.
10. [Test the payment process](#Testing-the-Payment-Process).

## Setting up Events Processing


**Info:** Events are key actions that a user performs during the authentication process.


Processing of events is already set up in the integration demo. You can use it and change the settings appropriately:

*   _If the plugin is installed from the Epic Games Launcher_, open your UE project in Unreal Editor and go to **Xsolla Content > Demo >W_Demo**.
*   _If the plugin is installed from GitHub_, open your UE project in Unreal Editor and go to **Plugins > Xsolla > Content > Demo >W_Demo**.

**Note:** If you could not find the files mentioned above in Unreal Editor, go to **View Options** and tick the **Show Plugin Content** box.


To try the demo widget in the UE project:
1. Open your UE project in Unreal Editor.
2. Go to **Blueprints > Open Level Blueprint**and add nodes as shown in the picture below: 

![Adding_nodes](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store0.png "Adding_nodes")

3. Compile the Blueprint/C++ class and play the level.

You can also use your own authentication interface and set up your own project’s events as follows:

1. Open your UE project in Unreal Editor.
2. Follow [documentation](https://docs.unrealengine.com/en-us/Engine/UMG) to add and design the interface for user authentication.
3. Open the authentication interface in the **Graph** view.
4. Add and set up [Xsolla SDK nodes](#Xsolla-Store-SDK-Nodes) described below.
5. Compile the Blueprint/C++ class and play the level.


## Testing the Payment Process


After a successful configuration of a plugin you can test the payment process at your Store. By default all payments are in the sandbox mode and you can use a [test bank card](https://developers.xsolla.com/api/v2/pay-station/#api_payment_ui_test_cards) to simulate a successful payment process.


To test the payment process by making real payments, be sure that you have signed a contract with Xsolla, and remove the tick from the sandbox mode checkbox in the Project Settings.


## Xsolla Store SDK Nodes


Xsolla Store UE4 SDK provides the following groups of nodes:
* [Catalog](#Catalog)
* [Cart](#Cart)
* [Inventory](#Inventory)
* [Payment](#Payment)
* [Virtual Currencies](#Virtual-Currencies)
* [Utils and other](#Utils-and-other)


### Catalog


<details>
<summary><strong>Update Virtual Items</strong></summary>

Updates the list of virtual items available for the configured project.

![Update_Virtual_Items_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store1.png "Update_Virtual_Items_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|SuccessCallback|Callback function called after the local cache of virtual items was successfully updated.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


<details>
<summary><strong>Update Item Groups</strong></summary>

Updates the list of item groups.


![Update_Item_Groups_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store2.png "Update_Item_Groups_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|Locale<br>**string**|(Optional) Desired item groups locale. Leave empty to use default value.|
|SuccessCallback|Callback function called after the local cache of virtual item groups was successfully updated.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>

<details>
<summary><strong>Get Virtual Items</strong></summary>

Gets the list of cached virtual items filtered by Category.


![Get_Virtual_Items_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store3.png "Get_Virtual_Items_Blueprint")

_Inputs_


|Name|Description|
|:------|:-------------|
|GroupFilter<br>**string**|Group which the items should be received for.|
</details>


<details>
<summary><strong>Get Virtual Items Without Group</strong></summary>

Gets the list of cached virtual items without any Category provided.


![Get_Virtual_Items_Without_Group_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store4.png "Get_Virtual_Items_Without_Group_Blueprint")
</details>


<details>
<summary><strong>Get Items Data</strong></summary>

Gets all cached items data including groups info.


![Get_Items_Data_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store5.png "Get_Items_Data_Blueprint")

</details>


### Cart


<details>
<summary><strong>Create Cart</strong></summary>

Creates a new cart.

_Inputs_


|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|SuccessCallback|Callback function called after successful cart creation.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>

<details>
<summary><strong>Clear Cart</strong></summary>

Removes all items from the cart.


![Clear_Cart_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store6.png "Clear_Cart_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|CartId<br>**int**|(Optional) Identifier of cart to be cleared. Current user cart will be cleared if empty.|
|SuccessCallback|Callback function called after successful cart clearing.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


<details>
<summary><strong>Update Cart</strong></summary>

Updates cart content.

![Update_Cart_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store7.png "Update_Cart_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|CartId<br>**int**|(Optional) Identifier of cart to be updated. Current user cart will be updated if empty.|
|SuccessCallback|Callback function called after the local cache of cart items was successfully updated.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


<details>
<summary><strong>Add to Cart</strong></summary>

Adds an item to the cart and change its quantity.

![Add_to_Cart_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store8.png "Add_to_Cart_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|CartId<br>**int**|(Optional) Identifier of cart to which item will be added. Current user cart will be modified if empty.|
|ItemSKU<br>**string**|Desired item SKU.|
|Quantity<br>**int**|Amount of items to be added to cart.|
|SuccessCallback|Callback function called after adding a new item to cart successfully.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


<details>
<summary><strong>Remove From Cart</strong></summary>

Completely removes an item from the cart.



![Remove_From_Cart_Blueplint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store9.png "Remove_From_Cart_Blueplint")


_Inputs_


|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|CartId<br>**int**|(Optional) Identifier of cart from which item will be removed. Current user’s cart will be modified if empty.|
|ItemSKU<br>**string**|Desired item SKU.|
|SuccessCallback|Callback function called after removing an item from cart successfully.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>


<details>
<summary><strong>Get Cart</strong></summary>

Gets cached cart data.



![Get_Cart_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store10.png "Get_Cart_Blueprint")

</details>

### Inventory


<details>
<summary><strong>Update Inventory</strong></summary>

Updates the list of purchased virtual items.

![Update_Inventory_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store11.png "Update_Inventory_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|SuccessCallback|Callback function called after the local cache of purchased virtual items was successfully updated.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


<details>
<summary><strong>Consume Inventory Item</strong></summary>

Consumes an inventory item




![Consume_Inventory_Item_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store12.png "Consume_Inventory_Item_Blueprint")


_Inputs_

|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|ItemSKU<br>**string**|Desired item SKU.|
|Quantity<br>**int**|Items quantity. If the item is uncountable, the value should be zero.|
|InstanceID<br>**string**|Instance item ID. If the item is countable, the value should be empty.|
|SuccessCallback|Callback function called after successful inventory item consumption.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>



<details>
<summary><strong>Get Inventory</strong></summary>

Gets cached inventory data.


![Get_Inventory_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store13.png "Get_Inventory_Blueprint")

</details>

### Payment 

<details>
<summary><strong>Fetch Payment Token</strong></summary>

Initiates an item purchase session and fetch a token for a payment console.



![Fetch_Payment_Token_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store14.png "Fetch_Payment_Token_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|ItemSKU<br>**string**|Desired item SKU.|
|Currency<br>**string**|(Optional) Desired payment currency. Leave empty to use a default value.|
|Country<br>**string**|(Optional) Desired payment country ISO code. Leave empty to use a default value.|
|Locale<br>**string**|(Optional) Desired payment locale. Leave empty to use a default value.|
|SuccessCallback|Callback function called after the local cache of virtual currency balance was successfully updated.|
|ErrorCallback|Callback function called after request resulted with an error.|
</details>


<details>
<summary><strong>Fetch Cart Payment Token</strong></summary>

Initiates a cart purchase session and fetch a token for payment console.


![Fetch_Cart_Payment_Token_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store15.png "Fetch_Cart_Payment_Token_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|CartId<br>**string**|(Optional) Identifier of cart to be purchased. Current user cart will be purchased if empty.|
|Currency<br>**string**|(Optional) Desired payment currency. Leave empty to use a default value.|
|Country<br>**string**|(Optional) Desired payment country ISO code. Leave empty to use a default value.|
|Locale<br>**string**|(Optional) Desired payment locale. Leave empty to use a default value.|
|SuccessCallback|Callback function called after the local cache of virtual currency balance was successfully updated.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>

<details>
<summary><strong>Launch Payment Console</strong></summary>

Opens a payment console for the provided access token.



![Launch_Payment_Console_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store16.png "Launch_Payment_Console_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|AccessToken<br>**string**|Payment token used during purchase processing.|


_Outputs_


|Name|Description|
|:------|:-------------|
|BrowserWidget<br>**UserWidget**|Widget>**UserWidget**|Widget to represent payment form. Can be set in project settings.|
</details>


<details>
<summary><strong>Check Order</strong></summary>

Checks a pending order status by its ID.


![Check_Order_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store17.png "Check_Order_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|OrderId<br>**int**|Identifier of order to be checked.|
|SuccessCallback|Callback function called after successful order check. Order status will be received.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>



<details>
<summary><strong>Get Pending Paystation URL</strong></summary>

Gets a pending Pay Station URL to be opened in the browser.



![Get_Pending_Paystation_URL_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store18.png "Get_Pending_Paystation_URL_Blueprint")

</details>

### Virtual Currencies


<details>
<summary><strong>Update Virtual Currencies</strong></summary>

Updates the list of virtual currencies.



![Update_Virtual_Currencies_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store19.png "Update_Virtual_Currencies_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|SuccessCallback|Callback function called after the local cache of virtual currencies was successfully updated.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>


<details>
<summary><strong>Update Virtual Currency Packages</strong></summary>

Updates the list of virtual currency packages.

![Update_Virtual_Currency_Packages_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store20.png "Update_Virtual_Currency_Packages_Blueprint")

_Inputs_

|Name|Description|
|:------|:-------------|
|SuccessCallback|Callback function called after the local cache of virtual currency packages was successfully updated.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


<details>
<summary><strong>Update Virtual Currency Balance</strong></summary>

Updates virtual currency balance.


![Update_Virtual_Currency_Balance_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store21.png "Update_Virtual_Currency_Balance_Blueprint")


_Inputs_

|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|SuccessCallback|Callback function called after the local cache of virtual currency balance was successfully updated.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>



<details>
<summary><strong>Get Virtual Currency</strong></summary>

Gets virtual currency with specified SKU.


![Get_Virtual_Currency_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store22.png "Get_Virtual_Currency_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|CurrencySKU<br>**string**|Desired currency SKU.|
|SuccessCallback|Callback function called after successful request for specified virtual currency data.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


<details>
<summary><strong>Get Virtual Currency Package</strong></summary>

Gets virtual currency with specified SKU.


![Get_Virtual_Currency_Package_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store23.png "Get_Virtual_Currency_Package_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|PackageSKU<br>**string**|Desired currency package SKU.|
|SuccessCallback|Callback function called after successful request for specified virtual currency package data.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>


<details>
<summary><strong>Buy Item With Virtual Currency</strong></summary>

Buys an item using virtual currency.


![Buy_Item_With_Virtual_Currency_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store24.png "Buy_Item_With_Virtual_Currency_Blueprint")


_Inputs_


|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|ItemSKU<br>**string**|Desired item SKU.|
|CurrencySKU<br>**int**|Currency to buy a virtual item with.|
|SuccessCallback|Callback function called after successful item purchase.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>

<details>
<summary><strong>Get Virtual Currency Data</strong></summary>

Gets a list of cached virtual currencies.


![Get_Virtual_Currency_Data_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store25.png "Get_Virtual_Currency_Data_Blueprint")
</details>


<details>
<summary><strong>Get Virtual Currency Packages</strong></summary>

Gets a list of cached virtual currency packages.

![Get_Virtual_Currency_Packages_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store26.png "Get_Virtual_Currency_Packages_Blueprint")
</details>


<details>
<summary><strong>Get Virtual Currency Balance</strong></summary>

Gets cached virtual currencies balance.


![Get_Virtual_Currency_Balance_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store27.png "Get_Virtual_Currency_Balance_Blueprint")
</details>


### Utils and other


<details>
<summary><strong>Get Currency Library</strong></summary>

Gets the currency-format data table.
</details>

<details>
<summary><strong>Format Price</strong></summary>

Formats store price using [currency-format library](https://github.com/xsolla/currency-format).


![Format_Price_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Store28.png "Format_Price_Blueprint")

_Inputs_


|Name|Description|
|:------|:-------------|
|Amount<br>**float**|Amount of money.|
|Currency<br>**string**|Currency to apply.|

</details>


