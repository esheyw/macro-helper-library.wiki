# Macros
Macros are accessed via `<api>.macros.` Any macros designed for a specific system should have gating in place to disallow their use elsewhere.

## PF2e-Specific Macros
### Fascinating Performance 
```js
async fascinatingPerformance()
```  
Requires one token selected, and at least one target. Has handling for target limits depending on Performance rank, and will ignore any targets with an effect that contains both "Immun" and "Fascinating Performance" in its name, case-**in**sensitive. TODO: Build immunity effect, apply as appropriate (existing behaviour is a holdover from standalone macro)

### Lashing Currents 
```js
async lashingCurrents()
```  
Implements the Relic Gift of the same name. Prompts the user to select a weapon, and adds a Strike RE and attendant WeaponPotency, Striking, and AdjustStrike rules to mirror the weapon's property runes. Run again on the same actor to remove the rules. Does not prevent you from using the weapon's base strike while active; No practical way to do that without being more destructive.

### Recover Old Lashing Currents 
```js
async recoverOldLashingCurrents()
```  
For recovering weapons hidden in flags by the old Lashing Currents macro originally shipped with the PF2e Relics module.

### Drop Held Torch 
***Requires Item Piles***

```js
async dropHeldTorch()
```  
Requires one token only selected, and a currently held torch. Creates an Item Pile containing the torch, removing it from the actor. If the torch was lit, apply that light to the resulting pile token. Significant generalization and improvements planned.

### Update Initiative Statistics
```js
async updateInitiativeStatistics()
```  
Provides a dialog to quickly set which statistic the actors of any/all selected tokens use for initiative.
![](https://i.imgur.com/8j80cOL.png)  
(styling not final)