Jump to: [Getting the image](#getting-the-image) | [Displaying the image](#displaying-the-image)

# Getting the image

## Built-in Camera Entity (Recommended)

The integration automatically creates a **USPS camera entity** (`camera.mail_usps_camera`) that serves the current Informed Delivery GIF directly. No manual setup is required — the camera is available as soon as the integration is configured and an Informed Delivery email has been processed.

You can use this camera entity directly in any Lovelace card that supports cameras (picture entity card, picture elements, etc.).

> **Note:** The camera entity is enabled by default. If you don't see it, check **Settings** → **Devices & services** → **Integrations** → **Mail and Packages** → **entities** to confirm it is enabled.

### Using Camera Proxy in Notifications (Recommended)

Instead of exposing images publicly via `www/` or configuring external image URLs, modern Home Assistant notifications can use Home Assistant's built-in authenticated camera proxy:

* **iOS Companion App**: Attach via `entity_id: camera.mail_usps_camera`.
* **Android Companion App**: Attach via `image: "/api/camera_proxy/camera.mail_usps_camera"`.

**Benefits of using the camera proxy:**
* **No `www` file copying required**: You do not need to enable "Allow external image use".
* **Secure and authenticated**: Images are authenticated and token-signed by Home Assistant, rather than placed in an unauthenticated public `/local/` directory.
* **Works seamlessly with Nabu Casa / Remote UI**: No manual external URL or base URL configuration required.

See [Notifications Wiki](Notifications) for complete automation examples.

## Option 1: Image URL Sensor (Legacy / Webhooks)

Use `sensor.mail_image_url` when an internet-accessible URL is needed — for example, in iOS/Android push notifications sent via the Companion App.

**Requirements:**
* **Allow external image use** must be enabled in the integration options.
* A `Internal URL`, `External URL`, or [Nabu Casa](https://www.nabucasa.com/) remote UI URL must be configured in Home Assistant's general settings. The integration uses whichever is available, preferring External URL first.

**Where to use it:**
* [Mail and Packages Custom Card](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages-Custom-Card)
* [iOS and Android push notifications](https://companion.home-assistant.io/docs/notifications/notification-attachments)

#### Privacy / Security Note

Files stored in the `www` Home Assistant folder are publicly accessible unless you have taken additional security measures outside of Home Assistant. For increased security, the USPS Informed Delivery image is given a random filename by default.

## Option 2: File Path Sensor

`sensor.mail_image_system_path` exposes the local filesystem path to the current GIF. Use this when you need to reference the file directly on the host (e.g. for local-only integrations or automations that move/copy the file).

---

# Displaying the image

## Built-in Camera and Custom Card

The [Mail and Packages Custom Card](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages-Custom-Card) can be installed manually or through HACS. It works with the built-in `camera.mail_usps_camera` entity or `sensor.mail_image_url`.

<img src="https://raw.githubusercontent.com/moralmunky/Home-Assistant-Mail-And-Packages-Custom-Card/master/img/card-image.png" width="350">

## Standard Lovelace Cards

> **Note:** The camera entity refreshes every 10 seconds. If your GIF is longer than 10 seconds, use a [picture entity card](https://www.home-assistant.io/lovelace/picture-entity/) with `camera_view: live` so all mail pieces are shown.

### Example 1: Picture Entity Card

```yaml
type: picture-entity
entity: camera.mail_usps_camera
aspect_ratio: 50%
name: Mail
camera_view: live
show_name: false
show_state: false
```

### Example 2: Vertical Stack

```yaml
type: vertical-stack
cards:
  - type: picture-entity
    entity: camera.mail_usps_camera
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
      - entity: sensor.mail_usps_delivering
        name: USPS Delivering
      - entity: sensor.mail_fedex_delivering
        name: FedEx Delivering
      - entity: sensor.mail_ups_delivering
        name: UPS Delivering
      - entity: sensor.mail_packages_in_transit
        name: Packages In Transit
      - entity: sensor.mail_packages_delivered
        name: Packages Delivered
      - entity: sensor.mail_updated
        name: Last Updated
```

### Example 3: Picture Elements Card (with overlays)

```yaml
type: picture-elements
image: local/mail_and_packages/white.png
entity: camera.mail_usps_camera
tap_action:
  action: more_info
hold_action:
  action: none
elements:
  - type: image
    entity: null
    camera_image: camera.mail_usps_camera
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
    entity: camera.mail_usps_camera
    image: local/mail_and_packages/vignette.png
    style:
      top: 50%
      left: 50%
      width: 100%
```
