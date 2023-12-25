Path: `MOD/scripts/tools/jsonreader`
# Broadcasts
This script has no available broadcasts. It only calls functions on specific scripts when needed.
# Dockers
### readJsonFromString(scriptcalled, str)
* `scriptcalled`: The script calling/receiving the function.
* `str`: The string to interpret.
### readJsonFromFile(scriptcalled, file)
* `scriptcalled`: Name of the script to return the value to, relative to the MOD folder. (Mod directory not needed, but `scripts/...` is!)
* `file`: The path of the file to read, relative to the mods folder. (Must include mod directory in the name!)
### readjson(scriptcalled, name)
THIS IS DEPRECATED; use `readJsonFromFile()`
* `scriptcalled`: The path of the script (starting at the MOD folder, so you don't need to include that) to "return" the interpreted JSON file.
  * The script will call an available `recon(json)` docker on the script directory mentioned to create an artificial "return" function.
* `name`: The path of the file to read (starting at the mods folder, not the MOD folder, so you need to include the mod directory).
  * Don't forget to include the `.json` at the end!