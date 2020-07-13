### My packages are not being detected?

Make sure the folder selected is where your USPS/UPS/FedEx emails are going into. Also keep in mind only packages that are "out for delivery" will be counted.

The default folder is "INBOX" if you are not filtering your email use this option.

### Enable Debugging

More information may need to be collected, here's how you can enable debugging from your `configuration.yaml` file:
```
logger:
  default: warning
   logs:
     custom_components.mail_and_packages.sensor: debug
```

You can also enable debugging while Home Assistant is running from the `Services` tab in the `Developer Tools`.<br/>
Set the service to `logger.set_level` and enter `custom_components.mail_and_packages: debug` into the data input as shown in the image below.<br/>
These settings do not save and are reverted if you restart Home Assistant or set the level back to `warning`.

Once everything is typed in click `Call Service` and you will see the debug messages start populating into your Home Assistant log.
<br/><br/>
<img src="https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/raw/master/docs/wiki-debug.png" alt="Home Assistant Services Menu"/>