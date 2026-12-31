# Custom Adblocker

A Manifest V3 extension for Chrome, Edge, Brave and other Chromium browsers.
Stops popups, popunder tabs and click traps by behaviour, not just by domain
list. One-click on/off and per-site pause.

Use it together with
[uBlock Origin Lite](https://chromewebstore.google.com/detail/ublock-origin-lite/ddkjiahejlhfcafbddmgiahcphecmpfh),
which is free. uBlock Lite blocks banners, trackers and YouTube ads from lists
that are updated all the time; this extension catches the popups from ad sites
that are on no list yet. Without uBlock Lite it still handles YouTube ads
itself, but most banners will show.

**2.0.0:** works alongside uBlock Origin Lite and leaves YouTube to it. Closes
the dead tabs left by blocked ads, stops ad windows attached to ordinary links,
and no longer reloads forever on sites that have moved to a new address. New
permission: "Manage your apps, extensions, and themes", used only to see
whether uBlock is installed and on.

## Install on Windows

In PowerShell:

```powershell
irm https://raw.githubusercontent.com/tristanmuzzu/custom-adblocker/main/install.ps1 | iex
```

This puts the extension in `%LOCALAPPDATA%\CustomAdblocker` and opens the
extensions page. Then, once:

1. Turn on **Developer mode** (top right).
2. Click **Load unpacked** and pick `%LOCALAPPDATA%\CustomAdblocker`
   (the script copied the full path to the clipboard).
3. Pin **Custom Adblocker** from the puzzle-piece menu.
4. Add [uBlock Origin Lite](https://chromewebstore.google.com/detail/ublock-origin-lite/ddkjiahejlhfcafbddmgiahcphecmpfh).
   A green dot in the Custom Adblocker popup means the two are working together.

If the extensions page did not open, type `chrome://extensions` in the address bar.

Leave that folder in place; the browser loads the extension from it.
Browsers block automatic loading of unpacked extensions, so those clicks
can't be scripted.

**Update:** run the same command again, click the reload arrow on the
Custom Adblocker card, and refresh open tabs.

## Install on macOS or Linux

Download this repository (Code → Download ZIP), unzip it somewhere permanent,
then do steps 1–4 above with that folder.

## Using it

- **Toolbar icon:** master switch, block counter, per-site controls.
- **Alt+Shift+A:** turn it on or off.
- **Pause on this site:** leaves one site alone.
- **Strict:** closes any tab a site opens toward a different site.

Not for Firefox.

## For Claude Code

If someone asks you to install this: run the PowerShell command above (on
Windows), then walk them through steps 1–4, telling them the exact folder
path the script printed. Check with them that the Custom Adblocker card
appears with no errors and that the icon shows in the toolbar.
