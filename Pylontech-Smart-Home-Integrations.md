# Beyond Home Assistant: Pylontech with Jeedom, Node-RED, Domoticz & openHAB

*Also published on the official site: [pylon-monitor.com/guides/pylontech-smart-home-integrations-guide](https://pylon-monitor.com/guides/pylontech-smart-home-integrations-guide) — also available in [French](https://pylon-monitor.com/fr/guides/pylontech-smart-home-integrations-guide), [German](https://pylon-monitor.com/de/guides/pylontech-smart-home-integrations-guide), [Spanish](https://pylon-monitor.com/es/guides/pylontech-smart-home-integrations-guide), [Italian](https://pylon-monitor.com/it/guides/pylontech-smart-home-integrations-guide), [Dutch](https://pylon-monitor.com/nl/guides/pylontech-smart-home-integrations-guide).*

Don't run Home Assistant? The same JSON endpoint and MQTT topics that power its integration work identically in Jeedom, Node-RED, Domoticz, openHAB, and anything else that can make an HTTP request.

*Pylon-Monitor itself is plug & play — live in under 2 minutes, no soldering, no firmware to flash — regardless of which platform you connect it to afterwards.*

## One JSON endpoint, every platform

Home Assistant gets most of the attention — understandably, it's the most common home-automation platform out there, and **[we've written a whole guide to it](Pylontech-Home-Assistant-MQTT-Guide)**. But the actual mechanism underneath is deliberately simple: one HTTP endpoint, `GET /api.json?key=<access-key>`, plain JSON in return. The key is on the device, in *Settings › Access key*. Anything that can make an HTTP request and parse JSON can pull Pylontech battery data from it. That's Jeedom, Node-RED, Domoticz, openHAB, Grafana, a Python script, a cron job with `curl` — all reading the exact same data, none of them needing a vendor SDK.

![Pylontech monitoring device JSON API response showing structured battery data](https://pylon-monitor.com/assets/img/screenshots/pylontech-monitoring-json-api.webp)

*The same JSON response powers every integration below — no platform-specific plugin required on the device side.*

## Jeedom

Jeedom doesn't need a dedicated Pylontech plugin. Install the standard **JSON** plugin from the Jeedom store, point an equipment at `http://<device-ip>/api.json?key=<access-key>`, and map JSON paths to commands — `summary>soc`, `summary>voltage`, `summary>state`, `net>rssi`, and so on. A 30–60 second polling interval is plenty; battery telemetry doesn't change fast enough to need anything tighter.

## Node-RED

Two options, and they mirror the Home Assistant choice almost exactly. Poll with an **http request** node (method `GET`, URL `http://<device-ip>/api.json?key=<access-key>`, return type "a parsed JSON object"), triggered by an inject node on a timer, and read fields like `msg.payload.summary.soc` downstream. Or, if MQTT is already configured on the device, subscribe directly to `pylon-monitor/state` with an MQTT-in node instead — updates arrive as they happen, no polling loop to manage. [A flow to import](https://github.com/nejib1/Pylon-Monitor/blob/main/examples/node-red-flow.json).

![Pylon-Monitor device ports — RJ45 Console connector and USB-C power](https://pylon-monitor.com/assets/img/product/pylon-monitor-rj45-usbc-ports.webp)

*One RJ45 cable to the battery's Console port, one USB-C cable for power — everything else happens over the network, to whichever platform is listening.*

## Domoticz

Domoticz doesn't ship a native JSON-polling sensor type out of the box, but the standard workaround is well-trodden: a small script (Python, or Domoticz's own Lua/Blockly event scripting) fetches `/api.json` on a timer and pushes the values into Dummy/Virtual sensors via Domoticz's own JSON API. It's a few more minutes of setup than Jeedom or Node-RED, but it's a one-time task, and the sensors behave exactly like any other Domoticz device afterward — full history graphs, notifications, the works.

## openHAB

openHAB's **HTTP Binding** handles this natively: define a Thing pointing at `http://<device-ip>/api.json?key=<access-key>` with a refresh interval, then map individual channels to JSON paths using a transformation (JSONPath) to pull out `summary.soc`, `summary.voltage`, and so on into separate Items. No custom binding needed — the generic HTTP one covers it. [Files to copy](https://github.com/nejib1/Pylon-Monitor/tree/main/examples/openhab).

## Grafana, scripts, and anything else

If a tool has a "JSON API" or "HTTP" data source — Grafana's JSON API plugin, Telegraf's HTTP input, a Python script with `requests`, a shell one-liner with `curl | jq` — it can read this endpoint the same way. This is deliberately not a walled garden: the device doesn't care what's on the other end of the HTTP request, which means it doesn't become obsolete the day you switch home-automation platforms.

## Polling vs. MQTT: which to use where

Most of the platforms above default to polling the JSON API on a timer, which is simple and works everywhere. If your platform also speaks MQTT (Node-RED and Home Assistant both do natively), subscribing to `pylon-monitor/state` instead means updates arrive the moment they're published rather than waiting for the next poll — and you also get the retained **availability** topic for free, so you know immediately if the device itself has gone offline rather than guessing from a stale value. Polling every 30–60 seconds is more than adequate for anything battery-related, though — this isn't data that benefits from sub-second latency.

> **Same data, no favourites.** Home Assistant gets a dedicated auto-discovery path because it's the most common request, not because the other platforms are second-class. Every platform above reads from the exact same JSON structure and MQTT topics — see **[what those fields actually mean](Pylontech-Diagnostics-101)** once the data is flowing.

## FAQ

**Does Pylontech monitoring work with Jeedom?**
Yes. The standard JSON plugin available in the Jeedom store can poll the device's `/api.json` endpoint directly and map fields to commands — no custom Jeedom plugin is needed.

**Can I connect a Pylontech battery to Node-RED?**
Yes, two ways: poll `/api.json` with an http request node, or subscribe to the MQTT state topic with an MQTT-in node if MQTT is configured on the device.

**Does this work with Domoticz or openHAB too?**
Yes. Domoticz typically uses a small script to push values into Dummy/Virtual sensors via its own API; openHAB's built-in HTTP Binding can poll the JSON endpoint directly with no custom binding required.

---

**Keep reading:** [Pylontech Monitoring: The Complete Guide](Pylontech-Monitoring-Guide) · [Pylontech in Home Assistant](Pylontech-Home-Assistant-MQTT-Guide) · [Pylontech Diagnostics 101](Pylontech-Diagnostics-101)

Pylon-Monitor's JSON API and MQTT topics are open, documented, and platform-agnostic from day one — plug it into whatever you already run. One-time purchase, no subscription. → [The four models and their prices](https://pylon-monitor.com/models)
