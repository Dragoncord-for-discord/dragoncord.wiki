# About plugins
You can code plugins on: NodeJS and JavaScript

# About themes
You can code themes on: CSS, SCSS and CSS3

# Folders
 - /plugins/your_plugin_name/main.js (For JavaScript plugins)
 - /dcord_node_plugins/your_node_plugin_name/main.js (For NodeJS plugins)
 - /themes/your_theme_name/main.css

# API
## README (WARNING)
The API is still incomplete and unstable

Get ready for bugs and many other problems

## DragoncordAPI (Class)
### Methods
#### injectCSS
DragoncordAPI.injectCSS(styleString: String);

Injecting CSS

#### setSplashTipTitle
DragoncordAPI.setSplashTipTitle(tipTitleString: String);

Set tip title

#### setSplashTip
DragoncordAPI.setSplashTip(tipString: String);

Set tip info

#### showNotification
DragoncordAPI.showNotification(html: string);

Show notification in-app

#### showNotification
DragoncordAPI.showNotification(html: string);

Show notification in-app

#### makeRequest
DragoncordAPI.makeRequest(method: string, url: string);

Make request to web-server

#### loginByToken
DragoncordAPI.loginByToken(token: string);

Login to account by token