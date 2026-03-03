Development & Architecture
------------------------------------------------------

This page explains how MSC Odo Goal and its bridges are structured internally.

This is intended for advanced users.

High-Level Architecture
------------------------------------------------------

MSC Odo Goal is split into two main parts:

1. Base Mod (_Unity_ / _MSC Loader_)

2. External Bridges (_Streamlabs_ / _TikTok_)

These communicate using a local _WebSocket_ connection.

Why Use Bridges?
------------------------------------------------------

The mod itself does **NOT** connect directly to:

* Twitch

* Streamlabs

* TikTok

Instead, separate _bridge applications_ handle:

* Platform authentication

* Event listening

* Event conversion

* Sending data to the mod

This keeps the mod:

* Lightweight

* Stable

* Easier to debug

* Independent from platform API changes

Base Mod Responsibilities
------------------------------------------------------

The base mod handles:

* Rendering the HUD

* Tracking Satsuma odometer distance

* Managing the distance goal

* Displaying progress

* Timer tracking

* Save persistence `(save.txt)`

* Connecting to bridges via _WebSocket_

* Safe reconnect logic

The mod does NOT:

* Convert _USD_ to _KM_

* Authenticate with _streaming platforms_

* Store `API tokens`

All event conversion is handled by the _bridges_.

Bridge Responsibilities
------------------------------------------------------

Each bridge:

* Connects to its respective platform

* Listens for supported events

* Converts events into KM values

* Sends structured JSON messages to the mod

Example message format:

Donation event:
------------------------------------------------------

`{`
  `"type": "donation",`
  `"amount": 5.0`
`}`

Status event:
------------------------------------------------------

`{`
  `"type": "status",`
  `"clients": 1,`
  `"streamlabs_connected": true`
`}`

The mod treats "_amount_" as kilometers to add.

WebSocket Communication
------------------------------------------------------

Communication happens locally via:

`ws://127.0.0.1:<port>/`

Default ports:

* Streamlabs: `8765`

* TikTok: `8766`

The mod connects to bridges using _websocket-sharp_ via `reflection`.

Bridges must be started **manually**.

Reconnect Logic
------------------------------------------------------

To prevent console spam and infinite reconnect loops:

* The mod attempts to connect up to _3_ times.

* If all 3 attempts fail, retries are _locked_.

* User must press:
  "_Try Connect to Bridges Now_"

This applies whether:

* The bridge was never open

* The bridge was closed while connected

This behavior prevents flooding when bridges are offline.

Save System
------------------------------------------------------

The mod stores persistent data in:

`save.txt`

Stored values:

* `goal_km`

* `time_s`

* `hud_x`

* `hud_y`

* `hud_scale`

The _save file_ is simple `key:value` format for reliability and compatibility.

HUD System

The HUD:
------------------------------------------------------

* Uses MSC-style yellow outlined text

* Right-aligns left column labels

* Uses black progress bars with white fill

* Is draggable

* Is scalable `(0.5x–2.5x)`

No _Unity UI canvases_ are used — rendering is done in _OnGUI_.