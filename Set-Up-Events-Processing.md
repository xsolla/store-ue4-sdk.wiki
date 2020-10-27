
**Info:** Events are key actions that a user performs during the authentication process.


Processing of events is already set up in the integration demo. You can use it and change the settings appropriately:

*   _If the plugin is installed from the Epic Games Launcher_, open your UE project in Unreal Editor and go to **Xsolla Content > Demo >W_Demo**.
*   _If the plugin is installed from GitHub_, open your UE project in Unreal Editor and go to **Plugins > Xsolla > Content > Demo > W_Demo**.

**Note:** If you could not find the files mentioned above in Unreal Editor, go to **View Options** and tick the **Show Plugin Content** box.


To try the demo widget in the UE project:
1. Open your UE project in Unreal Editor.
2. Go to **Blueprints > Open Level Blueprint** and add nodes as shown in the picture below: 

![Adding_nodes](https://drive.google.com/uc?export=view&id=1Rg_M-uvGBAqUJIg2CYYgR65JmukRg5hw "Adding_nodes")

3. Compile the Blueprint/C++ class and play the level.

You can also use your own authentication interface and set up your own project’s events as follows:

1. Open your UE project in Unreal Editor.
2. Follow [documentation](https://docs.unrealengine.com/en-us/Engine/UMG) to add and design the interface for user authentication.
3. Open the authentication interface in the **Graph** view.
4. Add and set up [Xsolla SDK nodes](#Xsolla-Store-SDK-Nodes) described below.
5. Compile the Blueprint/C++ class and play the level.

# Xsolla Store SDK Nodes

Xsolla Store UE4 SDK provides the following groups of nodes:
* **Login Nodes:**
  * [Xsolla Login Subsystem](#xsolla-login-subsystem)
  * [Initialize](#initialize)
  * [Basic Registration and Authentication](#basic-registration-and-authentication)
  * [Account Linking](#account-linking)
  * [Cross-authentication](#cross-authentication)
  * [Authentication via Social Networks](#authentication-via-social-networks)
  * [OAuth 2.0 Authentication](#oauth-2.0-authentication)
  * [User’s Attributes](#user-s-attributes)
  * [User Account](#user-account)
  * [Friend System](#friend-system)
  * [Utilities and Other](#login_nodes_other)
* **In-Game Store, Player Inventory, and Pay Station Nodes:**
  * [Catalog](#Catalog)
  * [Cart](#Cart)
  * [Inventory](#Inventory)
  * [Payment](#Payment)
  * [Virtual Currencies](#Virtual-Currencies)
  * [Utilities and Other](#store_nodes_other)

## Login Nodes

### Xsolla Login Subsystem
<details>
<summary><strong>Xsolla Login Subsystem</strong></summary>

Provides access to Login SDK functionality.

![Xsolla_Login_Subsystem_Blueprint](https://drive.google.com/uc?export=view&id=1_Y5poOm-1a31PILt-3sFQfUlQN6VUAy_ "Xsolla_Login_Subsystem_Blueprint")

</details>

### Initialize
<details>
<summary><strong>Initialize</strong></summary>

Initializes the subsystem with the provided **Project ID** and **Login ID**. Used to override project settings.

![Initialize_Blueprint](https://drive.google.com/uc?export=view&id=1p8kOK6LmNUQHdLVr4QOkRIq0CvXKGFwb "Initialize_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|InProjectId<br>**string**|New **Project ID** value from **Publisher Account > Project settings > Project ID** section.|
|InLoginProjectId<br>**string**|New **Login ID** value from **Publisher Account > Login settings**.|


</details>

### Basic Registration and Authentication

<details>
<summary><strong>Register User</strong></summary>

Adds a new user to the database. The user will receive an account confirmation message to the specified email.

![Register_User_Blueprint](https://drive.google.com/uc?export=view&id=1RHxkCnqaH-AssJXpoIksnLuTDlDNTmPE "Register_User_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|Username<br>**string**|Username. **Required.**|
|Password<br>**string**|Password. **Required.**|
|Email<br>**string**|Email. **Required.**|
|SuccessCallback|Callback function called after successful user registration. An account confirmation message will be sent to the specified email.|
|ErrorCallback|Callback function called after the request resulted with an error.|
|State<br>**string**|Value used for additional user verification. **Required for OAuth 2.0**.|

</details>

<details>
<summary><strong>Authenticate User</strong></summary>

Authenticates the user by the username and password specified via the authentication interface.

![Authenticate_User_Blueprint](https://drive.google.com/uc?export=view&id=1I87IlW8vQaPHdjtN-tH_2K7RrAE7elIa "Authenticate_User_Blueprint")


_Inputs_

|Name|Description|
|:---|:----------|
|Username<br>**string**|Username. **Required.**|
|Password<br>**string**|Password. **Required.**|
|SuccessCallback|Callback function called after successful user authentication.  Authentication data including the JWT will be received.|
|ErrorCallback|Callback function called after the request resulted with an error.|
|bRememberMe<br>**boolean**|Whether the user agrees to save the authentication data. Default is 'false'.|

</details>

<details>
<summary><strong>Reset User Password</strong></summary>

Resets the user’s password. The user will receive a password change verification [message](https://developers.xsolla.com/recipes/login/email-customization/).

![Reset_User_Password_Blueprint](https://drive.google.com/uc?export=view&id=17Wkgau3v6BASANho_zMFa18ovB7gVlIU "Reset_User_Password_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|User<br>**string**|User identifier (a name or email depending on user data storage type). **Required.**|
|SuccessCallback|Callback function called after successful user password reset.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Get Login Data</strong></summary>

Gets the user login state data.

![Get_Login_Data_Blueprint](https://drive.google.com/uc?export=view&id=1pYBOitsXgF3VBp5rUChGjAAlbSX3XN3z "Get_Login_Data_Blueprint")

_Login data structure fields_

|Name|Description|
|:---|:----------|
|Return user authentication token value|Returns the value of the JWT signed by the secret key is generated for each successfully authenticated user.|
|Return token expiration time value|Returns the value of the JWT expiration time.|
|Return token verification status value|Returns the value of the JWT verification status.|
|Returns refresh token value|Returns the value of the refresh token for updating the JWT.|
|Return username value|Returns the value of the username inputted during authentication.|
|Return password value|Returns the value of the password inputted during authentication.|
|Return remember me value|Returns the value of the **Remember me** box checked during authentication. If the box is checked, the user data will be automatically inserted to the authentication interface from cache.|

</details>

<details>
<summary><strong>Drop Login Data</strong></summary>

Drops cache and cleans up login data.
</details>

### Account Linking

<details>
<summary><strong>Create Account Linking Code</strong></summary>

Creates a code for linking a user platform account to the main account.

![Create_Account_Linking_Code_Blueprint](https://drive.google.com/uc?export=view&id=1djkX3uUExAwZFYPR45U_yaLfszpbiCEJ "Create_Account_Linking_Code_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|SuccessCallback|Callback function called after successful account linking code creation. New linking code will be received.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Link Account</strong></summary>

Links the user platform account to the existing main account by the code.

![Link_Account_Blueprint](https://drive.google.com/uc?export=view&id=1uswuxAmu0oDO34qT-BnmDOIV7V8gkDW2 "Link_Account_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|UserId<br>**string**|Identifier of user which attributes should be updated for.|
|Platform<br>**EXsollaTargetPlatform**|Platform name.|
|Code<br>**string**|Account linking code obtained from master account.|
|SuccessCallback|Callback function called after successfully updating locally cached user attributes.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

### Cross-authentication

<details>
<summary><strong>Get Session Ticket</strong></summary>

Gets a platform-specific authentication session ticket to verify user identity.

![Get_Session_Ticket_Blueprint](https://drive.google.com/uc?export=view&id=1VVlL_hW5oOkvw2CIvpv_m1NvjIoC16GE "Get_Session_Ticket_Blueprint")
</details>

<details>
<summary><strong>Authenticate With Session Ticket</strong></summary>

Authenticates a user by exchanging a platform specific session ticket for a token.

![Authenticate_With_Session_Ticket_Blueprint](https://drive.google.com/uc?export=view&id=1u-AGP7YnEqXJwOo0KYBbtrXt18X-0ohb "Authenticate_With_Session_Ticket_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|ProviderName<br>**string**|Platform which the session ticket was obtained on.|
|SessionTicket<br>**string**|Session ticket.|
|AppId<br>**string**|Platform application identifier.|
|State<br>**string**|Value used for additional user verification. **Required for OAuth 2.0.**|
|SuccessCallback|Callback function called after successful user authentication with a platform session ticket. Authentication data including the JWT will be received.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Authenticate Platform Account User</strong></summary>

Authenticates a platform account user.

![Authenticate_Platform_Account_User_Blueprint](https://drive.google.com/uc?export=view&id=1X8K5mSlGRzolsLj81CRPdp1mkp8WlWtP "Authenticate_Platform_Account_User_Blueprint")


_Inputs_

|Name|Description|
|:---|:----------|
|UserId<br>**string**|User identifier from a platform account.|
|Platform<br>**EXsollaTargetPlatform**|Platform name.|
|UserId<br>**string**|Callback function called after successful user authentication to the specified platform.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

### Authentication via Social Networks

<details>
<summary><strong>Get Social Authentication URL</strong></summary>

Gets the URL for authentication via the specified social network.

![Get_Social_Authentication_URL_Blueprint](https://drive.google.com/uc?export=view&id=1ij9RfMnv3BAPFWJjm07lbKs9aeuoJOlq "Get_Social_Authentication_URL_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|ProviderName<br>**string**|Name of a social network. The provider must be enabled for the project. **Required.**|
|SuccessCallback|Callback function called after the URL for social authentication was successfully received.|
|ErrorCallback|Callback function called after the request resulted with an error.|
|State<br>**string**|Value used for additional user verification. <strong>Required for OAuth 2.0.</strong>|

</details>

<details>
<summary><strong>Launch Social Authentication</strong></summary>

Opens a social authentication URL in browser.

![Launch_Social_Authentication_Blueprint](https://drive.google.com/uc?export=view&id=1jBXgfIC5EPGCnryO8nZVVF1qtQeuCfSf "Launch_Social_Authentication_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|SocialAuthenticationUrl<br>**string**|URL of a social network authentication form.|
|bRememberMe<br>**boolean**|Whether the user agrees to save the authentication data. Default is 'false'.|

_Outputs_

|Name|Description|
|:---|:----------|
|BrowserWidget<br>**UserWidget**|Widget to represent the social network authentication form. Can be set in project settings.|

</details>

<details>
<summary><strong>Get Pending Social Authentication URL</strong></summary>

Gets a pending social authentication URL to be opened in the browser.

![Get_Pending_Social_Authentication_URL_Blueprint](https://drive.google.com/uc?export=view&id=1-cOlQvfGEIjBG0b7pfwQZHunCFZeqQhA "Get_Pending_Social_Authentication_URL_Blueprint")


_Outputs_

|Name|Description|
|:---|:----------|
|Return Value<br>**string**|Pending social authentication URL to be opened in the browser.|

</details>

### OAuth 2.0 Authentication

<details>
<summary><strong>Refresh Token</strong></summary>

Refreshes the token in case it is expired. Works only when OAuth 2.0 is enabled.

![Refresh_Token_Blueprint](https://drive.google.com/uc?export=view&id=1Lf2PoqjGU1E4XW7eJWVoPGRaCx0Y_VMx "Refresh_Token_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|RefreshToken<br>**string**|Token used to refresh the expired access token. Received when authenticating user with a username/password for the first time.|
|SuccessCallback|Callback function called after successful token refreshing.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Exchange Authentication Code To Token</strong></summary>

Exchanges the user authentication code for a valid JWT. Works only when OAuth 2.0 is enabled.

_Inputs_

|Name|Description|
|:---|:----------|
|AuthenticationCode<br>**string**|User authentication code to be exchanged for a JWT.|
|SuccessCallback|Callback function called after a successful exchange of the user authentication code for a void JWT.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

### User’s Attributes

<details>
<summary><strong>Update User Attributes</strong></summary>
Updates a locally cached list of user attributes.

![Update_User_Attributes_Blueprint](https://drive.google.com/uc?export=view&id=1Z39h9Ki0l_vMEyihZUXdgr10yJtX0XbE "Update_User_Attributes_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|UserId<br>**string**|Identifier of the user to update attributes for.|
|AttributeKeys<br>**array**|Keys of attributes that should be updated.|
|SuccessCallback|Callback function called after successfully updating locally cached user attributes.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Update User Read-Only Attributes</strong></summary>

Updates a locally cached list of user read-only attributes.

![Update_User_Read_Only_Attributes_Blueprint](https://drive.google.com/uc?export=view&id=1XCk67uhHvJcRu316zBFGHJ9loCtVXc6h "Update_User_Read_Only_Attributes_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|UserId<br>**string**|Identifier of the user to update attributes for.|
|AttributeKeys<br>**array**|Keys of attributes that should be updated.|
|SuccessCallback|Callback function called after successfully updating locally cached user attributes.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Modify User Attributes</strong></summary>

Modifies the list of user attributes by creating/editing its items (changes are made on the server side).

![Modify_User_Attributes_Blueprint](https://drive.google.com/uc?export=view&id=1i4BgwlZopYRVHGIcnptfOofm8IVHmbe4 "Modify_User_Attributes_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|AttributesToModify<br>**array**|List of new/edited attributes.|
|SuccessCallback|Callback function called after successful user attributes modification on the server side.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Remove User Attributes</strong></summary>

Removes user attributes with specified keys (changes are made on the server side).

![Remove_User_Attributes_Blueprint](https://drive.google.com/uc?export=view&id=1axWMlkTmD2W1Z9zTBNKwqp8cl64PbNTP "Remove_User_Attributes_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|AttributesToModify<br>**array**|List of attribute keys to be removed.|
|SuccessCallback|Callback function called after successful user attributes removal on the server side.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Get User Attributes</strong></summary>

Gets a list of locally cached user attributes.

![Get_User_Attributes_Blueprint](https://drive.google.com/uc?export=view&id=1gnY_JWi0GHdi6NZX3lOErSv4j7OKmoJ- "Get_User_Attributes_Blueprint")

_Outputs_

|Name|Description|
|:---|:----------|
|Return Value<br>**array**|List of locally cached user attributes.|

</details>

### User Account

<details>
<summary><strong>Update User Details</strong></summary>

Updates locally cached user details.

![Update_User_Details_Blueprint](https://drive.google.com/uc?export=view&id=1ferOPM1PAPgMSd3be8FgWQ7NrkfOgnrU "Update_User_Details_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|SuccessCallback|Callback function called after successfully updating locally cached user attributes.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Modify User Details</strong></summary>

Modifies specified user details.

![Modify_User_Details_Blueprint](https://drive.google.com/uc?export=view&id=1CGlRvhjfXElpwxYlw3n7ozf2rdwAoB_l "Modify_User_Details_Blueprint")


_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|Birthday<br>**string**|User birth date in format (YYYY-MM-DD). Can be changed only once.|
|FirstName<br>**string**|User first name. Pass an empty string to remove the current first name.|
|LastName<br>**string**|User last name. Pass an empty string to remove the current last name.|
|Gender<br>**string**|User gender (f — for female, m — for male).|
|Nickname<br>**string**|User nickname. Pass an empty string to remove the current nickname.|
|SuccessCallback|Callback function called after successful user details modification.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Update User Email</strong></summary>

Updates a locally cached user email.

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|SuccessCallback|Callback function called after successfully updating locally cached user email.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Update User Phone Number</strong></summary>

Updates a locally cached user phone number.

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|SuccessCallback|Callback function called after successfully updating locally cached user phone number.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Modify User Phone Number</strong></summary>

Modifies a user phone number.

![Modify_User_Phone_Number_Blueprint](https://drive.google.com/uc?export=view&id=1RFCFnth08jnBRVL7eNEeSHDjVx5BDkpp "Modify_User_Phone_Number_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|PhoneNumber<br>**string**|New user phone number.|
|SuccessCallback|Callback function called after successfully modifying a user phone number.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Remove User Phone Number</strong></summary>

Removes user phone number.

![Remove_User_Phone_Number_Blueprint](https://drive.google.com/uc?export=view&id=1G9fyteS8ZCXjlibZC2ds89U0TfZjlcBG "Remove_User_Phone_Number_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|PhoneNumber<br>string|New user phone number.|
|SuccessCallback|Callback function called after a successful removal of a user phone number.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Modify User Profile Picture</strong></summary>

Modifies a user profile picture.

![Modify_User_Profile_Picture](https://drive.google.com/uc?export=view&id=1JPc5DnjHwxcl_3yrfk_WLMRn0zNSRNjk "Modify_User_Profile_Picture")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|Picture<br>**UTexture2D**|New user profile picture.|
|SuccessCallback|Callback function called after successfully modifying a user profile picture modified.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Remove Profile Picture</strong></summary>

Removes a user profile picture.

![Remove_Profile_Picture_Blueprint](https://drive.google.com/uc?export=view&id=1LAKX5C5nAoPcuYO6q9QRqRdKmcXtnPO3 "Remove_Profile_Picture_Blueprint")


_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|SuccessCallback|Callback function called after a successful removal of a user profile picture.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

### Friend System

<details>
<summary><strong>Update Friends</strong></summary>

Updates locally cached user friends data.

![Update_Friends_Blueprint](https://drive.google.com/uc?export=view&id=1FjsNPVX0XJjacGxKFokpweoSZzWAzIKb "Update_Friends_Blueprint")


_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|Type<br>**EXsollaFriendsType**|One of the following friends type:<ul><li>users added to a friends list</li><li>users to whom a friend request was sent</li><li>users who sent a friend request</li><li>users added to a friend list, but blocked</li><li>users who blocked the current user</li></ul>|
|SortBy<br>**EXsollaUsersSortCriteria**|Condition for sorting users (by name / by update).|
|SortOrder<br>**EXsollaUsersSortOrder**|Direction of sorting users (ascending / descending).|
|SuccessCallback|Сallback function called after successfully updating locally cached user friends data.|
|ErrorCallback|Callback function called after the request resulted with an error.|
  
</details>

<details>
<summary><strong>Modify Friends</strong></summary>

Modifies relationships with a specified user.

![Modify_Friends_Blueprint](https://drive.google.com/uc?export=view&id=14TRxCrh3Tir2inpF-5w15lPUpKTbIgin "Modify_Friends_Blueprint")


_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|Action<br>**EXsollaFriendAction**|Type of action to be applied to a specified friend.|
|UserID<br>**string**|Identifier of user to change relationships with.|
|SuccessCallback|Callback function called after successful user friends data modification.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Update Social Authentication Links</strong></summary>

Updates the locally cached list of links for social authentication enabled in Publisher Account.

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|Locale<br>**string**|Locale.|
|UserID<br>**string**|Identifier of the user to change relationships with.|
|SuccessCallback|Callback function called after successfully updating locally cached list of social authentication links.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Update Social Friends</strong></summary>

Updates locally cached user friends data from a social provider.

![Update_Social_Friends_Blueprint](https://drive.google.com/uc?export=view&id=1W2Hvn-duMIL2zpECv8-5E-eQmkfQE7l9 "Update_Social_Friends_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|Platform<br>**string**|Name of a social provider. If empty, friends from all available social providers will be fetched.|
|SuccessCallback|Callback function called after successfully updating locally cached user friends data form social provide.|
|ErrorCallback|Callback function called after the request resulted with an error.|
|Offset<br>**int**|Number of elements from which the list is generated.|
|Limit<br>**int**|Maximum number of friends that can be received at a time.|
|FromThisGame<br>**boolean**|Whether social friends are from this game.|

</details>

<details>
<summary><strong>Search Users by Nickname</strong></summary>

Searches for users with a specified nickname.

![Search_Users_by_Nickname_Blueprint](https://drive.google.com/uc?export=view&id=1YZvrGV2WRYRK5OM-mfoFUD5O9UR4te2p "Search_Users_by_Nickname_Blueprint")

_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|Nickname<br>**string**|User nickname used as search criteria.|
|SuccessCallback|Callback function called after user search completed successfully.|
|ErrorCallback|Callback function called after the request resulted with an error.|
|Offset<br>**int**|Number of elements from which the list is generated.|
|Limit<br>**int**|Maximum number of users that can be received at a time.|

</details>

<details>
<summary><strong>Link Social Network to User Account</strong></summary>

Links the social network used by the player for authentication to the user account.

![Link_Social_Network_to_User_Account_Blueprint](https://drive.google.com/uc?export=view&id=1aralXzK6qjGTnYqkJXkEJSZRfExt88br "Link_Social_Network_to_User_Account_Blueprint")


_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|ProviderName<br>**string**|Name of a social network. The provider must be connected to Login in Publisher Account. **Required.**|
|SuccessCallback|Callback function called after the URL for social authentication was successfully received.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Update Linked Social Networks</strong></summary>

Updates the list of locally cached linked social networks.

![Update_Linked_Social_Networks_Blueprint](https://drive.google.com/uc?export=view&id=1kgnnpEh0DYSey5u32BblAjvjjTsTfJAI "Update_Linked_Social_Networks_Blueprint")


_Inputs_

|Name|Description|
|:---|:----------|
|AuthToken<br>**string**|User authentication token.|
|SuccessCallback|Callback function called after the list of linked social networks was successfully received.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<a name="login_nodes_other"></a>
### Utilities and Other

<details>

<summary><strong>Validate Token</strong></summary>

Internal request for token validation (is called automatically with each authentication update).

_Inputs_

|Name|Description|
|:---|:----------|
|SuccessCallback|Callback function called after successful token validation.|
|ErrorCallback|Callback function called after the request resulted with an error.|

</details>

<details>
<summary><strong>Set Token</strong></summary>

Set a new token value (used when a token was obtained via social network authentication etc.)

![Set_Token_Blueprint](https://drive.google.com/uc?export=view&id=1ujaf3E1bhJb1V46XzFK4tgQcbsLAeNIR "Set_Token_Blueprint")


_Inputs_

|Name|Description|
|:---|:----------|
|Token<br>**string**|User authentication token.|
 
 </details>
 
 <details>
<summary><strong>Get Login Settings</strong></summary>

Direct access to login SDK settings.

![Get_Login_Settings_Blueprint](https://drive.google.com/uc?export=view&id=1p-wjdgrcmrSpL__WaKgurJmUk0UtIF5J "Get_Login_Settings_Blueprint")

 </details>
 
 <details>
<summary><strong>Get Token Parameter</strong></summary>

Gets the value of a specified JWT token parameter.



![Get_Token_Parameter_Blueprint](https://drive.google.com/uc?export=view&id=1J7PfxPrd5IshADo-nxBgmowl_HBE4kjb "Get_Token_Parameter_Blueprint")


_Inputs_

|Name|Description|
|:---|:----------|
|Token<br>**string**|User authentication token.|
|Parameter<br>**string**|Name of the parameter which value should be extracted from a token.|

_Outputs_

|Name|Description|
|:---|:----------|
|Return Value<br>**string**|Token parameter value.|

 </details>


## In-Game Store, Player Inventory, and Pay Station Nodes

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

**Note:** Cart only works with items which prices are in real currency.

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


<details>
<summary><strong>Fill Cart by ID</strong></summary>


Fills the specific cart with items. If the cart already has an item, the existing item position will be replaced by the given value.

![Fill_Cart_Current](https://drive.google.com/uc?export=view&id=1OJkNsGTP3ZlI_zWtJRpAETFZISa_2_v1 "Fill_Cart_Current")

![Fill_Cart_By_ID](https://drive.google.com/uc?export=view&id=1jwHvuCE1G9fR99U2g0b-D4hxTA9eLYWg "Fill_Cart_By_ID")

_Inputs_

|Name|Description|
|:------|:-------------|
|AuthToken<br>**string**|User authentication token.|
|CartId<br>**string**|Identifier of cart which will fill. The current user cart will be filled if empty (optional).|
|Items<br>**TArray\<FStoreCartItem\>**|Item for fill cart.|
|SuccessCallback|Callback function called after cart filled successfully.|
|ErrorCallback|Callback function called after the request resulted with an error.|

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
|BrowserWidget<br>**UserWidget**|Widget > **UserWidget**|Widget to represent payment form. Can be set in project settings.|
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

<a name="store_nodes_other"></a>
### Utilities and Other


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
