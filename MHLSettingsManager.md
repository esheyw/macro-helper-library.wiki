## Overview
This class is designed to facilitate the registration, retrieval, caching, and prettifying of settings for a given module. It implements several extensions to the setting registration data, detailed below.

## Initialization
The entry point of a module using this class should look something like this:
```js
import { MODULE_ID } from "./constants.mjs";
import { SETTINGS } from "./settings.mjs";
export const MODULE = () => game.modules.get(MODULE_ID);
export const SM = () => MODULE().settingsManager;
export const MHL = () => game.modules.get('pf2e-macro-helper-library').api;

Hooks.once('setup', () => {
  const mod = MODULE();
  const MHLSettingsManager = MHL().classes.MHLSettingsManager;
  const settingsManagerOptions = {};
  mod.settingsManager = new MHLSettingsManager(MODULE_ID, SETTINGS, settingsManagerOptions);
});
```
where `SETTINGS` is a Map or Object (keys: setting IDs, values: setting data), or an Array (of setting data objects, each with an `id` key). This can't be done earlier than the `setup` hook in order to ensure the class is available. If for whatever reason you don't want to register your settings immediately, you can pass something falsey as the 2nd parameter at construction, and call `MODULE().settingsManager.registerSettings(SETTINGS)` at any time, or `...registerSetting(key, data)` for singles.

The available options settable in the 3rd parameter are observable in the class's `defaultOptions`:
```js
get defaultOptions() {
  return {
    buttons: true, // process settings with button data into clickable buttons instead of their regular type
    colorPickers: true, // add color picker elements to settings whose default value is a hex color code
    resetButtons: true, // add  reset-to-default buttons on each setting and for the whole module in its header
    visbility: true, // process settings with visibility data, only showing them in the settings window conditionally on the value of another setting
    prefix: sluggify(game.modules.get(this.#moduleID).title, { camel: "bactrian" }) + ".Setting", //String to start inferred localization keys with
    infix: "Choice", // localization key section placed between setting name and choice value when inferring choice localization 
    disabledResetClass: "disabled-transparent", // css class toggled on reset buttons when the setting in question is already its default value
  };
}
```
If no object is passed, these values are used. The `prefix` would, in the example case of Macro Creation Tweaks, take the ID `macro-creation-tweaks` and return `MacroCreationTweaks.Setting`

### Quirks
- Setting menus is supported by inferring that a given setting should be such if it both has a `label` key *and* the value of its `type` key inherits from `FormApplication`

## Data Extensions
The following are additions to the standard setting data keys MHLSettingsManager accepts and handles:
### Localization Inference

If any of `name`, `hint`, the value of any key under `choices`, or the `label` key if registering a menu, are exactly `null`, a localization key will be inferred by combining the `prefix` option noted above, the ID of the setting in BactrianCamelCase, followed by the key in question (`Label`, `Name`, etc), except for choices, which become `[prefix][settingID][infix][choiceKey]`. Continuing with the example of Macro Creation Tweaks, the setting data would look like this after processing: 

<table>
<tr>
<th>Before</th>
<th>After</th>
</tr>
<tr>
<td>

```js
"test-choices": {
  config: true,
  default: "abbot",
  type: String,
  scope: "world",
  name: null,
  hint: null,
  choices: {
    abbot: null,
    bernie: null,
    costello: null,
  },
},
```

</td>
<td>

```js
"test-choices": {
  config: true,
  default: "abbot",
  type: String,
  scope: "world",
  name: "MacroCreationTweaks.Setting.TestChoices.Name",
  hint: "MacroCreationTweaks.Setting.TestChoices.Hint",
  choices: {
    abbot: "MacroCreationTweaks.Setting.TestChoices.Choice.Abbot",
    bernie: "MacroCreationTweaks.Setting.TestChoices.Choice.Bernie",
    costello: "MacroCreationTweaks.Setting.TestChoices.Choice.Costello",
  },
},
```

</td>
</tr>
</table>

### Buttons
If enabled in options, an attempt will be made to replace the input of any setting with a `button` key in its data with a `<button>` with the provided `label` that runs the given `action` on click, with an optional `icon` key holding either a full FontAwesome `<i..></i>` or just the classes for such (if a style is not provided, `fa-regular` will be applied).
```js
"test-replacer": {
  config: true,
  scope: "world",
  name: null,
  hint: null,
  button: {
    label: "hi there",
    icon: "fa-house",
    action: () => ui.notifications.info(`You're Home!`),
  },
},
```
The above setting data produces a button that looks and acts like this:   
![](https://i.imgur.com/wF0wBJg.gif)

### Conditional Setting Visibility
If enabled in options, any setting with a `visibility` key in its data will have its visibility in the settings window