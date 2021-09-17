# Structure of a Plugin 

A simple Plugin usually consists of 2 files, `index.js` and `manifest.json`.

The Structure of your plugin should look like this for it to work, additional files and folders can be created but this is the bare minimum to get it to work

```txt
🗀 example-plugin
 |_ manifest.json
 |_ index.js
```

## manifest.json
This file is required in every Plugin and provides Powercord with information about your plugin, an example manifest.json file with all available fields would look like this

```js
{
  "name": "Example Name",
  "version": "1.0.0",
  "description": "My Plugin does this",
  "author": "DiscordName#0001",
  "license": "MIT",
  "nsfw": false,
  "permissions": "ext_api"
```

The `name`, `version`, `description`, `author` and `license` Attributes are Required for your plugin to work.

The `nsfw` attribute has to be set to true if your Plugin uses Content considered Not Safe for Work, `permissions` has to include `"exp_api"` if you use an API not provided by powercord.dev

## index.js

The `index.js` file is the heart of your Plugin, as this is the only file Powercord tries to run, it should unite every file you need for your Plugin.
Your `index.js` file should contain these lines to make your Plugin work!

```js
const { Plugin } = require("powercord/entities");

module.exports = class PluginName extends Plugin {
  startPlugin() {
    // Initializing Here
  }
  pluginWillUnload() {
    // Unloading Here
  }
}
```

Time to take a closer Look.

