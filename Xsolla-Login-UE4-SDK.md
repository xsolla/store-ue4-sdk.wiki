Xsolla Login UE4 SDK is used to integrate [Xsolla Login API](https://developers.xsolla.com/api/v2/login/) methods with apps based on [Unreal Engine](https://www.unrealengine.com/).

Before using the plugin, you need to set up Login in your Publisher Account. For the integration you will need **Login ID**, shown in Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.

Main features:
* Sign-in via login and password
* Signup
* Email confirmation
* Password reset

The solution works for:
* storing user data at Xsolla’s side
* authentication via email/username and password

To integrate Login UE4 SDK:
1. Set up Login in your Publisher Account:
    1. Create a new Login and specify a Login name.
    2. Go to General settings > URL block.
    3. Specify the Callback URL to redirect the user to after authentication.
    4. Select the Xsolla storage in the User data storage block.
2. [Set up](#installing-and-Setting-up-the-Plugin) the plugin for your UE4 project.

### Demo
The integration demo is available in the **Content Browser > Xsolla Content > Maps** folder. You can use it as an example.
Default values for the Demo_Login map:

* Login ID: e6dfaac6-78a8-11e9-9244-42010aa80004
* Username: xsolla
* Email: support@xsolla.com
* Password: xsolla

### Installing and Setting up the Plugin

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
7. Go to **Settings > Project Settings > Plugins > Xsolla Login SDK**  and fill in the Login ID, shown in Publisher Account > Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
8. Go to **Content Browser > View Options** and put the ticks to the **Show Engine Content** and **Show Plugin Content** checkbox.
9. Go to **Content Browser > Xsolla Content > Maps** and launch the **Demo_Login** map of the game. 
10. Use [JWT validation](#jwt-validation) to make authentication more secure (optional).
11. Design the user interface following the [documentation](https://docs.unrealengine.com/en-US/Engine/UMG/index.html).
12. Set up [events processing](#setting-up-events-processing).

To configure via Github repository:

1. **Clone** or **Download** **Xsolla Store SDK** repository on Github.
2. Add a folder with **Xsolla Store SDK** to your UE project.
3. Open your UE project in Unreal Editor.
4. **For Blueprint projects only**:
    1. Compile your UE project.
    2. Go to the **Content Browser** and add a New C++ Class with the None parent node.
5. Go to **Settings > Plugins > Installed >Xsolla Store SDK** and put the tick to the **Enabled** checkbox, and save the settings by **Restart Now** button
6. Go to **Settings > Project Settings > Plugins > Xsolla Login SDK**  and fill in the Login ID, shown in Publisher Account > Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
7. Go to **Content Browser > View Options** and put the ticks to the **Show Engine Content** and **Show Plugin Content** checkbox.
8. Go to **Content Browser > Xsolla Content > Maps** and launch the **Demo_Login** map of the game.
9. Use [JWT validation](#jwt-validation) to make authentication more secure (optional).
10. Design the user interface following the [documentation](https://docs.unrealengine.com/en-US/Engine/UMG/index.html).
11. Set up [events processing](#setting-up-events-processing).



| Xsolla Login Settings | Description                                               |
| :---                  | :---                                                      |
|Login project ID       |Login ID from your Publisher Account. **Required.**        |
|Callback URL           |URL to redirect the user to after registration/authentication/password reset. Must be identical to the **Callback URL** specified in Publisher Account in Login settings. **Required if there are several Callback URLs.**|
|User data storage      |The storage to save user data to. Must be 'Xsolla storage'.|
|JWT validation URL     |Server URL to validate the JWT on your side. **Required** if you want to [validate JWT](#jwt-validation) additionally.|


### Setting up Events Processing

**Info:** Events are key actions that a user performs during the authentication process.

Processing of events is already set up in the integration demo. You can use it and change the settings appropriately:
* *If the plugin is installed from Epic Games Launcher*, open your UE project in Unreal Editor and go to **Xsolla Content** > **Demo** > **W_LoginWidget**.
* *If the plugin is installed from GitHub*, open your UE project in Unreal Editor and go to **Plugins** > **Xsolla** > **Content** > **Demo** > **W_LoginWidget**. 

**Note:** If you could not find the files mentioned above in Unreal Editor, go to **View Options** and tick the **Show Plugin Content** box.

To try the demo widget in the UE project:
1. Open your UE project in Unreal Editor.
2. Go to **Blueprints** > **Open Level Blueprint** and add nodes as shown in the picture below:
![SCREENSHOT](https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/use_demo_widget.png)
3. Compile the Blueprint/C++ class and play the level.

You can also use your own authorization interface and set up your own project’s events as follows: 
1. Open your UE project in Unreal Editor.
2. Add and design the interface for user authorization following [documentation](https://docs.unrealengine.com/en-us/Engine/UMG).
3. Open the authorization interface in the **Graph** view. 
4. Add and set up **Xsolla SDK nodes** described below.
5. Compile the Blueprint/C++ class and play the level.

## Xsolla Login SDK Nodes

#### Registrate User

Adds a new user to the database. 

*Input Data Pins*

| Name   | Type | Description           |
| :---   | :--- | :---                  |
|Username|string|Username. **Required.**|
|Password|string|Password. **Required.**|
|Email   |string|Email. **Required.**   |

*Output Data Pins*

| Name            | Description                                               |
| :---            | :---                                                      |
|Callback successful |Request to sign up the user is successfully sent. The user will receive an account confirmation [message](https://developers.xsolla.com/recipes/login/email-customization/) to the specified email.      |
|Callback failed   |Request to sign up the user is failed.                     |

<details><summary>Example</summary>
  <img src="https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/req_registrate.png"></img>
</details>

#### Authenticate User

Authenticates the user by the username and password specified via authorization interface.

*Input Data Pins*

| Name         | Type  | Description                                                                |
| :---         | :---  | :---                                                                       |
|Username      |string |Username. **Required.**                                                     |
|Password      |string |Password. **Required.**                                                     |
|Remember me   |boolean|Whether the user agrees to save the authentication data. Default is 'false'.|

*Output Data Pins*

| Name            | Description                                               |
| :---            | :---                                                      |
|Callback successful |Request to authenticate the user is successfully sent. User data is saved to **XsollaLoginController**.|
|Callback failed   |Request to authenticate the user is failed.                |

<details><summary>Example</summary>
  <img src="https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/req_auth.png"></img>
</details>

#### Validate Token

Validates if the JWT generated for the successfully authenticated user is not expired.

*Output Data Pins*

| Name            | Description   |
| :---            | :---          |
|Callback successful |JWT is valid.  |
|Callback failed   |JWT is invalid.|

#### Get Login Controller

Gets **XsollaLoginController** to use the **Get Login Data** node. 

#### Get Login Data

Gets the data structure of the authenticated user from **XsollaLoginController**.

*Output Data Pins*

| Name                   | Description   |
| :---                   | :---          |
|Return JWT value        |Returns the value of the JWT generated for the successfully authenticated user.|
|Return username value   |Returns the value of the username inputted during authentication.|
|Return password value   |Returns the value of the password inputted during authentication.|
|Return remember me value|Returns the value of the **Remember me** checkbox ticked during authentication. If the checkbox is ticked, the user data will automatically be inserted to the authentication interface from cache.|

<details><summary>Example</summary>
  <img src="https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/req_get_login_data.png"></img>
</details>

### Drop Login Data

Cleans the user data in **XsollaLoginController**.

#### Get Login Settings

Gets Xsolla Login Settings described in the [table](#installing-and-setting-up-the-plugin).

#### Reset User Password

Resets the user password. The user will receive a password change verification [message](https://developers.xsolla.com/recipes/login/email-customization/).

<details><summary>Example</summary>
  <img src="https://github.com/xsolla/store-ue4-sdk/blob/develop/Documentation/req_reset.png"></img>
</details>

### JWT Validation

A [JWT](https://jwt.io/introduction/) is generated for each successfully authenticated user. This value is signed by the secret key encrypted according to the SHA-256 algorithm. You can set up JWT validation using Firebase. Follow the instructions below:
1. Create the [Firebase](https://firebase.google.com/) project.
2. Install [Node.JS](https://nodejs.org/en/).
3. Install the **firebase-tools** package:
```
$ npm install -g firebase-tools
```
**Note:** If the package could not get access to system files, try to reinstall Node.JS following the [instruction](https://treehouse.github.io/installation-guides/mac/node-mac.html).

4. Open console:
    1. *If the plugin is installed from Epic Games Launcher*, go to the folder with UE installed > **Engine** > **Plugins** > **Marketplace** > **XsollaLogin** > **Extras** > **TokenVerificator**.
    2. *If the plugin is installed from GitHub*, go to the UE project > **Plugins** > **XsollaLogin** > **Extras** > **TokenVerificator**. 
5. Run the following command: 
```
$ firebase login
```
6. Specify your Firebase authentication data in a browser.
7. Go back to the **TokenVerificator** folder, open the *.firebaserc* file, and check that the **Firebase Project ID** is correct. **Note:** If you could not find the *.firebaserc* file, set up the display of hidden files on your PC.
8. Go back to the **TokenVerificator** folder > **functions**.
    1. Open the *config.json* file and paste your secret key. You can find it in your **Publisher Account > Login settings > General settings**.  
    2. Install the xsolla-jwt script to the Firebase project:
    ```
    $ npm install
    $ npm run deploy
    ```
    3. Copy the URL from the console.
9. Open your UE project in Unreal Editor, go to **Settings** > **Project Settings** > **Plugins** > **Xsolla Login SDK** and paste the copied URL to the **JWT validation URL** field.

**Note:** Login SDK automatically validates and updates the JWT value on the Xsolla’s server.
