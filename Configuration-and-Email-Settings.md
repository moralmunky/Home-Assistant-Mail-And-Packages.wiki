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

Please note if you are using GMail for this you will need to setup an ```App Password``` in order for this to work.
Please refer to [**this**](https://support.google.com/accounts/answer/185833?hl=en) link for details on how to setup an ```App Password```

Additional information on GMail settings are [here](https://support.google.com/a/answer/9003945#zippy=%2Cstep-set-up-gmail-with-the-older-version-of-outlook) under "_Set up Gmail with older versions of Outlook and other clients_".

***
### Yahoo Mail

Nothing special is required to setup a Yahoo Mail account in this component, just enter your username (your Yahoo Email address) and password as normal.
If you have 2FA enabled you will need to [generate an app password](https://help.yahoo.com/kb/generate-manage-third-party-passwords-sln15241.html) as outlined on the Yahoo help pages.

References: 

[**Server Settings**](https://help.yahoo.com/kb/sln4075.html) 

[**App Passwords**](https://help.yahoo.com/kb/generate-manage-third-party-passwords-sln15241.html)


***
### Hotmail/Outlook/Live

Nothing special is required to setup a Yahoo Mail account in this component, just enter your username (your Outlook/Hotmail/Live Email address) and password as normal.

Reference: [**Here**](https://support.office.com/en-us/article/pop-imap-and-smtp-settings-for-outlook-com-d088b986-291d-42b8-9564-9c414e2aa040)

***
### Office365 (still WIP)

- Register a new application in [Azure AD](https://portal.azure.com/#blade/Microsoft_AAD_RegisteredApps/ApplicationsListBlade)
  - Name your app
  - Select "Personal Microsoft accounts only" under supported account types
  - For Redirect URI, add: `https://my.home-assistant.io/redirect/oauth`
- Copy your Application (client) ID for later use
- On the App Page, navigate to "Certificates & secrets"
  - Generate a new client secret and save for later use

You may then add the credentials to [Application Credentials](https://www.home-assistant.io/integrations/application_credentials/) and then setup the integration.