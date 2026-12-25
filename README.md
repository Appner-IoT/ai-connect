# Appner AI Connect

**English** · [Español](README.es.md)

Ask your AI assistant about your Appner IoT fleet in plain words:
*"How many devices do I have?"*, *"Which trucks stopped reporting today?"*,
*"Where is VEH-FRESHBOX-01?"*

Every assistant connects to the same Appner server, `https://mcp.appner.com/mcp`, and you sign
in with your Appner email, password and company name (tenant). The assistant gets exactly your
Appner role and only your company's data. This repository also ships **skills**: short guides
that help the assistant answer fleet questions (device state, offline devices, telemetry,
locations and geofences, alerts, device commands) in fewer steps.

## Get started

The [setup guide](https://github.com/Appner-IoT/ai-connect/wiki) has the steps for each
assistant: Claude Code, Claude (web and desktop), ChatGPT, OpenAI Codex, Gemini, Antigravity
and Cursor.

In Claude Code the plugin adds three shortcuts:

| Command | What it does |
| --- | --- |
| `/appner-iot:fleet` | Fleet overview: totals, online and offline, devices that need attention |
| `/appner-iot:offline [hours]` | Devices that stopped reporting, most urgent first |
| `/appner-iot:where <device>` | Last known location of a device, by name, IMEI or serial number |

## What the assistant can do

| Your Appner role | The assistant can |
| --- | --- |
| Operator | read devices, telemetry, geofences, alerts and commands |
| Admin | the above, plus queue device commands (only when you ask) and read usage and the audit log |
| Owner | the above, plus list Grafana tokens (new tokens are created in the Appner web app) |

To disconnect, remove the connector or extension in your assistant, or ask your Appner
administrator to remove your access.

## Questions

Contact your Appner administrator, or see https://appner.com.

## Privacy

What the connector accesses and stores is described in the Appner
[Product Privacy Policy](https://appner.com/en/product-privacy-policy/) (section 5, AI assistant connector).
