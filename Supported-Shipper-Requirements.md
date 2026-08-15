This list covers the notification setup required for each supported shipper. For the full set of email addresses and subject patterns used, see [const.py](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/blob/dev/custom_components/mail_and_packages/const.py).

---

## North America

Shipper | Setup Required
--- | ---
[**USPS Informed Delivery**](https://informeddelivery.usps.com/) | Create an Informed Delivery account and enable all email notifications for the address the integration will monitor. | <img src="https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/raw/master/docs/USPS_Delivery_Notifications.jpg" alt="USPS Informed Delivery notification settings." width="350"/>
[**FedEx Delivery Manager**](https://www.fedex.com/en-us/delivery-manager.html) | Create a Delivery Manager account and enable all email notifications. | <img src="https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/raw/master/docs/FedEx_Delivery_Notifications.jpg" alt="FedEx notification settings." width="350"/>
[**UPS My Choice**](https://www.ups.com/us/en/services/tracking/mychoice.page) | Create a My Choice account and enable all email notifications. | <img src="https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/raw/master/docs/UPS_My_Choice_Notifications.jpg" alt="UPS My Choice notification settings." width="350"/>
[**Amazon**](https://www.amazon.com) | Enable shipping and delivery email notifications on your Amazon account. For packages shipped by Amazon's own contractors, see [Email Forwarding](Email-Forwarding).
[**Walmart**](https://www.walmart.com) | Enable shipping and delivery email notifications on your Walmart account.
[**The Home Depot**](https://www.homedepot.com/) | Enable shipping and delivery email notifications on your Home Depot account.
[**Canada Post**](https://www.canadapost-postescanada.ca/) | Enable email delivery notifications on your Canada Post account.
[**Purolator**](https://www.purolator.com/) | Enable email shipping and delivery notifications on your Purolator account.
[**Intelcom / Dragonfly**](https://intelcom.ca/) | Enable shipping and delivery email notifications.
[**Bonshaw Distribution**](https://bonshawdelivery.com/) | Enable delivery notification emails.

---

## Europe

Shipper | Setup Required
--- | ---
[**DHL / DHL Express / DHL Parcel**](https://www.dhl.com/) | Enable email delivery notifications on your DHL account or parcel tracking.
[**Deutsche Post (Post DE)**](https://www.deutschepost.de/) | Enable Briefankündigung email notifications for incoming mail.
[**Post AT (Austrian Post)**](https://www.post.at/) | Enable MeineSendung email notifications.
[**Royal Mail**](https://www.royalmail.com/) | Enable email delivery notifications.
[**Hermes / Evri**](https://www.evri.com/) | Enable email delivery notifications on your Evri account.
[**DPD (dpd.de & dpd.com.pl)**](https://www.dpd.com/) | Enable email delivery notifications on your DPD account.
[**GLS**](https://gls-group.com/) | Enable email delivery notifications on your GLS account.
[**InPost (Poland)**](https://inpost.pl/) | Enable email delivery notifications on your InPost account.
[**Poczta Polska**](https://www.poczta-polska.pl/) | Enable eINFO email delivery notifications.
[**PostNL**](https://www.postnl.nl/) | Enable email delivery notifications on your PostNL account.
[**REWE Lieferservice**](https://www.rewe.de/) | Enable delivery note email notifications.

---

## Oceania

Shipper | Setup Required
--- | ---
[**Australia Post**](https://auspost.com.au/) | Enable email delivery notifications on your Australia Post account.

---

## E-Commerce & Property Services

Service | Setup Required
--- | ---
[**AliExpress**](https://www.aliexpress.com/) | Enable order and delivery notifications in your AliExpress account settings.
[**Etsy**](https://www.etsy.com/) | Enable dispatch and delivery email notifications on your Etsy account.
[**Shopify**](https://www.shopify.com/) | Standard Shopify order and delivery notification emails are automatically parsed.
[**BuildingLink**](https://www.buildinglink.com/) | Front desk / concierge package arrival notification emails are automatically parsed.

---

> **Don't see your shipper?** Check [const.py](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/blob/dev/custom_components/mail_and_packages/const.py) for the complete list of supported email patterns, or open an [issue](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/issues) to request support for a new shipper.
