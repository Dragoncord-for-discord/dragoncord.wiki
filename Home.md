# About
Dragoncord is [Webcord](https://github.com/SpacingBat3/WebCord) + [Better Discord](https://github.com/BetterDiscord/BetterDiscord)

Currently (08.04.2022) project in development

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

# Installing and Running
You need install [Git](https://git-scm.com/) and [Node.js](https://nodejs.org/en/download/)

Open shell and run:

``git clone https://github.com/Dragoncord-for-discord/dragoncord``

``cd dragoncord``

``npm i``

``npm run dragoncord:start`` (Run dragoncord)

``npm run dragoncord:plug`` or ``npm run dragoncord:unplug`` currently not working and not supported

# FAQ

## (node:8808) UnhandledPromiseRejectionWarning: Error: Uncaught Error: An object could not be cloned.
This is electron.js bug, that's not my problem, and i don't know how to fix it

## When i go to other client, plugins and themes unload
It's fixed in build 09.04.2022. Just go to Dragoncord context menu > Reload plugins/themes or click Alt + Shift + Z

## Project supported on Linux and macOS?
Of course! The project works on both macOS and linux, although not particularly well

## I can run Dragoncord on Windows XP?
Very hard question, i don't checked it

## Dragoncord supports themes from Powercord/Better Discord?
Yes, but before you need make some things
Check "Compatibility with other clients"