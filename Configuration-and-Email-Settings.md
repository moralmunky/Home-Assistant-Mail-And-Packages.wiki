# Installation and Updates
### [HACS](https://hacs.xyz) (Recommended)
1. Have [HACS](https://github.com/custom-components/hacs) installed — this allows easy updates.
2. Go to **HACS** → **Integrations**, click **+** in the lower right corner, and search for `Mail and Packages`.
3. Click **Download** under "Mail and Packages" and restart Home Assistant.

### Manual Installation
1. Download this repository as a ZIP (green button, top right) and unzip the archive.
2. Copy the `mail_and_packages` folder to your Home Assistant `/<config path>/custom_components/` directory.
   * You may need to create the `custom_components` folder if it does not exist.
   * On Home Assistant OS and Home Assistant Container the final location should be `/config/custom_components/mail_and_packages`.
   * On Home Assistant Supervised and Home Assistant Core the final location should be `/home/homeassistant/.homeassistant/custom_components/mail_and_packages`.
3. Restart Home Assistant.

> **Note:** If the integration does not appear, refresh the Integrations page.

# Enabling Betas
### [HACS](https://hacs.xyz) (Recommended)
1. Go to **Settings** → **Devices & services** and select the **HACS** integration.
2. Find **Mail and Packages** in the list and click it.
3. In the **Diagnostics** card, click **+1 disabled entry**.
4. Click **Pre-releases**, then click the **Cog** icon at the top and select **Enable**.
5. HACS will reload — the **Pre-releases** toggle is now active. Turn it on.
6. HACS will show that an update is available — install it and restart Home Assistant.

# Configuration
Go to **Settings** → **Devices & services** → **Integrations**, click **+ Add integration**, and search for **Mail and Packages**. Setup is a two-step process.

#### Re-configuration
To modify settings without removing the integration, go to **Settings** → **Devices & services** → **Integrations**, find **Mail and Packages**, and click **Configure**.

## Step 1 — Connection
Notes about [specific email providers](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/wiki/Configuration-and-Email-Settings/#email-provider-notes) are below.

Setting | Description
--- | ---
Host | The IMAP server address provided by your email host.
Port | The IMAP port provided by your email host (typically 993 for SSL).
Email | The email address where you receive shipping notifications.
Password | The password (or app password) for your email account.

#### Checking multiple mailboxes
To check multiple email accounts, add the integration again with the credentials for the additional account. A separate set of sensors will be created for each account.

## Step 2 — Options

Setting | Description
--- | ---
Mail Folder | The folder in your email account where notification emails are stored. Default is `INBOX`.
Sensor List | The sensors to activate, corresponding to the shipping providers you want to track.
Amazon forwarded email addresses | Email addresses you forward Amazon notifications from. Separate multiple addresses with a comma.
Forwarding Header | If you use an email forwarding service that preserves the original sender in a custom header (e.g. `X-Forwarded-To`), enter that header name here. Leave blank or set to `(none)` if not applicable. See [Email Forwarding](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/wiki/Email-Forwarding) for details.
Days to look back | Number of past days to include when searching for in-transit packages. Increasing this keeps packages visible longer across the midnight boundary. Default is 3.
Scanning Interval (minutes) | How often the integration checks for new emails.
Time before connection timeout (seconds) | Increase this if your mail provider has a slow connection.
Image Duration (seconds) | How long each USPS Informed Delivery image is shown in the rotating GIF.
Create MP4 from GIF | Generate an MP4 version of the USPS Informed Delivery image.
Allow external image use | Copy the image to `/config/www/mail_and_packages/` so it is accessible for use in iOS and Android notifications.

##### Privacy / Security Note
Files stored in the `www` Home Assistant folder are [publicly accessible](https://www.home-assistant.io/integrations/http/#hosting-files) unless you have taken additional security measures. For increased security, the USPS Informed Delivery image is given a random filename by default. Two sensors expose this path:

* `sensor.mail_image_system_path` — local filesystem path, for use with local file cameras and automations.
* `sensor.mail_image_url` — a web-accessible URL, built from your Home Assistant `External URL`, `Internal URL`, or [Nabu Casa](https://www.nabucasa.com/) remote UI URL (whichever is available). Requires `Allow external image use` to be enabled.

## Email Provider Notes

### GMail

<details>
<summary>App Password (deprecated)</summary>

If you are using GMail you will need to set up an `App Password` in order for this to work.
Please refer to [this guide](https://support.google.com/accounts/answer/185833?hl=en) for details.

Additional information on GMail settings is available [here](https://support.google.com/a/answer/9003945#zippy=%2Cstep-set-up-gmail-with-the-older-version-of-outlook) under "_Set up Gmail with older versions of Outlook and other clients_".

</details>

### OAuth Setup
This section explains how to generate a client ID and client secret on the [Google Developers Console](https://console.developers.google.com/apis/credentials).

<details>
<summary>OAuth2 Setup</summary>

1.  **Create a New Project**:
    *   Go to the [Google Cloud Console](https://console.cloud.google.com/).
    *   Click the project dropdown in the top bar and select **New Project**.
    *   Name it (e.g., `Home Assistant Mail`) and click **Create**.

2.  **Enable the Gmail API**:
    *   Go to **APIs & Services** → **Enabled APIs & services**.
    *   Click **+ Enable APIs and Services**.
    *   Search for "Gmail API" and click **Enable**.

3.  **Configure OAuth Consent Screen**:
    *   Go to **APIs & Services** → **OAuth consent screen**.
    *   Select **External** (for a personal `@gmail.com` account) and click **Create**.
    *   Fill in the required app information and click **Save and Continue**.
    *   **Scopes**: Click **Add or Remove Scopes**, search for and select `https://mail.google.com/`, then click **Update**.
    *   **Test Users**: Add your own Gmail address as a test user and click **Save and Continue**.

4.  **Create Credentials**:
    *   Go to **APIs & Services** → **Credentials**.
    *   Click **+ Create Credentials** → **OAuth client ID**.
    *   Select **Web application** as the application type.
    *   **Authorized Redirect URIs**: Add `https://my.home-assistant.io/redirect/oauth`.
    *   Click **Create** and copy your **Client ID** and **Client Secret**.

</details>

***
### Yahoo Mail

Nothing special is required for Yahoo Mail — just enter your username (Yahoo email address) and password.
If you have 2FA enabled you will need to [generate an app password](https://help.yahoo.com/kb/generate-manage-third-party-passwords-sln15241.html).

References:
[**Server Settings**](https://help.yahoo.com/kb/sln4075.html) | [**App Passwords**](https://help.yahoo.com/kb/generate-manage-third-party-passwords-sln15241.html)

***
### Hotmail/Outlook/Live/Office

<details>
<summary>OAuth2 Setup</summary>

### 1. App Registration
*   Go to the [Microsoft Azure Portal (App Registrations)](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).
*   Click **+ New registration**.
*   **Name**: Enter a name (e.g., `Home Assistant Mail`).
*   **Supported account types**: Select **"Accounts in any organizational directory (Any Microsoft Entra ID tenant - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)"**.
    *   *Note: This is required for @live.com or @hotmail.com addresses.*
*   **Redirect URI**: Select **Web** and enter `https://my.home-assistant.io/redirect/oauth`.
*   Click **Register**.

### 2. API Permissions (Scopes)
*   On the left sidebar, go to **API permissions**.
*   Click **+ Add a permission** → **Microsoft Graph**.
*   Select **Delegated permissions**.
*   Search for and check:
    *   `IMAP.AccessAsUser.All`
    *   `offline_access` (required for token refresh)
*   Click **Add permissions**.

### 3. Create Client Secret
*   On the left sidebar, go to **Certificates & secrets**.
*   Click **+ New client secret**, add a description, set an expiry, and click **Add**.
*   **Important**: Copy the **Value** (not the Secret ID) immediately.

### 4. Copy IDs & Tenant ID Caveat
*   Go to the **Overview** tab on the sidebar.
*   **Application (client) ID**: Copy this value.
*   **Directory (tenant) ID**:
    *   **The Caveat**: While the portal shows a long alphanumeric ID here, **do not use it** for personal accounts.
    *   When configuring the integration, use the word **`common`** or **`consumers`** as the Tenant ID. This tells Microsoft to look for personal accounts rather than a corporate directory.

</details>

***
### Proton Mail
1. Set up Proton Mail Bridge ([Docker container](https://github.com/shenxn/protonmail-bridge-docker/issues)). After initial setup, run the info command to get connection details.
2. Add the integration using the credentials provided by the bridge. Use **SSL** and **No verification of SSL certificate**. Username and password are provided by the bridge.
