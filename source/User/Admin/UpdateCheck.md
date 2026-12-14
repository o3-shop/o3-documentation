# Update check

The admin tells you when a new shop version or a new version of an active module is available. This is the update check, new in 1.6.0.

## Where you see it

- On the start page of the admin, a box *Update Check* appears when something is out of date. It shows the new shop version, and a table of the active modules with their installed version, the available version and a link with details.
- In the admin header, the icon *Check for updates* runs the check at once. It is always there, also when the automatic check is off. It is hidden when the shop cannot reach the update servers.

The check runs when you open the start page, but at most once in 24 hours per login. The icon ignores this and checks again.

## Switch the automatic check on or off

Open *Master Settings*, *Core Settings*, tab *Settings*. Tick or untick *Check for available updates regularly* and save.

The icon in the header works either way.

## What the shop sends

The check sends these data to `https://updates.o3-shop.com/check/v1`:

- the shop version,
- the shop URL,
- the ids and versions of all configured modules, active or not.

Only active modules are shown in the answer. If you do not want to send this data, switch the automatic check off and do not use the icon. If the update server does not answer within 5 seconds, the shop asks the GitHub releases of `o3-shop/o3-shop` instead. That answer covers the shop version only, no modules.

## What to do about an update

The check only informs. It never updates anything. To update, see [Update](../Installation/Update.md) and [Update the shop with shop:update](../Operation/UpdateShop.md).
