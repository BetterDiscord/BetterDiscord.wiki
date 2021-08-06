# Overview

1. BetterDiscord plugins are limited to a single file.
2. The file must be named as `pluginname.plugin.js`, the plugin name can be whatever you want.
3. Plugin files require a special header ([[see this page for details|Plugin-and-Theme-METAs]])
4. The name defined in the header must match the variable/classname
5. Plugins must implement the [following functions](#required-functions): `getName`^, `getDescription`^, `getVersion`^, `getAuthor`^, `start` and `stop`. (^These functions are not needed if you add them to the META described in point 3)
   Optionally, you may implement `getSettingsPanel`, `load`, `observer`, and `onSwitch`. More details on each function below.
6. Plugins can make use of the [`BdApi`](#bdapi) object described [below](#bdapi).
7. Plugins can make use of any node modules or Discord modules (through webpack).
8. While plugins have access to other global variables, any globals made by BD that are not documented here are **subject to change** at any point.

# Details

Take a look at this [Example](https://gist.github.com/rauenzi/e5f4d02fc3085a53872b0236cd6f8225) for a template and description of each required and optional function.

For those using TypeScript you can use [this](https://www.npmjs.com/package/@types/bandagedbd__bdapi) types package for the `BdApi` object.

## Plugins require a special header

BetterDiscord requires information at the beginning of a plugin file to identify it. Please view the [[Plugin and Theme METAs|Plugin and Theme METAs]] page for information on that.

## Required Functions

#### `getName()`
The name for the plugin to be displayed to the user in the plugins page and for internal settings to use.

Note: This is no longer required if it is included in the meta.

**@Returns** `{string}` - the name for the plugin.

***

#### `getDescription()`
The description of the plugin shown in the plugins page.

Note: This is no longer required if it is included in the meta.

**@Returns** `{string}` - the description of the plugin.

***

#### `getVersion()`
The version of the plugin displayed in the plugins page.

Note: This is no longer required if it is included in the meta.

**@Returns** `{string}` - the version of the plugin.

***

#### `getAuthor()`
The author string for the plugin displayed in the plugins page.

Note: This is no longer required if it is included in the meta.

**@Returns** `{string}` - the author of the plugin.

***

#### `start()`
Called when the plugin is enabled or when it is loaded and was previously reloaded (such as discord start or reload).

***

#### `stop()`
Called when the plugin is disabled.

***


## Optional Functions

These functions can be useful but aren't necessary for the plugin to load and function.

#### `getSettingsPanel()`
Called when the user clicks on the settings button for the plugin. If this function is not implemented the button is not shown.

Note: The button will be disabled if the plugin is disabled to avoid errors with not-started plugins.

**@Returns** `{String|HTMLElement}` - either a valid string containing the html for the panel or an actual element to be injected into the settings panel.

***

#### `load()`
Called when the plugin is loaded regardless of if it is enabled or disabled.

***

#### `observer(changes)`
Called on every mutation that occurs on the `document`. For more information on observers and mutations take a look at [MDN's documentation](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver).

|Parameter|Type|Description|
|-|-|:-|
|`changes`|[MutationRecord](https://developer.mozilla.org/en-US/docs/Web/API/MutationRecord)|The mutation that occurred.|

***

#### `onSwitch()`
Called every time the user navigates such as changing channel, changing servers, changing to friends list, etc.

***


# BdApi

`BdApi` is a globally available access usable in plugins by any of the following ways: `BdApi`, `window.BdApi`, `global.BdApi`.

The following functions are available as a part of the `BdApi` object.

## Properties

#### `React`
The [React](http://reactjs.org/) module being used inside Discord.

***

#### `ReactDOM`
The [ReactDOM](https://reactjs.org/docs/react-dom.html) module being used inside Discord.

***

#### `Plugins`
An instance of [AddonAPI](#addonapi) to access plugins.

***

#### `Plugins`
An instance of [AddonAPI](#addonapi) to access themes.

***

#### `settings`
Gives access to BetterDiscord's internal settings object and is therefore subject to change.

***

#### `emotes`
Gives access to BetterDiscord's internal emotes object and is therefore subject to change.

***

#### `screenWidth`
Yields the total active width of the application.

***

#### `screenHeight`
Yields the total active height of the application.

***

## Methods

#### `alert(title, content)`
Creates an shows an alert modal to the user. A preview of how it may look can be found [here](https://i.zackrauen.com/7qnnNC.png).

|Parameter|Type|Description|
|-|-|:-|
|`title`|string|The title to show on the modal.|
|`content`|string|Content to show in the modal (can be html string).|

***

#### `clearCSS(id)`
Removes a style added with [`injectCSS`](#injectcssid-css) below.

|Parameter|Type|Description|
|-|-|:-|
|`id`|string|ID of the node to remove.|

***

#### `deleteData(pluginName, key)`
Deletes some saved data for plugin `pluginName` with key `key`.

|Parameter|Type|Description|
|-|-|:-|
|`pluginName`|string|Which plugin this is being used for.|
|`key`|string|Key for which data should be deleted.|

***

#### `disableSetting([collection,] category, id)`
Disables a BetterDiscord setting by id.

|Parameter|Type|Description|
|-|-|:-|
|`collection`|string|Id for the setting. Default: `settings`|
|`category`|string|Id for the setting.|
|`id`|string|Id for the setting.|

***

#### `enableSetting([collection,] category, id)`
Enables a BetterDiscord setting by id.

|Parameter|Type|Description|
|-|-|:-|
|`collection`|string|Id for the setting. Default: `settings`|
|`category`|string|Id for the setting.|
|`id`|string|Id for the setting.|

***

#### `findModule(filter)`
Searches for an internal Discord webpack module based on `filter`.

|Parameter|Type|Description|
|-|-|:-|
|`filter`|function|A function to use to filter modules.|

**@Returns** `{any|null}` - the module found or null if none were found.

***

#### `findAllModules(filter)`
Searches for multiple internal Discord webpack module based on `filter`. It's the same as [`findModule`](#findmodulefilter) but will return all matches

|Parameter|Type|Description|
|-|-|:-|
|`filter`|function|A function to use to filter modules.|

**@Returns** `{Array<any>}` - the modules found or null if none were found.

***

#### `findModuleByProps(...props)`
Searches for an internal Discord webpack module that has every property passed.

|Parameter|Type|Description|
|-|-|:-|
|`props`|...string|A series of properties to check for.|

**@Returns** `{any|null}` - the module found or null if none were found.

***

#### `findModuleByPrototypes(...protos)`
Searches for an internal Discord webpack module that has every property passed on its prototype.

|Parameter|Type|Description|
|-|-|:-|
|`protos`|...string|A series of prototype properties to check for.|

**@Returns** `{any|null}` - the module found or null if none were found.

***

#### `findModuleByDisplayName(name)`
Searches for an internal Discord webpack module with a specific `displayName` value.

|Parameter|Type|Description|
|-|-|:-|
|`name`|string|The `displayName` to look for.|

**@Returns** `{any|null}` - the module found or null if none were found.

***

#### `getCore()`
Returns BetterDiscord's instance of the core module. Only use this if you know what you are doing.

**@Returns** `{Core}` - BD's instantiated core module.

***

#### `getData(pluginName, key)`
Alias for [loadData(pluginName, key)](#loaddatapluginname-key)

***

#### `getInternalInstance(node)`
Gets the internal react instance for a particular node.

|Parameter|Type|Description|
|-|-|:-|
|`node`|HTMLElement|jQuery|Node to find the react instance for.|

**@Returns** `{object|undefined}` - the instance if found or undefined otherwise.

***

#### `getPlugin(name)`
Gets the instance of another plugin with the name `name`.

|Parameter|Type|Description|
|-|-|:-|
|`name`|string|Name of the plugin to retreive.|

**@Returns** `{object|null}` - the plugin if found or null otherwise.

***

#### `injectCSS(id, css)`
Adds a block of css to the current document's `head`.

|Parameter|Type|Description|
|-|-|:-|
|`id`|string|Identifier for the node to be added. Can be used later with [`clearCSS`](#clearcssid) from above.|
|`css`|string|String of css to be added.|

**@Returns** `{object|null}` - the plugin if found or null otherwise.

***

#### `linkJS(id, url)`
Links some remote JavaScript to be added to the page. Useful for libraries like `Sortable.js`.

|Parameter|Type|Description|
|-|-|:-|
|`id`|string|Identifier for the node to be added. Can be used later with [`unlinkJS`](#unlinkjsid) below.|
|`url`|string|URL of the js.|

***

#### `loadData(pluginName, key)`
Gets some saved data for plugin `pluginName` with key `key`. Data can be saved with [`saveData`](#savedatapluginname-key-data).

|Parameter|Type|Description|
|-|-|:-|
|`pluginName`|string|Which plugin this is being used for.|
|`key`|string|Key for which data should be returned.|

**@Returns** `{any|null}` - The information that was saved previously, or null otherwise.

***


#### `monkeyPatch(module, methodName, options)`
This function monkey-patches a method on an object. The patching callback may be run before, after or instead of target method.
 - Be careful when monkey-patching. Think not only about original functionality of target method and your changes, but also about developers of other plugins, who may also patch this method before or after you. Try to change target method behaviour as little as possible, and avoid changing method signatures.
 - Display name of patched method is changed, so you can see if a function has been patched (and how many times) while debugging or in the stack trace. Also, patched methods have property `__monkeyPatched` set to `true`, in case you want to check something programmatically.

|Parameter|Type|Description|
|-|-|:-|
|`module`|object|Object to be patched. You can can also pass class prototypes to patch all class instances.|
|`methodName`|string|The name of the target message to be patched.|
|`options`|object|Options object. You should provide at least one of `before`, `after` or `instead` parameters. Other parameters are optional.|
|`[options.once=false]`|boolean|Set to `true` if you want to automatically unpatch method after first call.|
|`[options.silent=false]`|boolean|Set to `true` if you want to suppress log messages about patching and unpatching. Useful to avoid clogging the console in case of frequent conditional patching/unpatching, for example from another monkeyPatch callback.|
|`[options.displayName]`|string|You can provide meaningful name for class/object provided in `what` param for logging purposes. By default, this function will try to determine name automatically.|
|`options.before`|[PatchFunction](#callback-patchfunction)|Callback that will be called before original target method call. You can modify arguments here, so it will be passed to original method. Can be combined with `after`.|
|`options.after`|[PatchFunction](#callback-patchfunction)|Callback that will be called after original target method call. You can modify return value here, so it will be passed to external code which calls target method. Can be combined with `before`.|
|`options.instead`|[PatchFunction](#callback-patchfunction)|Callback that will be called instead of original target method call. You can get access to original method using `originalMethod` parameter if you want to call it, but you do not have to. Can't be combined with `before` and `after`.|

**@Returns** [`{CancelPatch}`](#callback-patchfunction) - A cancel function which allows you to undo the patch.

***

#### `onRemoved(node, callback)`
Adds a listener for when the node is removed from the document body.

|Parameter|Type|Description|
|-|-|:-|
|`node`|HTMLElement|Node to wait for.|
|`callback`|function|Function to be performed on event.|

***

#### `saveData(pluginName, key, data)`
Saved some `data` for plugin `pluginName` under `key` key. Gets saved in the plugins folder under `pluginName.config.json`.Saved data can be accessed with [`loadData`](#loaddatapluginname-key).

|Parameter|Type|Description|
|-|-|:-|
|`pluginName`|string|Which plugin this is being used for.|
|`key`|string|Key for the data should be saved under.|
|`data`|any|Data to save.|

***

#### `setData(pluginName, key, data)`
Alias for [saveData(pluginName, key, data)](#savedatapluginname-key-data)

***

#### `showConfirmationModal(title, content, options = {})`
Shows a generic but very customizable confirmation modal with optional confirm and cancel callbacks.

|Parameter|Type|Description|
|-|-|:-|
|`title`|string|Title of the modal.|
|`children`|string \| ReactElement \| Array<string\|ReactElement>|A single or mixed array of react elements and strings. Everything is wrapped in Discord's `TextElement` component so strings will show and render properly.|
|`[options]`|object|Options to modify the modal.|
|`[options.danger=false]`|boolean|Whether the main button should be red or not.|
|`[options.confirmText=Okay]`|string|Text for the confirmation/submit button.|
|`[options.cancelText=Cancel]`|string|Text for the cancel button.|
|`[options.onConfirm=NOOP]`|function|Callback to occur when clicking the submit button.|
|`[options.onCancel=NOOP]`|function|Callback to occur when clicking the cancel button.|

**Example**
```js
BdApi.showConfirmationModal("Test", 
    [
        "This is not a link. ",
        BdApi.React.createElement("a", {href: "https://google.com", target: "_blank"}, "This is a link."), 
        " This is not."
    ],
    {
        danger: true,
        confirmText: "Oh No",
        cancelText: "Go Back"
    }
);
```
In the snippet above we can see that the `children` parameter has a mix of strings and React Elements. This should still result in them being in the same level of the DOM and rendering properly.

In the `options` parameter, `danger` is set to `true` so the main button should be red. `confirmText` and `cancelText` so the buttons should look accordingly.

The resulting modal can be seen in [this image](https://i.imgur.com/4EtKP4M.png).

***

#### `showToast(content, options = {})`
Shows a simple toast message similar to on Android. An example of the `success` toast can be seen [here](https://i.zackrauen.com/zIagVa.png).

|Parameter|Type|Description|
|-|-|:-|
|`content`|string|Content to show inside the toast.|
|`[options]`|object|Options for the toast.|
|`[options.type=""]`|string|Changes the type of the toast stylistically and semantically. Choices: "", "info", "success", "danger"/"error", "warning"/"warn". Default: ""|
|`[options.icon=true]`|boolean|Determines whether the icon should show corresponding to the type. A toast without type will always have no icon. Default: true|
|`[options.timeout=3000]`|number|Adjusts the time (in ms) the toast should be shown for before disappearing automatically. Default: 3000|

***

#### `suppressErrors(method, message)`
Wraps a function in a try catch block.

|Parameter|Type|Description|
|-|-|:-|
|`method`|function|Function to wrap.|
|`[message]`|string|Additional info for any errors.|

**@Returns** `{function}` - The wrapped version of the original function.

***

#### `testJSON(data)`
Determines if the input is valid and parseable JSON.

|Parameter|Type|Description|
|-|-|:-|
|`data`|string|Data to test.|

**@Returns** `{boolean}` - True if the data is valid, false otherwise.

***

#### `toggleSetting(id)`
Toggles a BetterDiscord setting by id.

|Parameter|Type|Description|
|-|-|:-|
|`id`|string|Id for the setting.|

***

#### `unlinkJS(id)`
Removes some previously linked JS by [`linkJS`](#linkjsid-url).

|Parameter|Type|Description|
|-|-|:-|
|`id`|string|ID of the node to remove.|

***

# AddonAPI

The following functions are available as a part of each `AddonAPI` object from `BdApi`.

## Properties

#### `folder`
String representing the resolved location of the user's addon folder.

## Methods

#### `isEnabled(name)`
Checks if the given addon is currently enabled.

|Parameter|Type|Description|
|-|-|:-|
|`name`|string|The name/identifier of the addon.|

**@Returns** `{Boolean}` - indicates if the addon is enabled.

***

#### `enable(name)`
Enables the given addon.

|Parameter|Type|Description|
|-|-|:-|
|`name`|string|The name/identifier of the addon.|

***

#### `disable(name)`
Disables the given addon.

|Parameter|Type|Description|
|-|-|:-|
|`name`|string|The name/identifier of the addon.|

***

#### `toggle(name)`
Toggle the enablement the given addon.

|Parameter|Type|Description|
|-|-|:-|
|`name`|string|The name/identifier of the addon.|

***

#### `get(name)`
Gets the "instance" of the given addon.

|Parameter|Type|Description|
|-|-|:-|
|`name`|string|The name/identifier of the addon.|

**@Returns** `{Object}` - For plugins, this is the plugin instance, for themes this is the meta + css.

***

#### `getAll()`
Gets all the "instances" of addon type.

|Parameter|Type|Description|
|-|-|:-|

**@Returns** `{Array<Object>}` - An array matching the output of [get](#getname-1).

***

## Custom Types

#### Callback: CancelPatch
Function with no arguments and no return value that may be called to revert changes made by [`monkeyPatch`](#monkeypatchmodule-methodname-options) method, restoring (unpatching) original method.

***

#### Callback: PatchFunction
A callback that modifies method logic. This callback is called on each call of the original method and is provided all data about original call. Any of the data can be modified if necessary, but do so wisely.

|Parameter|Type|Description|
|-|-|:-|
|`data`|[PatchData](#interface-patchdata)|Data object with information about current call and original method that you may need in your patching callback.|

**@Returns** {*} Makes sense only when used as `instead` parameter in [`monkeyPatch`](#monkeypatchmodule-methodname-options). If something other than `undefined` is returned, the returned value replaces the value of `data.returnValue`. If used as `before` or `after` parameters, return value is ignored.

***

#### Interface: PatchData
A callback that modifies method logic. This callback is called on each call of the original method and is provided all data about original call. Any of the data can be modified if necessary, but do so wisely.

|Property|Type|Description|
|-|-|:-|
|`thisObject`|object|Original `this` value in current call of patched method.|
|`methodArguments`|Arguments|Original `arguments` object in current call of patched method. Please, never change function signatures, as it may cause a lot of problems in future.|
|`CancelPatch`|[CancelPatch](#callback-cancelpatch)|Function with no arguments and no return value that may be called to reverse patching of current method. Calling this function prevents running of this callback on further original method calls.|
|`originalMethod`|function|Reference to the original method that is patched. You can use it if you need some special usage. You should explicitly provide a value for `this` and any method arguments when you call this function.|
|`callOriginalMethod`|function|This is a shortcut for calling original method using `this` and `arguments` from original call.|
|`returnValue`|*|This is a value returned from original function call. This property is available only in `after` callback or in `instead` callback after calling `callOriginalMethod` function.|

***

# Third-party libraries

Some plugin developers have written their own libraries for developing plugins:

Name                    | Source                | Documentation         | License
------------------------|-----------------------|-----------------------|------------
Lib Discord Internals   | https://github.com/samogot/betterdiscord-plugins/tree/master/v2/1Lib%20Discord%20Internals | | [MIT](https://github.com/samogot/betterdiscord-plugins/blob/master/LICENSE)
Zere's Plugin Library   | https://github.com/rauenzi/BDPluginLibrary | https://rauenzi.github.io/BDPluginLibrary/docs/ | [MIT](https://github.com/rauenzi/BDPluginLibrary/blob/master/LICENSE)

# Extra

## Developer Tools

Discord is an Electron app which is essentially Chromium, being as such you can access the Chrome developer tools with `Ctrl` + `Shift` + `i` on Windows or Linux and `Cmd` + `Opt` + `i` on macOS.