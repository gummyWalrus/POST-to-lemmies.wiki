# Alternative
 * Firefox : [Firefox's official documentation for development](https://developer.mozilla.org/en/docs/Mozilla/Add-ons/WebExtensions/Your_first_WebExtension#installing)

# Process
1. git clone the repository
```
git clone git@github.com:NiceOpenSource/posttolemmy.git
```

## Firefox
2. At the root of the repo, rename ``firefox.json => manifest.json``
2. Go to ``about:debugging#/runtime/this-firefox`` page in firefox
3. Click on ``Load Temporary Add-on``
4. Find the repository on your filesystem and open the file ``manifest.json``

## Chrome
2. At the root of the repo, rename ``chrome.json => manifest.json``
3. Go to ``chrome://extensions`` page in Google Chrome
4. Click ``Load unpacked`` in the top-left corner
5. Find the repository on your filesystem and select it as the extension's root

# Updating
Just pull new changes from the repository and they will be applied automatically, Chrome may require you to press the ``reload`` button on the ``chrome://extensions`` page
