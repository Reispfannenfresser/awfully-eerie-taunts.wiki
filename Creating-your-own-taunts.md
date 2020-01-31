Everything described here only works on the server side

# Important Functions
Name | Parameters | Returns | Description
-|-|-|-
TAUNT.RegisterTaunt | taunt | - | Registers the given taunt. Should only be called in the "TAUNT_RegisterTaunts" hook.

# Important Hooks
Name | Parameters | Description
-|-|-
"TAUNT_RegisterTaunts" | - | This hook should be used for registering taunts.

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
