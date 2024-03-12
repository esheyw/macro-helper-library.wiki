These are mostly replacing one-liners, but I got tired of typing out all my error handling for this stuff every time.
## oneTokenOnly
```js
oneTokenOnly(fallback = true)
```  
Returns a single token placeable, or errors if more than one. If `fallback` is `true` (default), will attempt to find a token of the user's assigned character on the current scene if no others selected.
## anyTokens
```js
anyTokens(fallback = true)
```  
Returns an array of selected token placeables, erroring if none selected, unless `fallback` is `true`, as above.
## oneTargetOnly
```js
oneTargetOnly(useFirst = false, user = game.user)
```  
Returns a single token placeable, targeted by the specified user (defaulting to the user running the macro). Errors if user has no targets, or more than one target. Can override the latter behaviour with the `useFirst` parameter, which will suppress errors for >1 target and simply return the first target of the given user.
## anyTarget
```js
anyTargets(user = game.user)
```  

Returns an array of token placeables, targeted by the specified user, as above. Errors if no targets found.