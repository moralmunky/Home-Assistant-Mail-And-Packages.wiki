# Installation and Updates
### [HACS](https://hacs.xyz) (Recommended)
1. Have [HACS](https://github.com/custom-components/hacs) installed, this will allow you to easily update
2. Click `Integrations` then click the `+` in the lower right corner and type in `Mail and Packages`
3. Click install under "Mail and Packages", restart your instance.

### Manual Installation
1. Download this repository as a ZIP (green button, top right) and unzip the archive
2. Copy the `mail_and_packages` folder inside the `custom_components` folder to the Home Assistant `/<config path>/custom_components/` directory
   * You may need to create the `custom_components` in your Home Assistant installation folder if it does not exist
   * On Home Assistant (formerly Hass.io) and Home Assistant Container the final location should be `/config/custom_components/mail_and_packages`
   * On Home Assistant Supervised, Home Assistant Core, and Hassbian the final location should be `/home/homeassistant/.homeassistant/custom_components/mail_and_packages`
3. Restart your instance.

#### Note: If the integration does not show up, refresh the `Integrations` page.

# Enabling Betas
### [HACS](https://hacs.xyz) (Recommended)
1. Have [HACS](https://github.com/custom-components/hacs) installed, this will allow you to easily switch between `beta` and `stable`.
2. Open HACS
3. Click on `Integrations`
4. Click the overflow menu (the 3 dots) in the bottom right of `Mail and Packages`
5. Select `Redownload` from the menu
6. Check/Enable the `Show beta versions`
7. Select the latest beta from the list and press the `Download` button

# Configuration
Once you have finished installing through [HACS or manually](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages#installation) go into `Configuration -> Integration` select the `+`and add the `Mail And Packages` integration. This is a two step process.

#### Re-configuration
If you for some reason need to modify your settings instead of removing the integration and re-adding. Go into `Configuration -> Integration` select the `Configure` button on `Mail And Packages` to re-configure the settings.

## Step 1 
Notes about [specific email providers](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/wiki/Configuration-and-Email-Settings/#email-provider-notes).
Setting | Description
--- | ---
Host| The address provided by your email host. 
Port| The port provided by your email host.
Email| The email address you receive notification emails.
Password | The password for your email account.

#### Checking multiple email boxes
In order to check multiple email boxes just add the integration again with the credentials for the additional mail provider you are using. This will create another set of sensors for you that will update based on those emails.

## Step 2
Setting | Description
--- | ---
Mail Folder| The folder in your email account that the notification messages are stored. The default is Inbox.
Sensor List| Choose the sensors to activate that coordinate with the shipping providers you want to track.
Amazon forwarded email addresses| Provide the email addresses that you will forward amazon notification from. For multiple, please separate each address with a comma.
<nobr>Scanning Interval (minutes)</nobr>| The amount of time that will pass between checking for new email notifications.
<nobr>Time in seconds before connection timeout</nobr> | Increase the time if your mail provider has a slow connection to allow more time to connect too the mail server.
<nobr>Image Duration (seconds)</nobr> | The amount of time each USPS Informed Delivery image is shown in the generated rotating GIF.
<nobr>Create mp4 from image</nobr> | Create an MP4 fo the USPS Informed Delivery image for possible future use.
<nobr>Allow external image use*</nobr> | Save the image to /path/to/config/www/mail_and_packages/ so it is accessible to use in iOS and Android notifications.

##### *Privacy / Security Note
Please note that files stored in the `www` Home Assistant folder are [publicly accessible](https://www.home-assistant.io/integrations/http/#hosting-files) unless you have taken security measures outside of Home Assistant to secure it. For increased security and simplicity the USPS Informed Delivery image name is random by default and no longer has the option to turn it on/off. Two new sensors have been created that provide the local file path or a web accessible url for use in displaying or sending in various Home Assistant notification methods.

* `sensor.mail_image_system_path`
* `sensor.mail_image_url` - Requires that either `External_URL` or `Internal_URL` is defined in the general configuration options in Home Assistant.

## Email Provider Notes

### GMail

<details>
<summary>App Password (deprecated)</summary>

Please note if you are using GMail for this you will need to setup an ```App Password``` in order for this to work.
Please refer to [**this**](https://support.google.com/accounts/answer/185833?hl=en) link for details on how to setup an ```App Password```

Additional information on GMail settings are [here](https://support.google.com/a/answer/9003945#zippy=%2Cstep-set-up-gmail-with-the-older-version-of-outlook) under "_Set up Gmail with older versions of Outlook and other clients_".

</details>

### OAuth Setup
This section explains how to generate a client ID and client secret on [Google Developers Console](https://console.developers.google.com/apis/credentials).

<details>
<summary>OAuth2 Setup</summary>

1.  **Create a New Project**:
    *   Go to the [Google Cloud Console](https://console.cloud.google.com/).
    *   Click the project dropdown in the top bar and select **New Project**.
    *   Name it (e.g., `Home Assistant Mail`) and click **Create**.

2.  **Enable the Gmail API**:
    *   Go to **APIs & Services** > **Enabled APIs & services**.
    *   Click **+ ENABLE APIS AND SERVICES**.
    *   Search for "Gmail API" and click **Enable**.

3.  **Configure OAuth Consent Screen**:
    *   Go to **APIs & Services** > **OAuth consent screen**.
    *   Select **External** (if using a personal `@gmail.com` account) and click **Create**.
    *   Fill in required app information (name, email, etc.) and click **Save and Continue**.
    *   **Scopes**: Click **Add or Remove Scopes**. Search for and select `https://mail.google.com/`. Click **Add to Table** and then **Update**.
    *   **Test Users**: Add your own Gmail address as a test user and click **Save and Continue**.

4.  **Create Credentials**:
    *   Go to **APIs & Services** > **Credentials**.
    *   Click **+ CREATE CREDENTIALS** > **OAuth client ID**.
    *   Select **Web application** as the application type.
    *   **Authorized Redirect URIs**: Add `https://my.home-assistant.io/redirect/oauth`.
    *   Click **Create**. Copy your **Client ID** and **Client Secret**.

</details>

***
### Yahoo Mail

Nothing special is required to setup a Yahoo Mail account in this component, just enter your username (your Yahoo Email address) and password as normal.
If you have 2FA enabled you will need to [generate an app password](https://help.yahoo.com/kb/generate-manage-third-party-passwords-sln15241.html) as outlined on the Yahoo help pages.

References: 

[**Server Settings**](https://help.yahoo.com/kb/sln4075.html) 

[**App Passwords**](https://help.yahoo.com/kb/generate-manage-third-party-passwords-sln15241.html)


***
### Hotmail/Outlook/Live/Office

<details>
<summary>OAuth2 Setup</summary>

### 1. App Registration
*   Go to the [Microsoft Azure Portal (App Registrations)](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).
*   Click **+ New registration**.
*   **Name**: Enter a name (e.g., `Home Assistant Mail`).
*   **Supported account types**: Select **"Accounts in any organizational directory (Any Microsoft Entra ID tenant - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)"**.
    *   *Note: This is mandatory for @live.com or @hotmail.com addresses.*
*   **Redirect URI**: Select **Web** and enter `https://my.home-assistant.io/redirect/oauth`.
*   Click **Register**.

### 2. API Permissions (Scopes)
*   On the left sidebar, go to **API permissions**.
*   Click **+ Add a permission** > **Microsoft Graph** (Recommended over Exchange Online).
*   Select **Delegated permissions**.
*   Search for and check:
    *   `IMAP.AccessAsUser.All`
    *   `offline_access` (required for refreshing tokens)
*   Click **Add permissions**.

### 3. Create Client Secret
*   On the left sidebar, go to **Certificates & secrets**.
*   Click **+ New client secret**.
*   Add a description (e.g., `HA_Secret`), set an expiry, and click **Add**.
*   **Important**: Copy the **Value** (not the Secret ID) immediately. This is your **Client Secret**.

### 4. Copy IDs & Tenant ID Caveat
*   Go to the **Overview** tab on the sidebar.
*   **Application (client) ID**: Copy this value.
*   **Directory (tenant) ID**: 
    *   **The Caveat**: While the portal shows a long alphanumeric ID here, **do not use it** for personal accounts. 
    *   When configuring your integration, use the word **`common`** or **`consumers`** as the Tenant ID. This tells Microsoft to look for personal accounts rather than trying to find your email inside a corporate directory.

</details>

***
### Proton Mail
1. Set up Proton Mail Bridge ([docker container](https://github.com/shenxn/protonmail-bridge-docker/issues)). If you are using the container, make sure you run the info command after initial set up to get the connection details for the bridge. If you are not using the docker container, you probably need to forward the port for IMAP with socat since it is bound to 127.0.0.1 by mail bridge.
2. Add Integration with credential details given by mail bridge. Should be using _**SSL**_ and _**No verification of SSL cert**_. Username and password provided by mail bridge.