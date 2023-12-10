Path: `MOD/scripts/tools/jsonreader`
# Broadcasts
This script has no available broadcasts. It only calls functions on specific scripts when needed.
# Dockers
### readjson(String:scriptcalled, String:name)
* `scriptcalled`: The path of the script (starting at the MOD folder, so you don't need to include that) to "return" the interpreted JSON file.
  * The script will call an available `recon(json)` docker on the script directory mentioned to create an artificial "return" function.
* `name`: The path of the file to read (starting at the mods folder, not the MOD folder, so you need to include the mod directory).
  * Don't forget to include the `.json` at the end!