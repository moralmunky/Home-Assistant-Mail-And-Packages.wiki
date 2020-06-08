# Automations

Auto update camera image
```
- alias: 'Update USPS Mail Camera'
  trigger:
    - platform: state
      entity_id: sensor.mail_usps_mail

  action:
    - service: local_file.update_file_path
      data_template:
        entity_id: camera.mail_usps
        file_path: >
          {% if state_attr('sensor.mail_usps_mail','image') == None  %}
               <CONFIG DIRECTORY>/custom_components/mail_and_packages/mail_none.gif
          {% else %}
               <IMAGE OUTPUT PATH IN SETTINGS>/{{ state_attr('sensor.mail_usps_mail','image') }}
          {% endif %}
```

Send notifications (from ReadMe)
```
- alias: "Mail Notif - Mail Delieveries"
  initial_state: 'on'
  trigger:
  #Trigger if mail or packages get updated
    - platform: state
      entity_id: sensor.mail_usps_mail
    - platform: state
      entity_id: sensor.mail_usps_delivering
  #send only if mail or packages are more than 0
  condition:
    - condition: or
      conditions:
        - condition: template
          value_template: "{{ states('sensor.mail_usps_mail') | int > 0 }}"
        - condition: template
          value_template: "{{ states('sensor.mail_usps_delivering') | int > 0 }}"
  action:
    - service: notify.YOUR_NOTIFY_METHOD
      data_template:
        title: "*Today's Mail and Packages*"
        message: "{{ states('sensor.mail_deliveries_message')}}"
    - service: notify.YOUR_NOTIFY_METHOD
      data_template:
        message: "Here is the mail"
        data:
          document:
            file: "<IMAGE OUTPUT PATH IN SETTINGS>/{{ state_attr('sensor.mail_usps_mail','image') }}"
```

***

# Lovelace

A few options here as provided by the community:

Option 1 (requires [vertical stack in card custom card](https://github.com/ofekashery/vertical-stack-in-card))
```
- type: custom:vertical-stack-in-card
      title: Mail & Package Tracking
      cards:
        - aspect_ratio: 50%
          camera_view: live
          entity: camera.mail_usps
          name: Mail
          type: picture-entity
        - type: entity-filter
          state_filter:
            - operator: ">"
              value: '0'
          entities:
           - entity: sensor.mail_usps_mail
             name: "Today's Mail"
           - entity: sensor.mail_packages_in_transit
             name: "Today's Package Delivery"
           - entity: sensor.mail_usps_delivering
             icon: 'mdi:package-variant-closed'
             name: USPS
           - entity: sensor.mail_fedex_delivering
             icon: 'mdi:package-variant-closed'
             name: FedEx
           - entity: sensor.mail_ups_delivering
             icon: 'mdi:package-variant-closed'
             name: UPS
           - entity: sensor.mail_updated
             state_filter:
               - operator: "regex"
                 value: 20
```
Option 2 (also requires vertical stack in card)
```
cards:
  - cards: null
    entities:
      - entity: sensor.mail_usps_mail
        name: Todays USPS Mail
      - entity: sensor.mail_packages_in_transit
        name: Todays Package Delivery
    type: entities
  - cards: null
    entities:
      - entity: sensor.mail_usps_delivering
        icon: 'mdi:package-variant-closed'
        name: USPS
      - entity: sensor.mail_fedex_delivering
        icon: 'mdi:package-variant-closed'
        name: FedEx
      - entity: sensor.mail_ups_delivering
        icon: 'mdi:package-variant-closed'
        name: UPS
    show_header_toggle: false
    type: glance
  - aspect_ratio: 50%
    camera_view: live
    entity: camera.mail_usps
    name: Mail
    type: picture-entity
  - cards: null
    entities:
      - entity: sensor.mail_updated
    type: entities
title: Mail & Package Tracking
type: 'custom:vertical-stack-in-card'
```
Option 3 (no custom card required)
```
 - cards:
    - aspect_ratio: 50%
      camera_view: live
      entity: camera.mail_usps
      name: Mail
      type: picture-entity
    - entities:
        - entity: sensor.mail_usps_mail
          name: USPS Mail
        - entity: sensor.mail_usps_packages
          name: USPS Packages
        - entity: sensor.fedex_packages
          name: FedEx Packages
        - sensor.mail_ups_packages
        - sensor.mail_packages_in_transit
        - sensor.mail_packages_delivered
        - entity: sensor.mail_updated
          state_filter:
            - operator: regex
              value: 20
      state_filter:
        - operator: '>'
          value: '0'
      type: entity-filter
  title: Mail Today
  type: vertical-stack
```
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
                    No mail
                  {%- elif states("sensor.mail_usps_mail")|int == 1 -%}
                    1 piece of mail
                  {%- elif states("sensor.mail_usps_mail")|int > 1 -%}
                    {{states("sensor.mail_usps_mail")|int}} pieces of mail
                  {%- endif -%}
                {{' '}}will be delivered today.{{' '}}
                {%- if states("sensor.mail_usps_delivering")|int == 0 and states("sensor.mail_fedex_delivering")|int == 0 and states("sensor.mail_ups_delivering")|int == 0 -%}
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
                  {%- if states("sensor.mail_usps_delivering")|int > 0 and states("sensor.mail_fedex_delivering")|int > 0 -%}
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
                  {%- if (states("sensor.mail_usps_delivering")|int > 0 or states("sensor.mail_fedex_delivering")|int > 0) and states("sensor.mail_ups_delivering")|int > 0 -%}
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
                  {%- if (states("sensor.mail_usps_delivering")|int > 0 or states("sensor.mail_fedex_delivering")|int > 0 or states("sensor.mail_ups_delivering")|int > 0) and states("sensor.mail_amazon_packages")|int > 0 -%}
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
                {{' '}}will be delivered.
                {%- endif -%}
            {%- endmacro %}
          {{deliveries_sentence()}}
```
### Local file camera

Note: The local file camera reloads the file after 10 seconds. If the gif is longer than 10 seconds not all mail with be shown. Please use a [picture entity card](https://www.home-assistant.io/lovelace/picture-entity/) with the camera view set to live. 

Also if you leave the random file name turned on you'll need the '[Update USPS Camera Image](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/wiki/Example-Automations-and-Templates#automations)' automation from above.
```
  - platform: local_file
    file_path: <IMAGE OUTPUT DIRECTORY FROM CONFIGURATION>/mail_today.gif
    name: mail_usps
```