Base Mod Overview
-----------------------------------------------------

MSC Odo Goal is a _My Summer Car mod_ that adds a custom Satsuma odometer _HUD_ with a configurable distance goal system.

The base mod works completely on its own.

Bridges (_Streamlabs_ / _TikTok_) are **optional**.

What the Base Mod Does
-----------------------------------------------------

The base mod adds a HUD that displays:

* Current Odometer Distance `(KM)`

* Goal Distance `(KM)`

* Distance Left to Goal

* Progress Bar

* Timer `(Days / Hours / Minutes / Seconds)`

The HUD is styled to match the My Summer Car stats look as best as possible:

* Yellow outlined text

* Black progress bar with white fill

How the Goal System Works
-----------------------------------------------------

The mod tracks:

* Total distance driven in the Satsuma

* Your custom goal distance

As you drive:

* The progress bar fills

* Distance left decreases

You can reset the goal at any time in Mod Settings.

Timer System
-----------------------------------------------------

The mod includes a _built-in timer_ that:

* Tracks total play time while the mod is active

* Saves automatically

* Continues from where it left off

You can _reset_ the timer in _Mod Settings_.

HUD Features
-----------------------------------------------------

The HUD:

* Is draggable

* Can be repositioned

* Has adjustable scale `(0.5x to 2.5x)`

* Can show or hide:

  * Timer

  * Bridge status

All changes are _saved_ automatically.

Save System
-----------------------------------------------------

The mod stores data in:

`save.txt`

Located in:

`steamapps\common\My Summer Car\Mods\Assets\MSCODOGOALTWITCH`

Saved values include:

* Goal distance

* Timer

* HUD position

* HUD scale

This file is simple and lightweight for reliability.

Works Without Bridges
-----------------------------------------------------

The base mod does **NOT** require:

* Twitch

* Streamlabs

* TikTok

* Internet connection

It functions fully _offline_.

Bridges only add live event support.

Bridge Integration (_Optional_)
-----------------------------------------------------

If a bridge is running:

* Events can increase your goal distance.

* The mod connects via local _WebSocket_.

* If no bridge is running, nothing breaks.

The HUD always works.

Designed For
-----------------------------------------------------

MSC Odo Goal is designed for:

* Personal distance challenges

* Stream challenges

* Community-driven goals

* Long playthrough tracking