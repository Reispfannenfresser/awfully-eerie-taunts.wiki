# Important Global Variables

Name | Type/value | LifeCycle| Description
-|-|-|-
AET | table | - | Stores all important aet related variables.
AET.current_taunt | taunt | not nil when the player is taunting | Stores the taunt the client uses currently.
AET.current_taunt_ends_at | integer | bigger that CurTime() when the player is taunting | The time at which the current taunt will run out.

# Important Functions
Name | Parameters | Returns | Description
-|-|-|-
AET.Taunt | taunt | - | Makes the player taunt
AET.IsFavorite | taunt | bool | Check if the given taunt is favorited.
AET.AddToFavorites | taunt | - | Add the given taunt to favorites.
AET.RemoveFromFavorites | taunt | - | Removes the given taunt from favorites.

# Important Hooks
Name | Parameters | Description
-|-|-
"AET_Register_Extensions" | - | This hook should be used for registering extensions.

# Structures
## taunt
### Values
Name | Type | Description
-|-|-
id | integer | will be set automatically. Must not be overriden.
name | string | The name the extension manager displays. This should be unique as it is used for identification.
duration | integer | The duration of this taunt.

## extension
### Values
Name | Type | Description
-|-|-
name | string | The name the extension manager displays. This should be unique as it is used for identification.
is_enabled | bool | Set to true to automatically enable this extension when loaded.
id | integer | will be set automatically. Must not be overriden.

### Functions
Name | Parameters | Returns | Description
-|-|-|-
OnEnable | | | Called when the extension gets enabled.
OnDisable | | | Called when the extension gets disabled.
OnMenuOpened | | | Called when the taunt menu gets openend.
OnMenuClosed | | | Called when the taunt menu gets closed.
OnTauntAttempted | taunt | | Called whenever the client attemts to taunt. (even if the taunt fails)
OnTauntAddedToFavorites | taunt | | Called whenever the client adds a taunt to their favorites. The added taunt is given in the taunt parameter
OnTauntRemovedFromFavorites | taunt | | Called whenever the client removes a taunt from their favorites. The removed taunt is given in the taunt parameter
OnErrorInvalidPerms | taunt | | Called whenever the client tries to use a taunt, but is restricted by the server. The taunt the client attempted to use is given in the taunt parameter.
OnErrorInvalidID | taunt | | Called whenever the client tries to use a taunt that doesn't exist on the server. The taunt the client attempted to use is given in the taunt parameter.
OnErrorAlreadyTaunting | taunt | | Called whenever the client tries to taunt while already taunting. The taunt the client attempted to use is given in the taunt parameter.
OnSuccess | taunt | | Called whenever the client taunts successfully. The taunt the client uses is given in the taunt parameter.

# Examples
This is the basis for any extension
```lua
local extension = {}
-- this extension will be named Example
extension.name = "Example"
-- this extension will be enabled when loaded
extension.is_enabled = true

-- Use the "AET_Register_Extensions" hook to register your extensions
hook.Add("AET_Register_Extensions", "AET_Register_Example", function()
	AET.RegisterExtension(extension)
end)
```
Default extensions are located [here](https://github.com/Reispfannenfresser/awfully-eerie-taunts/tree/master/awfully_eerie_taunts/lua/aet/client/extensions)
