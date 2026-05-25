# Delivery Summary Sensor

The integration does not include a built-in text summary sensor — this lets you customize the message for the delivery services you have configured and the style you prefer. Create one as a template sensor through the Home Assistant UI.

1. Go to **Settings** → **Devices & services** → **Helpers**
2. Click **+ Create helper**
3. Select **Template** → **Template sensor**
4. Enter a name for the sensor
5. Paste one of the templates below into the **State template** field
6. Click **Submit**

The entity ID will be generated from the name you provide (e.g. `sensor.deliveries_summary`).

---

## Simple Summary

Shows mail status and a single combined package count. Good for notifications and TTS.

```jinja2
{% set mail = states("sensor.mail_usps_mail") | int(0) %}
{% set mail_delivered = is_state("binary_sensor.mail_usps_mail_delivered", "on") %}
{% set in_transit = states("sensor.mail_packages_in_transit") | int(0) %}
{% set delivered = states("sensor.mail_packages_delivered") | int(0) %}
{%- if mail == 0 -%}No mail today.
{%- elif mail_delivered and mail == 1 -%}1 piece of mail in the mailbox.
{%- elif mail_delivered -%}{{ mail }} pieces of mail in the mailbox.
{%- elif mail == 1 -%}1 piece of mail arriving.
{%- else -%}{{ mail }} pieces of mail arriving.
{%- endif -%}
{{ ' ' }}
{%- if in_transit == 0 and delivered == 0 -%}No packages.
{%- elif in_transit > 0 and delivered > 0 -%}{{ in_transit }} package{{ 's' if in_transit != 1 }} in transit, {{ delivered }} delivered.
{%- elif in_transit > 0 -%}{{ in_transit }} package{{ 's' if in_transit != 1 }} in transit.
{%- else -%}{{ delivered }} package{{ 's' if delivered != 1 }} delivered.
{%- endif %}
```

**Example output:**
> *2 pieces of mail arriving. 3 packages in transit, 1 delivered.*

---

## Detailed Summary (per-carrier breakdown)

Shows mail status, total packages in transit with a per-carrier breakdown, and a delivered count.

```jinja2
{% set mail = states("sensor.mail_usps_mail") | int(0) %}
{% set mail_delivered = is_state("binary_sensor.mail_usps_mail_delivered", "on") %}
{% set usps = states("sensor.mail_usps_delivering") | int(0) %}
{% set fedex = states("sensor.mail_fedex_delivering") | int(0) %}
{% set ups = states("sensor.mail_ups_delivering") | int(0) %}
{% set amazon = states("sensor.mail_amazon_packages") | int(0) %}
{% set walmart = states("sensor.mail_walmart_delivering") | int(0) %}
{% set in_transit = states("sensor.mail_packages_in_transit") | int(0) %}
{% set delivered = states("sensor.mail_packages_delivered") | int(0) %}
{%- if mail == 0 -%}No mail today.
{%- elif mail_delivered and mail == 1 -%}1 piece of mail in the mailbox.
{%- elif mail_delivered -%}{{ mail }} pieces of mail in the mailbox.
{%- elif mail == 1 -%}1 piece of mail arriving.
{%- else -%}{{ mail }} pieces of mail arriving.
{%- endif -%}
{{ ' ' }}
{%- if in_transit == 0 -%}No packages in transit.
{%- else -%}
  {{- in_transit }} package{{ 's' if in_transit != 1 }} in transit
  {%- set carriers = namespace(parts=[]) %}
  {%- if usps > 0 %}{% set carriers.parts = carriers.parts + ["USPS: " + usps|string] %}{% endif %}
  {%- if fedex > 0 %}{% set carriers.parts = carriers.parts + ["FedEx: " + fedex|string] %}{% endif %}
  {%- if ups > 0 %}{% set carriers.parts = carriers.parts + ["UPS: " + ups|string] %}{% endif %}
  {%- if amazon > 0 %}{% set carriers.parts = carriers.parts + ["Amazon: " + amazon|string] %}{% endif %}
  {%- if walmart > 0 %}{% set carriers.parts = carriers.parts + ["Walmart: " + walmart|string] %}{% endif %}
  {%- if carriers.parts | length > 0 %} ({{ carriers.parts | join(", ") }}){%- endif -%}.
{%- endif %}
{%- if delivered > 0 %} {{ delivered }} package{{ 's' if delivered != 1 }} delivered.{% endif %}
```

**Example output:**
> *2 pieces of mail arriving. 3 packages in transit (USPS: 1, FedEx: 1, Amazon: 1). 1 package delivered.*

---

## Notes

- `int(0)` is used throughout so the sensor degrades gracefully when the integration is unavailable rather than showing an error.
- `is_state()` is used for the binary sensor check rather than comparing the state string directly — this is the recommended approach in Home Assistant templates.
- The `namespace` object in the detailed template is required for modifying a variable inside a Jinja2 `{% if %}` block. See the [Home Assistant template documentation](https://www.home-assistant.io/docs/configuration/templating/) for details.
- Remove carrier lines from the detailed template for any shippers you have not enabled.
- `binary_sensor.mail_usps_mail_delivered` must be enabled for the mailbox-delivered state to work. It is disabled by default — enable it under **Settings** → **Devices & services** → **Integrations** → **Mail and Packages** → **entities**.
