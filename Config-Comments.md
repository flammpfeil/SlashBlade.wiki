Config means (please fix if incorrect)

## Client Side
### SneakForceLockOn
boolean, defaults to true, suspect it has something to do with not needing to use shift while using the swords

### UseRenderLivingEvent
boolean, defaults to true, no clue what this is

## Server Side
### FastLeavesDecay
boolean, defaults to false, setting to true makes leaves decay really fast. eliminates the need for fast leaf decay mods

### SafeDrop
boolean, defaults to true, allows swords to drop from mobs in addition to normal mob drop loot

### RankpointRange
integer, defaults to 100, decrement speed factor in range 50 to 500

### RankpointUpRateTaunt
integer, defaults to 150, percentage chance to cause taunt in range 1 to 200%

### RankpointUpRate
integer, defaults to 100, a percentage to earn rank by? in range 1 to 200%

### WhiffsRankDownRate
integer, defaults to 10, rankpoint change factor percentage 0% <= value <= 100% (0% = disable)

### DamageMultiplier
integer, defaults to 100, blade damage multiplier factor 0% <= value <= 1000% (default=100%, 0%=allways1damage)

### DamageLimit
integer, defaults to -1, blade damage limit -1:Limitless | 0 <= value <= XX (0=allways1damage)
***Note***: do blades appear to be over powered, it's probably this -1 setting, change it to a value above 0

### DamageAPMultiplier
integer, defaults to 100, ArmorPiercing damage multiplier factor 0% <= value <= 1000% (default=100%, 0%=allways1damage)
***Note***: are players emaciating your mobs, lower this

### DamageAPLimit
integer, defaults to-1, ArmorPiercing damage limit -1:Limitless | 0 <= value <= XX (0=allways1damage)
***Note***: -1 seems to indicate that a blade is going to feel godlike, try setting it up above 0

