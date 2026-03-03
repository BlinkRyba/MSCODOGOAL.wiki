MSC Odo Goal – Wiki
------------------------------------------------------------------------------------

Welcome to the official documentation for MSC Odo Goal and its bridge integrations.

MSC Odo Goal is a My Summer Car mod that adds a Satsuma odometer HUD with a configurable distance goal system and optional live platform integration through local bridges.

This wiki covers:

* Installing the base mod

* Setting up Streamlabs (Twitch) bridge

* Setting up TikTok bridge (Alpha)

* Troubleshooting common issues

* Understanding bridge connection behavior

* Development and architecture notes

Quick Links
------------------------------------------------------------------------------------

* [Installation Guide](https://github.com/BlinkRyba/MSCODOGOAL/wiki/Installation-Guide)

* [Streamlabs Bridge Setup](https://github.com/BlinkRyba/MSCODOGOAL/wiki/Streamlabs-(Twitch)-Bridge-Setup)

* [TikTok Bridge Setup (Alpha)](https://github.com/BlinkRyba/MSCODOGOAL/wiki/Tiktok-Bridge-Setup-(Alpha))

* [Troubleshooting](https://github.com/BlinkRyba/MSCODOGOAL/wiki/Troubleshooting)

* [Development Notes](https://github.com/BlinkRyba/MSCODOGOAL/wiki/Development---Architecture)

Current Releases
------------------------------------------------------------------------------------

* [MSCODOGOAL Release 1.1 (Base Mod)](https://github.com/BlinkRyba/MSCODOGOAL/releases/tag/Base_Mod_v1.1)

* [MSCODOGOAL Streamlabs Release 1.1](https://github.com/BlinkRyba/MSCODOGOAL/releases/tag/Streamlabs_Release_v1.1)

* [MSCODOGOAL TikTok Release Alpha 0.1](https://github.com/BlinkRyba/MSCODOGOAL/releases/tag/Tiktok_Release_v0.1-alpha)

The TikTok bridge is currently untested due to lack of a TikTok Live account and is seeking testers.

How It Works (High Level)
------------------------------------------------------------------------------------

The system consists of:

Base Mod
Handles:

* HUD rendering

* Goal tracking

* Timer

* Save persistence

* WebSocket connection to bridges

Bridge (Streamlabs / TikTok)
Handles:

* Platform connection

* Event conversion

* Sending KM values to the mod via local WebSocket

The mod never auto-launches bridges.
Bridges must be started manually.