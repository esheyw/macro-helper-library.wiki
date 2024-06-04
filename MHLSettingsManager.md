## Overview

This class is designed to facilitate the registration, retrieval, caching, and prettifying of settings for a given module. It implements several extensions to the setting registration data, detailed below.

## Initialization

The entry point of a module using this class should look something like this (For the examples on this page we'll be making `A Settings Test Module`):

<details open><summary>Example <code>init.mjs</code></summary>

```js
import { SETTINGS } from "./settings.mjs";
export const MODULE_ID = "setting-test-mod";
export const MODULE = () => game.modules.get(MODULE_ID);
export const SM = () => MODULE().settingsManager;
export const MHL = () => game.modules.get("macro-helper-library").api;

//delay _registering_ settings til translations are initialized to allow for localized errors
Hooks.once("i18nInit", () => {
  const MHLSettingsManager = MHL().util.MHLSettingsManager;
  const smOptions = {
    // this module doesnt' actually change any of the defaults
  };
  MODULE().settingsManager = new MHLSettingsManager(MODULE_ID);
  SM().registerSettings(SETTINGS);
});
```

</details>

where `SETTINGS` is an Object or Map (keys: setting IDs, values: setting data), or an Array (of setting data objects, each with an `id` key).

<details><summary>Example <code>settings.mjs</code></summary>

<table>
  <thead>
    <tr>
      <th>Object</th>
      <th>Map</th>
      <th>Array</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```js
export const SETTINGS = {
  "test-setting": {
    type: String,
    config: true,
    scope: "world",
    default: true,
    name: "Test Setting",
    hint: "A simple test for the settings manager.",
  },
  //etc
};
```

  </td>
  <td>

```js
export const SETTINGS = new Map([
  [
    "test-setting",
    {
      type: String,
      config: true,
      scope: "world",
      default: true,
      name: "Test Setting",
      hint: "A simple test for the settings manager.",
    },
  ],
  //etc
]);
```

  </td>
  <td>

```js
export const SETTINGS = [
  {
    key: "test-setting",
    type: String,
    config: true,
    scope: "world",
    default: true,
    name: "Test Setting",
    hint: "A simple test for the settings manager.",
  },
  //etc
];
```

</td>
    </tr>
  </tbody>
</table>

</details>

If for whatever reason you don't want to register your settings immediately, you can pass something falsey as the 2nd parameter at construction, and call `MODULE().settingsManager.registerSettings(SETTINGS)` at any time, or `...registerSetting(key, data)` for singles.

The available options settable in the 3rd parameter are observable in the class's `defaultOptions`:

```js
get defaultOptions() {
  const prefix = sluggify(this.#module.title, { camel: "bactrian" });
  return {
    // process settings with button data into clickable buttons instead of their regular type
    actionButtons: true,
    // localization key section placed between setting name and choice value when inferring choice localization
    choiceInfix: "Choice",
    // whether groups should be just a header between sections (false) or allow collapsing groups on header click by modifying the html more deeply (true, default)
    collapsableGroups: true,
    // add color picker elements to settings whose default value is a hex color code
    colorPickers: true,
    // css class toggled on reset buttons when the setting in question is already its default value, if null uses module setting
    disabledClass: null,
    // true/false enables/disables built-in enrichers, or pass your own as an entries array (adds to built-ins)
    enrichHints: true,
    // localization key suffix appended to the settingPrefix for group names
    groupInfix: "Group",
    // handle setting grouping. if true, uses insertion order, use an array to specify an order, or "a" for alphabetical
    groups: true,
    // prefix for logged errors/warnings
    modPrefix: prefix.replace(/[a-z]/g, ""),
    // add  reset-to-default buttons on each setting and for the whole module in its header
    resetButtons: true,
    //String to start inferred localization keys with
    settingPrefix: prefix + ".Setting",
    // handle sorting of settings. "a" for alphabetical on name, or a custom compare function.
    sort: null,
    // process settings with visibility data, only showing them in the settings window conditionally on the value of another setting
    visibility: true,
  };
}
```

If no object is passed, these values are used. In the example case of **Macro Creation Tweaks**:

- `prefix` would be `MacroCreationTweaks` (bactrian-camel sluggify of "Macro Creation Tweaks")
- `modPrefix` would be `MCT`; errors and warnings will be prefixed by this to distinguish your errors from other modules using this class.
- `settingPrefix` would be `MacroCreationTweaks.Setting`, used for [localization inference](#localization-inference)

### Setting Menus

Setting menu registration is supported either with the `menu: true` key in setting data, or will be inferred if a setting's type is `instanceof FormApplication`.

## Data Extensions

The following are additions to the standard setting data keys MHLSettingsManager accepts and handles:

### Localization Inference

If any of:

- `name`
- `hint`
- The value of any key under `choices` (if choices is a plain object; functions or arrays are ignored)
- the `label` key if registering a menu, or if found in [button data](#buttons)

Are exactly `null`, a localization key will be inferred by combining the `prefix` option noted above, the ID of the setting in BactrianCamelCase, followed by the key in question (`Label`, `Name`, etc), except for choices, which become `[prefix][settingID][infix][choiceKey]`. Continuing with the example of Macro Creation Tweaks, the setting data would look like this after processing:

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
![A gif showing a button that looks like a settings menu producing a notification](https://i.imgur.com/wF0wBJg.gif)

### Conditional Setting Visibility

If enabled in options, any setting with a `visibility` key in its data will have its visibility in the settings window
