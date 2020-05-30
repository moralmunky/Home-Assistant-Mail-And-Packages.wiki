# Automations
WIP
***

# Lovelace
WIP
***

# Sensors
Deliveries Summary Template contributed by @FuzzyMistborn
```
  - platform: template
    sensors:
      mail_deliveries_message:
        friendly_name: "Deliveries Summary"
        entity_id: 
          - sensor.mail_usps_mail
          - sensor.mail_usps_delivering
          - sensor.mail_fedex_delivering
          - sensor.mail_ups_delivering
          - sensor.mail_amazon_packages
        value_template: > 
          {# Deliveries Sentence #}
            {% macro deliveries_sentence() -%}
                  {%- if states("sensor.mail_usps_mail")|int == 0 -%}
                    No
                  {%- else -%}
                    {{states("sensor.mail_usps_mail")|int}}
                  {%- endif -%}
                {{' '}} 
                  {%- if states("sensor.mail_usps_mail")|int <= 1 -%}
                    mail
                  {%- else -%}
                    pieces of mail
                  {%- endif -%}
                {{' '}}will be delivered today.{{' '}}
                {%- if states("sensor.mail_usps_delivering")|int == 0 and states("sensor.mail_fedex_delivering")|int == 0 and states("sensor.mail_ups_delivering")|int == 0 and states("sensor.mail_amazon_packages")|int == 0 -%}
                  No packages will be delivered today.
                {%- else -%}
                  {%- if states("sensor.mail_usps_delivering")|int > 0 -%}
                      {{states("sensor.mail_usps_delivering")|int}}{{' '}}
                      {%- if states("sensor.mail_usps_delivering")|int == 1 -%}
                          USPS package
                        {%- else -%}
                          USPS packages
                        {%- endif -%}
                    {%- else -%}
                        {{''}}
                    {%- endif -%}
                  {%- if states("sensor.mail_fedex_delivering")|int > 0 or states("sensor.mail_ups_delivering")|int > 0 or states("sensor.mail_amazon_packages")|int > 0-%}
                      {{' and '}}
                    {%- else -%}
                        {{''}}
                    {%- endif -%}
                  {%- if states("sensor.mail_fedex_delivering")|int > 0 -%}
                      {{states("sensor.mail_fedex_delivering")|int}}{{' '}}
                      {%- if states("sensor.mail_fedex_delivering")|int == 1 -%}
                          FedEx package
                        {%- else -%}
                          FedEx packages
                        {%- endif -%}
                    {%- else -%}
                        {{''}}
                    {%- endif -%}
                  {%- if states("sensor.mail_ups_delivering")|int > 0 or states("sensor.mail_amazon_packages")|int > 0 -%}
                      {{' and '}}
                    {%- else -%}
                        {{''}}
                    {%- endif -%}
                  {%- if states("sensor.mail_ups_delivering")|int > 0 -%}
                      {{states("sensor.mail_ups_delivering")|int}}{{' '}}
                      {%- if states("sensor.mail_ups_delivering")|int == 1 -%}
                          UPS package
                        {%- else -%}
                          UPS packages
                        {%- endif -%}
                    {%- else -%}
                        {{''}}
                    {%- endif -%}
                  {%- if states("sensor.mail_amazon_packages")|int > 0 -%}
                      {{' and '}}
                    {%- else -%}
                        {{''}}
                    {%- endif -%}
                  {%- if states("sensor.mail_amazon_packages")|int > 0 -%}
                      {{states("sensor.mail_amazon_packages")|int}}{{' '}}
                      {%- if states("sensor.mail_amazon_packages")|int == 1 -%}
                          Amazon package
                        {%- else -%}
                          Amazon packages
                        {%- endif -%}
                    {%- else -%}
                        {{''}}
                    {%- endif -%}
                  {%- endif -%}
                {{' '}}will be delivered.
            {%- endmacro %}
          {{deliveries_sentence()}}
```