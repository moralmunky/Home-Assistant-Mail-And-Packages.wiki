# Text Summary Examples
The text summary sensor entity that can be used to display in a dashboard, notification, or TTS is not built into the integration. This allows the user to customize it based on their needs and the delivery services set up in there Home Assistant instance.

Create a template sensor through the Home Assistant GUI.
1. Navigate to **Settings** > **Devices & services** > **Helpers**
1. Select **Create helper**
1. Select **Template**
1. Select **Sensor**
1. Enter a name for the sensor
1. Paste the code for one of the example message formats
1. Select **Submit**

The entity id will be created based off the name you provided for the sensor.

### Example Message format 1
```yaml
{# Deliveries Sentence #}
{% macro deliveries_sentence() -%}
      {%- if states("sensor.mail_usps_mail")|int(0) == 0 -%}
        No
      {%- else -%}
        {{states("sensor.mail_usps_mail")|int(0)}}
      {%- endif -%}
    {{' '}} 
      {%- if states("sensor.mail_usps_mail")|int(0) <= 1 -%}
        pieces of mail
      {%- else -%}
        pieces of mail
      {%- endif -%}
    {{' '}}will be delivered.{{' '}} 
      {%- if states("sensor.mail_usps_delivering")|int(0) == 0 -%}
        No
      {%- else -%}
        {{states("sensor.mail_usps_delivering")|int(0)}}
      {%- endif -%}
    {{' '}} 
      {%- if states("sensor.mail_usps_delivering")|int(0) == 1 -%}
        USPS package is
      {%- else -%}
        USPS packages are
      {%- endif -%}
    {{' '}}in transit.{{' '}}
      {%- if states("sensor.mail_fedex_delivering")|int(0) == 0 -%}
        No
      {%- else -%}
        {{states("sensor.mail_fedex_delivering")|int(0)}}
      {%- endif -%}
    {{' '}} 
      {%- if states("sensor.mail_fedex_delivering")|int(0) == 1 -%}
        FedEx package is
      {%- else -%}
        Fedex packages are
      {%- endif -%}
    {{' '}}in transit.{{' '}}
    {%- if states("sensor.mail_ups_delivering")|int(0) == 0 -%}
        No
      {%- else -%}
        {{states("sensor.mail_ups_delivering")|int(0)}}
      {%- endif -%}
    {{' '}} 
      {%- if states("sensor.mail_ups_delivering")|int(0) == 1 -%}
        UPS package is
      {%- else -%}
        UPS packages are
      {%- endif -%}
    {{' '}}in transit.{{' '}}
    {%- if states("sensor.mail_amazon_packages")|int(0) == 0 -%}
        No
      {%- else -%}
        {{states("sensor.mail_amazon_packages")|int(0)}}
      {%- endif -%}
    {{' '}} 
      {%- if states("sensor.mail_amazon_packages")|int(0) == 1 -%}
        Amazon package is
      {%- else -%}
        Amazon packages are
      {%- endif -%}
    {{' '}}in transit.{{' '}}
{%- endmacro %}
{{deliveries_sentence()}}
```

### Example Message format 2
```yaml
{# Deliveries Sentence #}
  {% macro deliveries_sentence() -%}
        {%- if states("sensor.mail_usps_mail")|int(0) == 0 -%}
          No
        {%- else -%}
          {{states("sensor.mail_usps_mail")|int(0)}}
        {%- endif -%}
      {{' '}} 
        {%- if states("sensor.mail_usps_mail")|int(0) <= 1 -%}
          mail
        {%- else -%}
          pieces of mail
        {%- endif -%}
      {{' '}}will be delivered.{{' '}} 
        {%- if states("sensor.mail_packages_in_transit")|int(0) == 0 -%}
          No
        {%- else -%}
          {{states("sensor.mail_packages_in_transit")|int(0)}}
        {%- endif -%}
      {{' '}} 
        {%- if states("sensor.mail_packages_in_transit")|int(0) == 1 -%}
          package is
        {%- else -%}
          packages are
        {%- endif -%}
      {{' '}}in transit.{{' '}}
  {%- endmacro %}
{{deliveries_sentence()}}
```

The following examples illustrate how to create a sensor with summary text describing the state of your deliveries that can be used in your Lovelace cards or in notifications. Add to your YAML `configuartion.yaml` file.

### Option 1
```yaml
template:
  - sensor:
      - name: mail_deliveries_message
        state: > 
          {# Deliveries Sentence #}
            {% macro deliveries_sentence() -%}
                  {%- if states("sensor.mail_usps_mail")|int(0) == 0 -%}
                    No
                  {%- else -%}
                    {{states("sensor.mail_usps_mail")|int(0)}}
                  {%- endif -%}
                {{' '}} 
                  {%- if states("sensor.mail_usps_mail")|int(0) <= 1 -%}
                    pieces of mail
                  {%- else -%}
                    pieces of mail
                  {%- endif -%}
                {{' '}}will be delivered.{{' '}} 
                  {%- if states("sensor.mail_usps_delivering")|int(0) == 0 -%}
                    No
                  {%- else -%}
                    {{states("sensor.mail_usps_delivering")|int(0)}}
                  {%- endif -%}
                {{' '}} 
                  {%- if states("sensor.mail_usps_delivering")|int(0) == 1 -%}
                    USPS package is
                  {%- else -%}
                    USPS packages are
                  {%- endif -%}
                {{' '}}in transit.{{' '}}
                  {%- if states("sensor.mail_fedex_delivering")|int(0) == 0 -%}
                    No
                  {%- else -%}
                    {{states("sensor.mail_fedex_delivering")|int(0)}}
                  {%- endif -%}
                {{' '}} 
                  {%- if states("sensor.mail_fedex_delivering")|int(0) == 1 -%}
                    FedEx package is
                  {%- else -%}
                    Fedex packages are
                  {%- endif -%}
                {{' '}}in transit.{{' '}}
                {%- if states("sensor.mail_ups_delivering")|int(0) == 0 -%}
                    No
                  {%- else -%}
                    {{states("sensor.mail_ups_delivering")|int(0)}}
                  {%- endif -%}
                {{' '}} 
                  {%- if states("sensor.mail_ups_delivering")|int(0) == 1 -%}
                    UPS package is
                  {%- else -%}
                    UPS packages are
                  {%- endif -%}
                {{' '}}in transit.{{' '}}
                {%- if states("sensor.mail_amazon_packages")|int(0) == 0 -%}
                    No
                  {%- else -%}
                    {{states("sensor.mail_amazon_packages")|int(0)}}
                  {%- endif -%}
                {{' '}} 
                  {%- if states("sensor.mail_amazon_packages")|int(0) == 1 -%}
                    Amazon package is
                  {%- else -%}
                    Amazon packages are
                  {%- endif -%}
                {{' '}}in transit.{{' '}}
            {%- endmacro %}
          {{deliveries_sentence()}}
```
### Option 2
```yaml
template:
  - sensor:
      - name: mail_deliveries_message
        state: > 
          {# Deliveries Sentence #}
            {% macro deliveries_sentence() -%}
                  {%- if states("sensor.mail_usps_mail")|int(0) == 0 -%}
                    No
                  {%- else -%}
                    {{states("sensor.mail_usps_mail")|int(0)}}
                  {%- endif -%}
                {{' '}} 
                  {%- if states("sensor.mail_usps_mail")|int(0) <= 1 -%}
                    mail
                  {%- else -%}
                    pieces of mail
                  {%- endif -%}
                {{' '}}will be delivered.{{' '}} 
                  {%- if states("sensor.mail_packages_in_transit")|int(0) == 0 -%}
                    No
                  {%- else -%}
                    {{states("sensor.mail_packages_in_transit")|int(0)}}
                  {%- endif -%}
                {{' '}} 
                  {%- if states("sensor.mail_packages_in_transit")|int(0) == 1 -%}
                    package is
                  {%- else -%}
                    packages are
                  {%- endif -%}
                {{' '}}in transit.{{' '}}
            {%- endmacro %}
          {{deliveries_sentence()}}
```