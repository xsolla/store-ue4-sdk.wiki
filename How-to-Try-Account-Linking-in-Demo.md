You can implement the following features by linking the player’s account on different platforms to the main account:
*   automatic player identification on different platforms
*   managing a single cross-platform inventory on different platforms

You can use demo maps to check the linking of platform accounts to the main account for a pre-set Publisher Account project.

**Note:** You can link only one account of each platform to the main account. 

To try account linking in a demo project:
1. Go to your UE project in Unreal Editor.
2. <a name="s_2_setting_platform_account"></a>Set up the demo map to enter the application via the platform account:
    1. Go to **Settings > Project Settings > Plugins > Xsolla Login**. Enable the **Use Cross-Platform Account Linking** option. Specify **Platform** and **Platform Account ID**.
    2. Go to **Settings > Project Settings > Plugins > Xsolla Store**. Enable the **Use Cross-Platform Account Linking** option. Select the same **Platform** as in **Xsolla Login**.
3. Start the **Demo** demo map from the **Content Browser > Xsolla Content > Maps** folder. The demo simulates authentication via the platform account, so you automatically authenticate and enter the **Demo_Store** demo map.
4. Click **Account linking** in the demo map. The demo project will open in the default browser simulating the start of the application on another platform.
5. Click **Create an account.**
6. Specify **Email** and **Password**. Click **Accept and create.** 
7. Select an item in the catalog and click **Buy on Xsolla**. Purchase the item using one of the [test bank cards](https://developers.xsolla.com/api/v1/buy-button/#api_store_ui_test_cards). Close the receipt.
8. Click on the email at the top of the screen to open the menu. Click **Inventory**. Make sure that the purchased item is available in the inventory.
9. <a name="s_9_getting_code"></a>Click **Get code**. Click **Request the code** in the opened window. Write down the received account linking code.
10. Go to the UE demo map.
11. Enter the received account linking code (see step [9](#s_9_getting_code)) and click **Confirm**.
12. Now the platform account is linked to the main account. Make sure that the purchased item is available in the inventory of the demo map.
13. <a name="s_13_getting_code"></a>Since this account is already linked to the main account, you can get the account linking code from it. Click **Get linking code**. Write down the received code.
14. Set up the demo map to enter the application via another platform account (see step [2](#s_2_setting_platform_account)). The **Publishing platform** should be different from the one selected in step [2](#s_2_setting_platform_account).
15. Start the **Demo_Login** demo map from the **Content Browser > Xsolla Content > Maps** folder.
16. Make sure the player’s inventory is empty.
17. Click **Account linking**. Stay in the UE demo map.
18. Enter the received account linking code (see step [13](#s_13_getting_code)) and click **Confirm**.
19. Now the account from the new platform is also linked to the main account. Make sure that the purchased item is available in the inventory of the UE demo map.

Follow the [recipe](https://developers.xsolla.com/ru-ru/recipes/player-inventory/cross-inventory/) to configure account linking for your project.

