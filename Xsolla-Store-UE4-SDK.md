Xsolla Store UE4 SDK is used to integrate [Xsolla Store API](https://developers.xsolla.com/store-api/) methods with apps based on [Unreal Engine](https://www.unrealengine.com/).

Before using the plugin, you need to set up Store and Login in your Publisher Account.
For the integration you will need **Project ID**, shown in Project settings >Project ID and **Login ID**, shown in Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.


The solution works for:
* Managing your in-game store
* Selling virtual items


To integrate Store UE4 SDK:
1. Set up the Virtual Items module in your Publisher Account:
    1. Go to Store > Virtual Items.
    2. Create item groups.
    3. Create items, specifying the following for each of them:
         1. One or more groups that the item should belong to.
         2. SKU.
         3. Name and short description.
         4. Prices in real and virtual currencies.
         5. Image.
    4. Turn on group display in Store.
2.  Download the plugin for the Unreal Engine project from **Unreal Engine Marketplace** or **Github**.
3.  [Set up](#installing-and-Setting-up-the-Plugin) the plugin for your UE project.


## Demo

The integration demo is available in the **Content Browser > Xsolla Content > Maps** folder. You can use it as an example.

By default, demo uses Xsolla **Project ID** and **Login  ID** of pre-set Publisher Account project that has fully configured store.

3 Demo maps are provided:
* **Demo_Login** with use of the Login module only.
* **Demo_Store** with use of the Store module only. No registration required to test the Store.
* **Demo** with Login and Store modules connected.

Default values for the Demo maps:
* Login ID: e6dfaac6-78a8-11e9-9244-42010aa80004
* Username: xsolla
* Email: support@xsolla.com
* Password: xsolla
* Project ID = 44056

## Installing and Setting up the Plugin


You can complete the following settings using the Github repository or Unreal Engine Marketplace.

To configure via [Unreal Engine Marketplace](https://www.unrealengine.com/marketplace/en-US/store):

1. Download the [Epic Games Launcher](https://www.epicgames.com/unrealtournament/download).
2. Go to **Epic Games Launcher > Unreal Engine > Marketplace** and search for **Xsolla Store SDK** there.
3. **Download** the plugin and **Install to Engine**.
4. Open your UE project in Unreal Editor.
5. **For Blueprint projects only**:
    1. Compile your UE project.
    2. Go to the **Content Browser** and add a New C++ Class with the None parent node.
6. Go to **Settings > Plugins > Installed >Xsolla Store SDK** and put the tick to the **Enabled** checkbox, and save the settings by **Restart Now** button
7. Go to **Settings > Project Settings > Plugins > Xsolla Login SDK**  and fill in the **Project ID**, shown in Publisher Account > Project settings > Project ID  and the **Login ID**, shown in Publisher Account > Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
8. Go to **Content Browser > View Options** and put the ticks to the **Show Engine Content** and **Show Plugin Content** checkbox.
9. Go to **Content Browser > Xsolla Content > Maps** and launch the **Demo** map of the game. 
10. Use [JWT validation](#jwt-validation) to make authentication more secure (optional).
11. Design the user interface following the [documentation](https://docs.unrealengine.com/en-US/Engine/UMG/index.html).
12. Set up [events processing](https://github.com/xsolla/store-ue4-sdk/wiki/Xsolla-Login-UE4-SDK#setting-up-events-processing).
13. Go to **Content Browser > Xsolla Content > Demo > Maps > Demo_Login**  and create a new user. The user’s email must match the Owner’s email at **Publisher Account > Company settings > Users**. Check for confirmation email.
14. [Test the payment process](#testing-the-payment-process).


To configure via Github repository:

1. **Clone** or **Download** **Xsolla Store SDK** repository on Github.
2. Add a folder with **Xsolla Store SDK** to your UE project.
3. Open your UE project in Unreal Editor.
4. **For Blueprint projects only**:
    1. Compile your UE project.
    2. Go to the **Content Browser** and add a New C++ Class with the None parent node.
5. Go to **Settings > Plugins > Installed >Xsolla Store SDK** and put the tick to the **Enabled** checkbox, and save the settings by **Restart Now** button
6. Go to **Settings > Project Settings > Plugins > Xsolla Login SDK**  and fill in the **Project ID**, shown in Publisher Account > Project settings > Project ID  and the **Login ID**, shown in Publisher Account > Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
7. Go to **Content Browser > View Options** and put the ticks to the **Show Engine Content** and **Show Plugin Content** checkbox.
8. Go to **Content Browser > Xsolla Content > Maps** and launch the **Demo** map of the game.
9. Use [JWT validation](#jwt-validation) to make authentication more secure (optional).
10. Design the user interface following the [documentation](https://docs.unrealengine.com/en-US/Engine/UMG/index.html).
11. Set up [events processing](https://github.com/xsolla/store-ue4-sdk/wiki/Xsolla-Login-UE4-SDK#setting-up-events-processing).
12. Go to **Content Browser > Xsolla Content > Demo > Maps > Demo_Login**  and create a new user. The user’s email must match the Owner’s email at **Publisher Account > Company settings > Users**. Check for confirmation email.
13. [Test the payment process](#testing-the-payment-process).

## Testing the payment process

After a successful configuration of a plugin you can test the payment process at your Store.
By default all payments are in the sandbox mode and you can use a test bank card to simulate a successful payment process.

[List of bank cards to be used for testing](https://developers.xsolla.com/api/v2/pay-station/#api_payment_ui_test_cards)

To test the payment process by making real payments, be sure that you have a signed contract with Xsolla and removed the tick from the **sandbox mode** checkbox in the **Project Settings**.

## Xsolla Store SDK Nodes

### REST API

#### Update Virtual Items

Update the list of virtual items available for the configured project.


#### Update Item Groups

Update the list of item groups.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| Locale        |string | (optional) Desired payment locale. Leave empty to use the default value.      |


#### Update Inventory

Update the list of purchased virtual items.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |


#### Fetch Payment Token

Initiate item purchase session and fetch token for payment console.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |
| ItemSKU       |string | Desired item SKU. **Required.**                                           |
| Currency      |string | (optional) Desired payment currency. Leave empty to use the default value.    |
| Country       |string | (optional) Desired payment country ISO code. Leave empty to use the default value.       |
| Locale        |string | (optional) Desired payment locale. Leave empty to use the default value.                 |


#### Fetch Cart Payment Token

Initiate cart purchase session and fetch token for payment console.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |
| Currency      |string | (optional) Desired payment currency. Leave empty to use default value.    |
| Country       |string | (optional) Desired payment country ISO code. Leave empty to use default value.       |
| Locale        |string | (optional) Desired payment locale. Leave empty to use default value.                 |


#### Launch Payment Console

Open payment console for provided access token.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |

#### Check Order

Check a pending order status by its ID.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |
| OrderId       |int32  | Unique order ID                                                           |

#### Create Cart

Create a new cart.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |

####  Clear Cart

Remove all items from cart.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |

#### Update Cart

Update cart content.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |

#### Add To Cart

Add an item to the cart and change its quantity.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |
| ItemSKU       |string | Desired item SKU. **Required.**                                           |
| Quantity      |int32  | Quantity of the item that is being added. **Required.**                                |

#### Remove From Cart

Completely remove an item from the cart.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| AuthToken     |string | User authorization token. **Required.**                                   |
| ItemSKU       |string | Desired item SKU. **Required.**                                           |


### Data access

#### Get Store Controller

Gets **XsollaStoreController** to use all store data access nodes. 

#### Get Virtual Items

Get the list of cached virtual items filtered by Category.

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| GroupFilter   |string | Group ID to filter by. Leave empty to get **all items**.                   |

<details><summary>Example</summary>
  <img src="https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/store_getvirtualitems.png"></img>
</details>

#### Get Virtual Items Without Group

Get the list of cached virtual items without any Category provided.

#### Get Items Data

Get all cached items data, including groups info.

<details><summary>Example: Get all items info</summary>
  <img src="https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/store_getitemsdata.png"></img>
</details>

<details><summary>Example: Get groups info</summary>
  <img src="https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/store_getitemsgroups.png"></img>
</details>

#### Get Cart

Get cached cart data.

<details><summary>Example</summary>
  <img src="https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/store_getcart.png"></img>
</details>

#### Get Inventory

Get cached inventory data.

<details><summary>Example</summary>
  <img src="https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/store_getinventory.png"></img>
</details>

#### Get Pending Paystation URL

Get pending PayStation URL to be opened in browser.

#### Get Currency Library

Get the currency-format data table.


### Utilities

#### Format Price

Format store price using [currency-format library](https://github.com/xsolla/currency-format).

*Input Data Pins*

| Name          | Type  | Description                                                               |
| :---          | :---  | :---                                                                      |
| Amount        |float  | Amount of money                                                              |
| Currency      |string | Currency to apply                                                        |

<details><summary>Example</summary>
  <img src="https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/store_formatprice.png"></img>
</details>

