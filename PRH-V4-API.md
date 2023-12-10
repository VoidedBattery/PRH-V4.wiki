Multiple scripts interact with each other hand-in-hand. You should know how they interact with each other if you want to harness their power.
# Types of interactions
When LUA scripts in PRH interact, they do this in at least one of three ways:
## Broadcaster
_Broadcasters_ generally come from global scripts, calling `callOnLuas()` to reach every running script, activating their linked functions.
## Docker
_Dockers_ come from other scripts. They call `callScript()` to target a specific function on the global script.
## Reconnaissance Docker
_Reconnaissance Dockers_ come in the form of two dockers; one in the global and another elsewhere. It is a manual way to have a docker "return" a value.
When you install a recon docker on your script, it should have `function recon(item)` in order to function sucessfully.
# Global scripts
* `camera-plus` Artificial camera movement and bop
* `character-manager` Secondary characters on songs (+JSON)
* `custom-sings` Disables playing animations for certain notes. (+JSON)
* [`interactive-ui`](https://github.com/VoidedBattery/PRH-V4/wiki/PRH-V4-API:-Interactive-UI) Custom UI on songs (+JSON)
* [`json-reader`](https://github.com/VoidedBattery/PRH-V4/wiki/PRH-V4-API:-JSON-Reader) Reads a JSON file.
* [`ratings`](https://github.com/VoidedBattery/PRH-V4/wiki/PRH-V4-API:-Ratings) Custom ratings system
* See the variables [here.](https://github.com/VoidedBattery/PRH-V4/wiki/PRH-V4-API:-Game-Variables)