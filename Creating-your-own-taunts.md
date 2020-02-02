Everything described here only works on the server side

# Important Functions
Name | Parameters | Returns | Description
-|-|-|-
AET.RegisterTaunt | taunt | - | Registers the given taunt. Should only be called in the "AET_RegisterTaunts" hook.

# Important Hooks
Name | Parameters | Description
-|-|-
"AET_RegisterTaunts" | - | This hook should be used for registering taunts.

# Structures
## taunt
### Values
Name | Type | Description
-|-|-
id | integer | will be set automatically. Must not be overriden.
name | string | The name the extension manager displays. This should be unique as it is used for identification.
duration | integer | The duration of this taunt.

### Functions
Name | Parameters | Returns | Description
-|-|-|-
CanTaunt | player | bool | Checks if the given player can use this taunt
Taunt | player | - | Called when the given player uses this taunt.
StopTaunt | player | - | Called when the given player is taunting and dies.

# Examples
- A very simple and documented example is located [here](https://github.com/Reispfannenfresser/awfully-eerie-taunts/tree/master/wiki/aet_taunt_example)
- An addon which automatically adds all .wav files inside a specified folder is located [here](https://github.com/Reispfannenfresser/awfully-eerie-taunts-ttt) (This is only meant to be used for the terrortown gamemode though)
