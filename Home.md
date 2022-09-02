# About
Dragoncord is [Webcord](https://github.com/SpacingBat3/WebCord) + [Better Discord](https://github.com/BetterDiscord/BetterDiscord)

...and not only that.

This is lightweight Discord client focused on security and performance.

Currently (21.06.2022) project in development
UPD: Currently (02.09.2022) project in release

# Features
 - Themes load
 - Plugins load
 - Customization in config
 - Custom title bar
 - Save mode
 - Tray
 - Error handling (Beta)
 - Choosing versions of Discord (Stable, PTB or Canary) (Default PTB) (or you custom endpoint)
 - Hot keys
 - Voice chat

# Installing and Running
You need install [Git](https://git-scm.com/) and [Node.js](https://nodejs.org/en/download/)

Open shell and run:

One command version (Windows):
``git clone https://github.com/Dragoncord-for-discord/dragoncord & cd dragoncord & npm i & npm run start``

``git clone https://github.com/Dragoncord-for-discord/dragoncord`` (this was install stable version)

``cd dragoncord``

``npm i``

``npm run start`` (Run dragoncord)

``npm run plug`` or ``npm run unplug`` currently not working and not supported

# Installing dev branch
``git clone --single-branch --branch dev https://github.com/Dragoncord-for-discord/dragoncord``

# FAQ

## (node:8808) UnhandledPromiseRejectionWarning: Error: Uncaught Error: An object could not be cloned.
This is electron.js bug, that's not my problem, and i don't know how to fix it

## When i go to other client, plugins and themes unload
It's fixed in build 09.04.2022. Just go to Dragoncord context menu > Reload plugins/themes or click Alt + Shift + Z

## Project supported on Linux and macOS?
Of course! The project works on both macOS and linux, although not particularly well

## I can run Dragoncord on Windows XP?
No

## Dragoncord supports themes from Powercord/Better Discord?
Yes, but before you need make some things
Check "Compatibility with other clients"