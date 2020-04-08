## Contents
- [Main Info](#Main-Info)
- [Integration](#integration)
- [Demo](#demo)
- [Installing the Plugin](#installing-the-plugin)
- [Setting up the Plugin](#setting-up-the-plugin)
- [Setting up Events Processing](#setting-up-events-processing)
- [Xsolla Login SDK Nodes](#xsolla-login-sdk-nodes)

## Main Info
Xsolla Login UE4 SDK is used to integrate [Xsolla Login API](https://developers.xsolla.com/api/v2/login/) methods with apps based on [Unreal Engine](https://www.unrealengine.com/).

Main features:
*   authentication via login and password
*   sign up
*   email confirmation
*   password reset
*   authentication via Steam session_ticket
*   authentication through Steam account by opening a login form in the in-game browser
*   cross-platform account linking. To enable this feature, please email the Xsolla integration team ([integration@xsolla.com](mailto:integration@xsolla.com)).

The solution is used for:
*   storing user data on the Xsolla’s side
*   authenticating via email/username and password
*   authenticating via Steam


## Integration


Before using the plugin, you need to set up Login in your Publisher Account. For the integration you will need **Login ID** found in **Login settings > Login ID** in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.


To integrate the Login UE4 SDK:
1. Set up Login in your [Publisher Account](https://publisher.xsolla.com/signup?store_type=sdk):
    1. Create a new Login and specify a **Login name**.
    2. Go to **General settings** > **URL** block.
    3. Specify the **Callback URL** to redirect the user to after authentication (optional).
2. [Install](#Installing-the-Plugin) and [set up](#Setting-up-the-Plugin) the plugin for your UE4 project.

## Demo


The integration demo is available in the **Content Browser > Xsolla Content > Maps** folder. You can use it as an example.


Please note that the correct work of the demo maps is provided for the latest versions of UE.


 You can use it as an example. Default values for the **Demo_Login**map:
*   login ID: e6dfaac6-78a8-11e9-9244-42010aa80004
*   username: xsolla
*   email: support@xsolla.com
*   password: xsolla

## Installing the Plugin


Xsolla Login UE SDK is available via the [Unreal Engine Marketplace](https://www.unrealengine.com/marketplace/en-US/store) and GitHub repository.


To install the plugin via the Unreal Engine Marketplace:
1. Download the [Epic Games Launcher](https://www.epicgames.com/unrealtournament/download).
2. Go to **Epic Games Launcher > Unreal Engine > Marketplace** and search for Xsolla SDK there.
3. **Download** the plugin and **Install to Engine**.

To install the plugin via the GitHub repository:
1. **Clone or download** Xsolla Store plugin for UE repository on [Github](https://github.com/xsolla/store-ue4-sdk).
2. Add a folder with Xsolla Store plugin for UE to your UE project.

## Setting up the Plugin


To set up the plugin:
1. Open your UE project in Unreal Editor.
2. **For Blueprint projects only:**
    1. Compile your UE project.
    2. Go to the **Content Browser** and add a New C++ Class with the None parent node.
3. Go to **Settings > Plugins > Installed > Xsolla SDK**, put the tick to the **Enabled** checkbox, and save the settings by clicking the **Restart Now** button.
4. Go to **Settings > Project Settings > Plugins > Xsolla Login** and fill in the **Login ID** found in **Publisher Account > Login settings > Login ID** in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format. Set up [other parameters](#Xsolla-Login-Settings) if needed.
5. Go to **Content Browser > View Options** and put the ticks to the **Show Engine Conten**t and **Show Plugin Content**checkboxes.
6. Go to **Content Browser > Xsolla Content > Maps** and launch the **Demo_Login** map of the game.
7. Customize the integration demo settings if needed:
    1. Customize the user interface following the [documentation](https://docs.unrealengine.com/en-US/Engine/UMG/index.html).
    2. Set up [events processing](#Setting-up-Events-Processing).

### Xsolla Login Settings


|Parameter|Description|
|:--------|:----------|
|Login project ID|**Login ID** from your Publisher Account. **Required**.|
|Callback URL|URL to redirect the user to after registration/authentication or password reset. Must be identical to the **Callback URL** specified in Publisher Account in **Login settings**.<br>**Required if there are several Callback URLs.**|
|User data storage|The storage to save user data to. Must be 'Xsolla storage'.|
|JWT validation URL|Server URL to validate the JWT on your side.<br>**Required if you want to have custom JWT validation**.|



## Setting up Events Processing


**Info:** Events are key actions that a user performs during the authentication process.


Processing of the events is already set up in the integration demo. You can use it and change the settings accordingly:
*   _If the plugin is installed from Epic Games Launcher_, open your UE project in Unreal Editor and go to **Xsolla Content > Demo > W_LoginWidget**.
*   _If the plugin is installed from GitHub_, open your UE project in Unreal Editor and go to **Plugins > Xsolla > Content > Demo > W_LoginWidget**.

**Note:** If you could not find the files mentioned above in Unreal Editor, go to **View Options** and tick the **Show Plugin Conten**t box.


To try the demo widget in the UE project:

1. Open your UE project in Unreal Editor.
2. Go to **Blueprints > Open Level Blueprint**and add nodes as shown in the picture below: 

![Adding_nodes](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login0.png "Adding_nodes")

3. Compile the Blueprint/C++ class and play the level.

You can also use your own authentication interface and set up your own project’s events as follows:

1. Open your UE project in Unreal Editor.
2. Follow [documentation](https://docs.unrealengine.com/en-us/Engine/UMG) to add and design the interface for user authentication.
3. Open the authentication interface in the **Graph** view.
4. Add and set up [Xsolla SDK nodes](#Xsolla-Login-SDK-Nodes) described below.
5. Compile the Blueprint/C++ class and play the level.


## Xsolla Login SDK Nodes
Xsolla Login UE4 SDK provides the following nodes:
  * [Xsolla Login Subsystem](#xsolla-login-subsystem)
  * [Initialize](#initialize)
  * [Sign up User](#sign-up-user)
  * [Authenticate User](#authenticate-user)
  * [Reset User Password](#reset-user-password)
  * [Validate Token](#validate-token)
  * [Get Social Authentication URL](#get-social-authentication-url)
  * [Launch Social Authentication](#launch-social-authentication)
  * [Set Token](#set-token)
  * [Authenticate With Session Ticket](#authenticate-with-session-ticket)
  * [Update User Attributes](#update-user-attributes)
  * [Modify User Attributes](#modify-user-attributes)
  * [Remove User Attributes](#remove-user-attributes)
  * [Get Login Data](#get-login-data)
  * [Drop Login Data](#drop-login-data)
  * [Get Login Settings](#get-login-settings)
  * [Get Token Parameter](#get-token-parameter)
  * [Get Pending Social Authentication URL](#get-pending-social-authentication-url)
  * [Get User Attributes](#get-user-attributes)
  * [Get Session Ticket](#get-session-ticket)

### Xsolla Login Subsystem

Node to access Login SDK functionality.



![Xsolla_Login_Subsystem_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login1.png "Xsolla_Login_Subsystem_Blueprint")



### Initialize

Initialize the subsystem with provided Project ID and Login ID. Used to override project settings.


![Initialize_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login2.png "Initialize_Blueprint")

<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|InProjectId<br>**string**|New project id value.|
|InLoginProjectId<br>**string**|New login project id value.|

</details>



### Sign up User


Adds a new user to the database.


![Sign_Up_User_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login3.png "Sign_Up_User_Blueprint")


<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|Username<br>**string**|Username. **Required**.|
|Password<br>**string**|Password. **Required**.|
|Email<br>**string**|Email. **Required.**|
|SuccessCallback|Callback function called after successful user registration. Account confirmation message will be sent to the specified email.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

### Authenticate User


Authenticates the user by the username and password specified via the authentication interface.


![Authenticate_User_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login4.png "Authenticate_User_Blueprint")


<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|Username<br>**string**|Username. **Required**.|
|Password<br>**string**|Password. **Required**.|
|SuccessCallback|Callback function called after successful user authentication. Authentication data including the JWT will be received.|
|ErrorCallback|Callback function called after the request resulted with an error.|
|bRememberMe<br>**boolean**|Whether the user agrees to save the authentication data. Default is 'false'.|
</details>

### Reset User Password


Resets the user password. The user will receive a password change verification [message](https://developers.xsolla.com/recipes/login/email-customization/).


![Reset_User_Password_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login5.png "Reset_User_Password_Blueprint")


<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|Username<br>**string**|Username. **Required**|
|SuccessCallback|Callback function called after successful user password reset.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


### Validate Token


Validates if the JWT generated for the successfully authenticated user is not expired.

<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|SuccessCallback|Callback function called after successful token validation.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


### Get Social Authentication URL

Gets the URL for authentication via the specified social network.

![Get_Social_Authentication_URL_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login6.png "Get_Social_Authentication_URL_Blueprint")


<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|ProviderName<br>**string**|Name of a social network. The provider must be enabled for the project. **Required**.|
|SuccessCallback|Callback function called after the URL for social authentication was successfully received.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


### Launch Social Authentication

Opens social authentication URL in browser.

![Launch_Social_Authentication_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login7.png "Launch_Social_Authentication_Blueprint")


<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|SocialAuthenticationUrl<br>**string**|URL with a social network authentication form.|
|bRememberMe<br>**boolean**|Whether the user agrees to save the authentication data. Default is 'false'.|
</details>

<details>
<summary><i>Outputs</i></summary>

|Name|Description|
|:---|:----------|
|BrowserWidget<br>**UserWidget**|Widget to represent the social network authentication form. Can be set in project settings.|
</details>


###  Set Token


Sets a new value of a JWT (used when the JWT is obtained via social network authentication or in a different way).

![Set_Token_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login8.png "Set_Token_Blueprint")


<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|Token<br>**string**|User authentication token.|

</details>

### Authenticate With Session Ticket


Authenticates users by exchanging platform specific session ticket to a JWT.

![Authenticate_With_Session_Ticket_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login9.png "Authenticate_With_Session_Ticket_Blueprint")


<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|ProviderName<br>**string**|Platform which the session ticket was obtained on.|
|SessionTicket<br>**string**|Session ticket.|
|AppId<br>**string**|Platform application identifier.|
|SuccessCallback|Callback function called after successful user authentication with a platform session ticket. Authentication data including the JWT will be received.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


### Update User Attributes

Updates locally cached list of user attributes.




![Update_User_Attributes_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login10.png "Update_User_Attributes_Blueprint")


<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authorization token.|
|UserId<br>**string**|Identifier of user which attributes should be updated for.|
|AttributeKeys<br>**array**|Keys of attributes that should be updated.|
|SuccessCallback|Callback function called after successful user attributes local cache update.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>

### Modify User Attributes

Modifies the list of user attributes by creating/editing its items.


![Modify_User_Attributes_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login11.png "Modify_User_Attributes_Blueprint")


<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authorization token.|
|AttributesToModify<br>**array**|List of new/edited attributes.|
|SuccessCallback|Callback function called after successful user attributes modification on the server side.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>


### Remove User Attributes

Removes user attributes with specified keys.

![Remove_User_Attributes_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login12.png "Remove_User_Attributes_Blueprint")

<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authorization token.|
|AttributesToModify<br>**array**|List of attribute keys to be removed.|
|SuccessCallback|Callback function called after successful user attributes removal on the server side.|
|ErrorCallback|Callback function called after the request resulted with an error.|
</details>


### Get Login Data


Gets the user login state data.

![Get_Login_Data_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login13.png "Get_Login_Data_Blueprint")



<details>
<summary><i>Login data structure fields</i></summary>

|Name|Description|
|:---|:----------|
|Return JWT value|Returns the value of the JWT generated for a successfully authenticated user.|
|Return username value|Returns the value of the username inputted during authentication.|
|Return password value|Returns the value of the password inputted during authentication.|
|Return remember me value|Returns the value of the **Remember me** checkbox ticked during authentication. If the checkbox is ticked, the user data will automatically be inserted to the authentication interface from cache.|
</details>


### Drop Login Data


Drops cache and cleanup login data.


### Get Login Settings

Gets Xsolla Login Settings described in the [table](#Xsolla-Login-Settings).


### Get Token Parameter


Gets the value of a specified JWT token parameter.



![Get_Token_Parameter_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login14.png "Get_Token_Parameter_Blueprint")


<details>
<summary><i>Inputs</i></summary>

|Name|Description|
|:---|:----------|
|Token<br>**string**|User authorization token.|
|Parameter<br>**string**|Name of parameter which value should be extracted from a token.|
</details>


<details>
<summary><i>Outputs</i></summary>

|Name|Description|
|:---|:----------|
|Return Value<br>**string**|Token parameter value.|
</details>



### Get Pending Social Authentication URL

Gets a pending social authentication URL to be opened in the browser.


![Get_Pending_Social_Authentication_URL_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login15.png "Get_Pending_Social_Authentication_URL_Blueprint")


<details>
<summary><i>Outputs</i></summary>

|Name|Description|
|:---|:----------|
|Return Value<br>**string**|Pending social authentication URL to be opened in the browser.|
</details>



### Get User Attributes

Gets a list of locally cached user attributes.


![Get_User_Attributes_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login16.png "Get_User_Attributes_Blueprint")

<details>
<summary><i>Outputs</i></summary>
|Name|Description|
|:---|:----------|
|Return Value<br>**array**|List of locally cached user attributes.|
</details>



### Get Session Ticket

Gets platform specific authentication session ticket to verify user identity.


![Get_Session_Ticket_Blueprint](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/Xsolla-Login17.png "Get_Session_Ticket_Blueprint")


