<p align="center">
  <a href="https://pylon-monitor.com"><img src="https://raw.githubusercontent.com/nejib1/Pylon-Monitor/main/assets/pylon-monitor-banner.png" alt="Pylon-Monitor — remote monitoring &amp; diagnostics for your Pylontech battery" width="700"></a>
</p>

# Pylon-Monitor Wiki

Welcome. This wiki hosts the in-depth **Pylontech monitoring and diagnostics guides** written by the team behind [Pylon-Monitor](https://pylon-monitor.com) — a small, standalone, **plug & play** device for remote monitoring and diagnostics of Pylontech battery storage: connect it to the battery's Console port, join its WiFi setup portal, and it's live in **under 2 minutes**, with a JSON API, native Home Assistant / MQTT integration, and a built-in web dashboard.

These same guides are also published on the official site in 6 languages (English, French, German, Spanish, Italian, Dutch) — this wiki carries the English versions. See the [repository README](https://github.com/nejib1/Pylon-Monitor) for the SEO/documentation hub, or [pylon-monitor.com](https://pylon-monitor.com) for the product itself.

## Guides

- **[Pylontech Monitoring: The Complete Guide](Pylontech-Monitoring-Guide)** — what Pylontech monitoring actually means, why the console-and-laptop routine falls short, and how wireless/remote monitoring works without a cloud account.
- **[Pylontech in Home Assistant: MQTT & REST Guide](Pylontech-Home-Assistant-MQTT-Guide)** — MQTT auto-discovery vs. the REST platform, real topic names, the generated YAML, troubleshooting.
- **[Pylontech Diagnostics 101](Pylontech-Diagnostics-101)** — what SOC, SOH, cell imbalance, cycles and temperature actually mean, and what's normal vs. worth a closer look.
- **[Beyond Home Assistant: Jeedom, Node-RED, Domoticz & openHAB](Pylontech-Smart-Home-Integrations)** — connecting the same JSON API and MQTT topics to every smart-home platform besides Home Assistant.

## What this wiki is (and isn't)

This wiki is documentation and integration reference for the Pylon-Monitor device — not the firmware source code or hardware design, which aren't published here or anywhere else. Only the documented, stable, public interfaces (`/api.json`, MQTT topics, the web dashboard) are covered, which is everything an integration needs.

"Pylon-Monitor" and "Pylontech" are two different, unaffiliated entities: Pylontech is the battery manufacturer; Pylon-Monitor is an independent third-party monitoring accessory, not made or endorsed by Pylontech.

## Links

- [Official site](https://pylon-monitor.com)
- [Features](https://pylon-monitor.com/features)
- [Quick start](https://pylon-monitor.com/quickstart)
- [Installation guide](https://pylon-monitor.com/installation)
- [Home Assistant integration](https://pylon-monitor.com/home-assistant)
- [Firmware & changelog](https://pylon-monitor.com/firmware)
- [FAQ](https://pylon-monitor.com/faq)
