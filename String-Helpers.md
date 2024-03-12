## localize
```js
localize(str, data = {}, { defaultEmpty = true } = {})
```  
A reimplementaion of `game.i18n.format()` with some extra handling: 
- Localization strings which contain curly braces that are *not* intended to be substitutions are supported via escaping the opening brace (`\{`)
- Substitutions that are not provided in `data` but exist in the localization string will default to an empty string (instead of `undefined`) if `defaultEmpty` is `true`
- If called before `i18nInit`, will return an error string (in English) containing a pasteable command to run once the world is loaded to re-attempt (almost always in the context of a thrown error)

## prependIndefiniteArticle
```js
prependIndefiniteArticle(string)
```  
Returns the provided string prepended with either 'a' or 'an' (lowercase), as appropriate. Localizable.

## sluggify
```js
sluggify(text, { camel = null } = {}) 
```
Transforms text (`This is Some (fine) Text!`) into slug case (`this-is-some-fine-text`), dropping special characters, if no camel provided. If camel is passed as `dromedary` the output will be `thisIsSomeFineText`, and if `bactrian`, `ThisIsSomeFineText`. If text is not a string, returns null. Borrowed completely from the PF2e system codebase.

## processFAIcon
```js
processFAIcon(text, { classesOnly = false } = {})
```
<span style="color: red">Potentially volatile API, subject to change</span>
Takes in a string, validates it as a FontAwesome icon, then returns it (slightly massaged) if valid. Accepts either full icon element strings (eg `<i class="fa-regular fa-reply-all"></i>`) or just the classes (eg `fa-solid fa-house`) as input, returns a full element string unless `classesOnly` is truthy, in which case it.

## validateFAIconClasses
```js
validateFAIconClasses(text)
```
<span style="color: red">Potentially volatile API, subject to change</span>
Used by `processFAIcon` above, takes in a string, validates it as a set of FontAwesome classes, returns it (possibly with elements transposed) if valid, or false if invalid.
