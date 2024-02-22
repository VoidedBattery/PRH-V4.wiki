Path: `MOD/scripts/pre.lua`
# Broadcasts
### onCountdownStopped(task:Table)
Triggers when the manager has to stop the countdown for a cutscene.  
  
* `task` looks like this:
```
{
    type: "" --What type of cutscene is being triggered
    fields: {} --Various fields that help guide the manager (list)
    code: 0 --0 if it triggers anyway, 1 if it can only happen during Story Mode
}
```
# Dockers
### continueCode(code)
If a custom cutscene is taking place (type `misc`), it has a little code that can deactivate it.  
* `code`: The codeword that should deactivate the custom cutscene.