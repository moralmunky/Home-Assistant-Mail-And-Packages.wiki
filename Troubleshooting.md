### Uninstalling/Reinstalling

If you are attempting to troubleshoot and want to uninstall and reinstall the component please follow these steps:

1. Remove the Integration from the Integrations menu in Home Assistant (you will need to re-enter usernames and passwords)
2. Open HACS
3. Click Integrations
4. Click the 3 dots for the `Mail and Packages` integration
5. Select `Reinstall`
6. Go back to the Integrations menu and re-add the Integration

Removing the integration should clear any configuration data from inside the `core.config_entries` file making for a clean reinstall.

<hr>

### My packages are not being detected?

Make sure the folder selected is where your USPS/UPS/FedEx emails are going into. Also keep in mind only packages that are "out for delivery" will be counted.

The default folder is "INBOX" if you are not filtering your email use this option.

**Reminder: The integration is only reporting on packages that are in transit to be delivered the current day. It does not report in-transit packaged delivered on a future day.**

<hr>

### Enable Debugging

More information may need to be collected, here's how you can enable debugging from the UI:
<img alt="image" src="https://github.com/user-attachments/assets/edac93ae-fe75-41a1-9ef0-16910f7abbd2" />
