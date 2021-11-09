* [Install the extension in development mode](https://github.com/gummyWalrus/POST-to-lemmies/wiki/Rolling-release-installation)
* The sources are immediatly editables and development mode reloads the extension after each modification, no need to click the 'Reload' button in 'about:debugging'
* Please make sure to follow Firefox's rules on [building a cross browser extension](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Build_a_cross_browser_extension) and [Firefox's addons policy](https://extensionworkshop.com/documentation/publish/add-on-policies/)

# Building your work

## Firefox
* To build the .zip/.xpi file use the web-ext npm package.
```bash
npm i -g web-ext
```
* Build command, execute at repository root : Outputs a .zip file of the extension in ./web-ext-artifacts/.
```bash
web-ext build
```

* You can rename the *.zip into a *.xpi file since it is the same format, the extension will not break

## Chrome
* Open ``chrome://extensions/`` page
* Click on ``Pack extension`` in the top-left corner
* Browse your filesystem to your extension folder and select it as the extension root 
