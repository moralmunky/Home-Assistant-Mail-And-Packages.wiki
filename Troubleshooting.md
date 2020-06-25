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