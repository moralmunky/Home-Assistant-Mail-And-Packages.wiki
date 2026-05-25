This list covers the notification setup required for each supported shipper. For the full set of email addresses and subject patterns used, see [const.py](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/blob/dev/custom_components/mail_and_packages/const.py).

## North America

Shipper | Setup Required
--- | ---
[**USPS Informed Delivery**](https://informeddelivery.usps.com/) | Create an Informed Delivery account and enable all email notifications for the address the integration will monitor. | <img src="https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/raw/master/docs/USPS_Delivery_Notifications.jpg" alt="USPS Informed Delivery notification settings." width="350"/>
[**FedEx Delivery Manager**](https://www.fedex.com/en-us/delivery-manager.html) | Create a Delivery Manager account and enable all email notifications. | <img src="https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/raw/master/docs/FedEx_Delivery_Notifications.jpg" alt="FedEx notification settings." width="350"/>
[**UPS My Choice**](https://www.ups.com/us/en/services/tracking/mychoice.page) | Create a My Choice account and enable all email notifications. | <img src="https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/raw/master/docs/UPS_My_Choice_Notifications.jpg" alt="UPS My Choice notification settings." width="350"/>
[**Amazon**](https://www.amazon.com) | Enable shipping and delivery email notifications on your Amazon account. For packages shipped by Amazon's own contractors, see [Email Forwarding](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/wiki/Email-Forwarding).
[**Walmart**](https://www.walmart.com) | Enable shipping and delivery email notifications on your Walmart account.
[**Canada Post**](https://www.canadapost-postescanada.ca/) | Enable email delivery notifications on your Canada Post account.

## Europe

Shipper | Setup Required
--- | ---
[**DHL**](https://www.dhl.com/) | Enable email delivery notifications on your DHL account or through DHL parcel tracking.
[**Royal Mail**](https://www.royalmail.com/) | Enable email delivery notifications.
[**Hermes / Evri**](https://www.evri.com/) | Enable email delivery notifications on your Evri account.
[**DPD (dpd.com.pl)**](https://www.dpd.com/pl/en/) | Enable email delivery notifications on your DPD account.
[**GLS**](https://gls-group.com/) | Enable email delivery notifications on your GLS account.
[**InPost (Poland)**](https://inpost.pl/) | Enable email delivery notifications on your InPost account.
[**Poczta Polska**](https://www.poczta-polska.pl/) | Enable email delivery notifications on your Poczta Polska account.
[**Post NL**](https://www.postnl.nl/) | Enable email delivery notifications on your PostNL account.

## Oceania

Shipper | Setup Required
--- | ---
[**Australia Post**](https://auspost.com.au/) | Enable email delivery notifications on your Australia Post account.

---

> **Don't see your shipper?** Check [const.py](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/blob/dev/custom_components/mail_and_packages/const.py) for the complete list of supported email patterns, or open an [issue](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/issues) to request support for a new shipper.
