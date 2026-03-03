Troubleshooting
-------------------------------------------------

If something is not working, check the following.

The Bridge Won’t Connect
-------------------------------------------------

* Confirm the bridge is in:
  steamapps\common\My Summer Car\Mods\Assets\MSCODOGOALTWITCH

* Make sure the correct port is set.

* Ensure websocket-sharp.dll is present.

* Check that no firewall is blocking localhost connections.

The Mod Says “Bridge Locked”
-------------------------------------------------

This means:

The mod attempted to connect 3 times and failed. This is a Fail-safe Mode.
It turns off the bridge connection to prevent unnecessary background actions.

This usually happens when the bridge is not running.
Make sure that the bridge is open and running if you want Streamlabs or Tiktok actions to 
increase your goal distance.

To retry:

* Open Mod Settings

* Click "Try Connect to Bridges Now"

If you dont want the Streamlabs or Tiktok inegration turned on,
simply turn off the bridges connection in the settings menu
and additionally turn off the portion of the hud that shows the connections.

Donations Are Not Increasing the Goal
-------------------------------------------------

* Make sure the correct bridge is running.

* Confirm the bridge shows connected in its console.

* Verify the bridge is sending events.

The HUD Is Working But No Events Trigger
-------------------------------------------------

This means:

* The mod is working.

* The bridge is either not running or not connected.

Start or reconnect the bridge.