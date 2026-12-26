# Pylontech in Home Assistant: The Complete MQTT & REST Integration Guide

*Also published on the official site: [pylon-monitor.com/guides/pylontech-home-assistant-mqtt-guide](https://pylon-monitor.com/guides/pylontech-home-assistant-mqtt-guide) — also available in [French](https://pylon-monitor.com/fr/guides/pylontech-home-assistant-mqtt-guide), [German](https://pylon-monitor.com/de/guides/pylontech-home-assistant-mqtt-guide), [Spanish](https://pylon-monitor.com/es/guides/pylontech-home-assistant-mqtt-guide), [Italian](https://pylon-monitor.com/it/guides/pylontech-home-assistant-mqtt-guide), [Dutch](https://pylon-monitor.com/nl/guides/pylontech-home-assistant-mqtt-guide).*

Two integration paths, both built into the firmware, neither requiring a custom component. Here's exactly how MQTT auto-discovery and the REST platform work, and which one you should actually use.

*Getting Pylon-Monitor itself running takes under 2 minutes — plug & play, no soldering, no firmware to flash. This guide picks up from there, once the device is on your network.*

## Two ways in, both already built into the firmware

Ask ten people how they'd connect a Pylontech battery to **Home Assistant** and you'll get ten different half-answers involving custom components, HACS repositories, or YAML someone copy-pasted from a forum three years ago. With Pylon-Monitor there's no guessing: the device ships with two integration paths built directly into the firmware, and neither one requires installing anything on the Home Assistant side.

Both read from the same underlying data — the battery's Console port — so the choice isn't about capability, it's about what you already have running.

## Option 1 — MQTT auto-discovery, the fast path

If Home Assistant already has the *Mosquitto broker* add-on running (most installations do), this is the option to use. Enter the broker's IP, port, username and password on the device's Settings page, save, and within about five seconds 11 sensors show up automatically, plus 5 for each battery when you have several, under **Settings → Devices & Services → MQTT** — grouped into a single device card called *Pylon-Monitor*. No YAML, no restart, no manually defined entities.

The 11 sensors: SOC, SOH, voltage, current, power, battery temperature, MOSFET temperature, charge cycles, battery state, cell imbalance, and battery count. Plus one extra signal that matters more than people expect: an **availability** topic backed by a proper MQTT Last-Will-and-Testament, so every sensor correctly greys out in Home Assistant the moment the device loses power or WiFi — instead of silently freezing on its last known value, which is the failure mode that actually burns people (an alarm that never fires because the "last known SOC" looked fine).

![Pylon-Monitor Settings page with real MQTT Home Assistant broker configuration fields filled in](https://pylon-monitor.com/assets/img/screenshots/pylon-monitor-home-assistant-mqtt-setup.webp)

*Four fields — broker IP, port, username, password — is the entire MQTT setup on the device side.*

> 💡 **Tip:** create a dedicated MQTT user for the device (in the Mosquitto add-on config or Home Assistant's People & add-ons settings) instead of reusing your own login. It costs one extra minute and means you can revoke the device's access independently later.

### Discovery topics published by the firmware

| Sensor | Discovery topic |
|---|---|
| Battery SOC | `homeassistant/sensor/pylon-monitor/soc/config` |
| Battery SOH | `homeassistant/sensor/pylon-monitor/soh/config` |
| Battery voltage | `homeassistant/sensor/pylon-monitor/voltage/config` |
| Battery current | `homeassistant/sensor/pylon-monitor/current/config` |
| Battery power | `homeassistant/sensor/pylon-monitor/power/config` |
| Battery temperature | `homeassistant/sensor/pylon-monitor/temp/config` |
| MOSFET temperature | `homeassistant/sensor/pylon-monitor/mostemp/config` |
| Charge cycles | `homeassistant/sensor/pylon-monitor/cycles/config` |
| Battery state | `homeassistant/sensor/pylon-monitor/state/config` |
| Cell imbalance | `homeassistant/sensor/pylon-monitor/celldelta/config` |
| Battery count | `homeassistant/sensor/pylon-monitor/units/config` |

All 11 share one state topic (`pylon-monitor/state`, hostname-prefixed) and the device publishes a retained availability topic (`pylon-monitor/status` → `online` / `offline`).

## Option 2 — REST, if you don't run MQTT

No broker, no problem. Home Assistant's built-in `rest` platform can poll the device's `/api.json` endpoint directly every 30 seconds and create six sensors — SOC, SOH, voltage, current, power and state. The YAML block isn't something you have to write from scratch: the device's own Settings page generates it for you, with your IP and your access key already filled in. Copy, paste into `configuration.yaml`, restart Home Assistant.

```yaml
rest:
  - resource: "http://<DEVICE-IP>/api.json?key=<ACCESS-KEY>"   # key: Settings > Access key
    scan_interval: 30
    sensor:
      - name: "Pylontech SOC"
        value_template: "{{ value_json.summary.soc }}"
        unit_of_measurement: "%"
        device_class: battery
      - name: "Pylontech SOH"
        value_template: "{{ value_json.health.soh }}"
        unit_of_measurement: "%"
      - name: "Pylontech Voltage"
        value_template: "{{ value_json.summary.voltage }}"
        unit_of_measurement: "V"
        device_class: voltage
      - name: "Pylontech Current"
        value_template: "{{ value_json.summary.current }}"
        unit_of_measurement: "A"
        device_class: current
      - name: "Pylontech Power"
        value_template: "{{ value_json.summary.power }}"
        unit_of_measurement: "W"
        device_class: power
      - name: "Pylontech State"
        value_template: "{{ value_json.summary.state }}"
```

![Home Assistant REST YAML configuration block generated automatically by the Pylon-Monitor device for Pylontech sensors](https://pylon-monitor.com/assets/img/screenshots/pylon-monitor-home-assistant-rest-api.webp)

*The REST YAML block, generated on-device with the correct IP already filled in — nothing to type from memory.*

> ⚠️ **Don't run both for the same sensor.** Enabling MQTT auto-discovery and also adding the REST block creates duplicate entities for the same values. Pick one — MQTT already covers everything REST does, plus more sensors and the availability signal, so there's rarely a reason to combine them.

## Which one should you actually pick?

- **Already running a Mosquitto broker?** Use MQTT auto-discovery. It's faster to set up, gives you more sensors, and the availability signal alone is worth it.
- **No broker, don't want to install one just for this?** REST works fine. The polling delay versus MQTT's push won't matter for battery telemetry — it doesn't change fast.
- **Running a large HA instance with dozens of MQTT devices already?** One more device on the broker is free. Go MQTT.

## What to actually do with the sensors

New sensors on their own are just numbers on a card. A few ideas that turn them into something useful, with [a card, four automations and the Energy dashboard ready to paste](https://github.com/nejib1/Pylon-Monitor/tree/main/examples):

- **Low-SOC notification.** A simple automation triggered on the SOC sensor dropping below a threshold — push notification via the Home Assistant app, no need for the device's own Pushover alarm if you'd rather centralize alerting in HA.
- **Cell-imbalance watch.** Cell imbalance rarely spikes suddenly, but a slow upward trend over weeks is exactly the kind of thing a Home Assistant history graph catches that a one-off glance at the TFT screen won't.
- **Dashboard card next to your solar/inverter data.** If you already track production and consumption in Home Assistant, dropping the Pylontech SOC and power sensors onto the same dashboard finally gives you the full picture in one place, instead of switching between apps.

For a deeper read on what these numbers mean and which ones deserve an actual alarm (versus which are just background noise), see **[Pylontech Diagnostics 101](Pylontech-Diagnostics-101)**.

## Quick troubleshooting

- **MQTT line stays red / not connecting:** double-check broker IP and credentials — a dedicated MQTT user (see tip above) is the most common fix when a reused HA login unexpectedly fails.
- **Duplicate entities:** you've got both MQTT and REST configured for the same values — remove one.
- **Sensor shows "unavailable":** if this happens exactly when the device loses WiFi or power, that's the availability signal working as intended, not a bug.

## Don't use Home Assistant?

Everything above rides on the same `/api.json` endpoint and MQTT topics that power Jeedom, Node-RED, Domoticz and openHAB integrations too — see **[every other way to connect a Pylontech battery to a smart home platform](Pylontech-Smart-Home-Integrations)** if Home Assistant isn't your stack.

## FAQ

**Do I need an MQTT broker to use Pylontech in Home Assistant?**
No. If you don't run an MQTT broker, Home Assistant's built-in REST platform can poll the device's JSON API directly and create six sensors — no broker required.

**How many sensors does Pylontech monitoring give me in Home Assistant?**
MQTT auto-discovery creates 11 sensors, plus 5 per battery when you have several, and an availability signal. The REST platform creates 6 sensors from the same underlying data.

**Can I use both MQTT and REST at the same time?**
You can, but you shouldn't for the same values — it creates duplicate entities. Pick MQTT if you have a broker (it covers everything REST does and more); use REST only if you don't.

---

**Keep reading:** [Pylontech Monitoring: The Complete Guide](Pylontech-Monitoring-Guide) · [Pylontech Diagnostics 101](Pylontech-Diagnostics-101) · [Beyond Home Assistant: Jeedom, Node-RED, Domoticz & openHAB](Pylontech-Smart-Home-Integrations)

Pylon-Monitor ships with both integrations built in — MQTT auto-discovery and the REST YAML generator are already on the device, ready the moment you plug it in. One-time purchase, no subscription. → [The four models and their prices](https://pylon-monitor.com/models)
