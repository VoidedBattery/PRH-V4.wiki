The class name is `json.lua`.
# Object
No object is available.
# Object Actions
No object means no available actions.
# Main Actions
This class has four double-underscored `__foo()` functions that should not be used.
### fromString(str)
Returns a LUA table via a conversion when reading `str`, assuming that `str` is in JSON format.
### fromFile(file, ignoreAutoJSON)
Returns a LUA table after reading an assumed JSON file. Uses `getTextFromFile()`, which scans from the BIG mod folder.
* `file`: The file to read.
* `ignoreAutoJSON`: Set this to true if you're reading a file that does NOT have a `.json` extension.
### fromPRH(file, ignoreAutoJSON)
Same thing above, but with the mod directory prefix to save time.
### create(tabble)
Returns a string in JSON format from the given `tabble`.
### save(tabble, where)
Saves the JSON-formatted string in the file as indicated by `where` (no prefix included). Again, `tabble` is used for the operation.
### savePRH(tabble, where)
Same thing above, but with the current mod directory prefix.