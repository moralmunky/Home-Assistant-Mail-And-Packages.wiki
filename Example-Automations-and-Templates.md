## Delivery Summary Text Sensor Template (example)
Use the following to create a sensor with summary text describing the state of your deliveries that can be used in your Lovelace cards or in notifications. Add to the `sensor:` portion of the `configuartion.yaml`.

### Option 1
```yaml
- platform: template
  sensors:
    mail_deliveries_message:
      friendly_name: "Deliveries Summary"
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
                  pieces of mail
                {%- else -%}
                  pieces of mail
                {%- endif -%}
              {{' '}}will be delivered.{{' '}} 
                {%- if states("sensor.mail_usps_delivering")|int == 0 -%}
                  No
                {%- else -%}
                  {{states("sensor.mail_usps_delivering")|int}}
                {%- endif -%}
              {{' '}} 
                {%- if states("sensor.mail_usps_delivering")|int == 1 -%}
                  USPS package is
                {%- else -%}
                  USPS packages are
                {%- endif -%}
              {{' '}}in transit.{{' '}}
                {%- if states("sensor.mail_fedex_delivering")|int == 0 -%}
                  No
                {%- else -%}
                  {{states("sensor.mail_fedex_delivering")|int}}
                {%- endif -%}
              {{' '}} 
                {%- if states("sensor.mail_fedex_delivering")|int == 1 -%}
                  FedEx package is
                {%- else -%}
                  Fedex packages are
                {%- endif -%}
              {{' '}}in transit.{{' '}}
              {%- if states("sensor.mail_ups_delivering")|int == 0 -%}
                  No
                {%- else -%}
                  {{states("sensor.mail_ups_delivering")|int}}
                {%- endif -%}
              {{' '}} 
                {%- if states("sensor.mail_ups_delivering")|int == 1 -%}
                  UPS package is
                {%- else -%}
                  UPS packages are
                {%- endif -%}
              {{' '}}in transit.{{' '}}
              {%- if states("sensor.mail_amazon_packages")|int == 0 -%}
                  No
                {%- else -%}
                  {{states("sensor.mail_amazon_packages")|int}}
                {%- endif -%}
              {{' '}} 
                {%- if states("sensor.mail_amazon_packages")|int == 1 -%}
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
  - platform: template
    sensors:
      mail_deliveries_message:
        friendly_name: "Deliveries Summary"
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
                {{' '}}will be delivered.{{' '}} 
                  {%- if states("sensor.mail_packages_in_transit")|int == 0 -%}
                    No
                  {%- else -%}
                    {{states("sensor.mail_packages_in_transit")|int}}
                  {%- endif -%}
                {{' '}} 
                  {%- if states("sensor.mail_packages_in_transit")|int == 1 -%}
                    package is
                  {%- else -%}
                    packages are
                  {%- endif -%}
                {{' '}}in transit.{{' '}}
            {%- endmacro %}
          {{deliveries_sentence()}}
```

# Camera
You may also want to add a camera to display the image.  Add to the ```camera:``` portion of configuration.yaml. Using the camera requires the `sensor.mail_image_system_path`.
```yaml
  - platform: local_file
    file_path: /<config path>/custom_components/mail_and_packages/mail_none.gif
    name: mail_usps
```

# Automation
The image file is generated with a random file name. To keep the camera updated with the correct file name, add the following automations to the ```automation:``` portion of configuration.yaml or recreate it in the GUI.
```yaml
  - alias: "Update USPS Mail Camera Path"
    trigger:
      - platform: state
        entity_id: sensor.mail_updated
    action:
      - service: local_file.update_file_path
        data_template:
          entity_id: camera.mail_usps
          file_path: "{{ states('sensor.mail_image_system_path') }}"

  - alias: "Update USPS Mail Camera Path on Hass Restart"
    trigger:
      platform: homeassistant
      event: start
    action:
      - service: local_file.update_file_path
        data_template:
          entity_id: camera.mail_usps
          file_path: "{{ states('sensor.mail_image_system_path') }}"
```

### Overlays (Optional)
You may want to overlay the camera with some images to make the image a little more fancy here's an example of how to do so with the
included overlays.

```yaml
type: picture-elements
elements:
  - type: image
    entity: null
    camera_image: camera.mail_usps
    camera_view: live
    style:
      top: 50%
      left: 50%
      width: 100%
  - type: image
    entity: null
    image: local/mail_and_packages/overlay.png
    style:
      top: 50%
      left: 50%
      width: 100%
  - type: image
    entity: camera.mail_usps
    image: local/mail_and_packages/vignette.png
    style:
      top: 50%
      left: 50%
      width: 100%
image: local/mail_and_packages/white.png
entity: camera.mail_usps
tap_action:
  action: more_info
hold_action:
  action: none
```

### Notification Automation
```yaml
  - alias: "Mail Notif - Mail Delieveries GIF"
    initial_state: true
    trigger:
      #Trigger if mail or packages get updated
      - platform: state
        entity_id: sensor.mail_usps_mail
      - platform: state
        entity_id: sensor.mail_packages_in_transit
    #send only if mail or packages are more than 0
    condition:
      - condition: or
        conditions:
          - condition: template
            value_template: "{{ ((as_timestamp(now()) - as_timestamp(states.sensor.mail_usps_mail.last_changed)) < 15 and states('sensor.mail_usps_mail')|int > 0) }}"
          - condition: template
            value_template: "{{ ((as_timestamp(now()) - as_timestamp(states.sensor.mail_packages_in_transit.last_changed)) < 15 and states('sensor.mail_packages_in_transit')|int > 0) }}"
    action:
      - delay: "00:00:20"
      - service: >-
          notify.{{ states('input_select.notify_select') }}
        data:
          title: "Mail and Packages"
          message: "{{ states('sensor.mail_deliveries_message')}}"
          data:
            attachment:
              url: "{{ states('sensor.mail_image_url') }}"
              hide-thumbnail: false
            apns_headers:
              apns-collapse-id: "homeassistant-mail-update"
            push:
              thread-id: "homeassistant-mail"
              sound:
                name: US-EN-Alexa-Mail-Has-Arrived.wav
                critical: 1
                volume: 0.3
```
## Lovelace Custom Card Setup

You can create your own card using the entities generated by the integration and the front end Lovelace editor provided by Home Assistant. A few options provided by the community are provided below.

**Note:** The local file camera reloads the file after 10 seconds. If the gif is langer than 10 seconds not all mail with be shown. Please use a [picture entity card](https://www.home-assistant.io/lovelace/picture-entity/) with the camera view set to live.

### Option 1: Lovelace Manual Card
```yaml
type: vertical-stack
cards:
  - type: picture-entity
    entity: camera.mail_usps
    aspect_ratio: 50%
    name: Mail
    camera_view: live
    show_name: false
    show_state: false
  - type: entity-filter
    state_filter:
      - operator: '>'
        value: '0'
    entities:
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


```
### Option 2: [Vertical Stack Custom Card](https://github.com/ofekashery/vertical-stack-in-card)
```yaml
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
### Option 3: [Vertical Stack Custom Card](https://github.com/ofekashery/vertical-stack-in-card)
```yaml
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
 ### Option 4: [Mail and Packages Custom Card](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages-Custom-Card).
Use the `sensor.mail_image_url` for the GIF Sensor or the camera entity you created earlier to dimply the USPS Informed Delivery image.
 ![Card screenshot](https://raw.githubusercontent.com/moralmunky/Home-Assistant-Mail-And-Packages-Custom-Card/master/img/card-image.png "Card screenshot")
 
