# Additional JSON
# Broadcasts
## Page Changes
### uiGoto(toLoad:String)
Triggers before it goes to a specific page in the _additional JSON_. By default, it goes to `main` upon startup.
* `toLoad`: The destination page the script is going to.
### uiGotoPost(toLoad:String)
Triggers similarly to the above, only _after_ going to the destination page.
* `toLoad`: The destination page the script has gone to.
## Events
### uiEvent(event:String)
An event that is triggered during the UI state.
* `event`: The event that is being triggered. Helps if you're keying different actions.
### uiEventPost(event:String)
Triggers after the event.
* `event`: The event that was triggered.
## Event-causing Specifics
May be unnecessary.
### uiKeyPressed(button:String, event:String)
An event triggered from a specific page when a specified key was pressed.
* `button`: The key that was pressed. [Click here to see the list of keys you can press.](https://api.haxeflixel.com/flixel/input/keyboard/FlxKeyList.html)
* `event`: The event that will trigger since the key was pressed.
### uiButtonClicked(button:String, key:String, event:String)
An event triggered when you click a button.
* `button`: The name of the sprite you clicked.
* `key`: What mouse key you used to click on it. It could either be `left`, `middle`, or `right`. 
* `event`: The event triggered after clicking the sprite.
### uiButtonSelected(button:String, event:String)
Triggers upon hovering above a sprite's hitbox. Helps communicate to the reader that the button is clickable.
* `button`: The name of the sprite the mouse hovered on.
* `event`: The event triggered after hovering on the sprite.
### uiButtonDeselected(button:String, event:String)
Does the above, but instead happens when you hover _off_ of the sprite's hitbox.
* `button`: The name of the sprite the mouse hovered off of.
* `event`: The event triggered after hovering off of the sprite.
# Dockers
You can use the above broadcasters as "dockers" if you want to trigger a UI event from an external LUA script.
* `recon`: it is only meant to be called from the `jsonreader` script.
# Event Terminology
Symbols you put before an event name. For example, the symbol `!` is used in `!main` to go to the main page. The `!` is mandatory, but the others are just recommended terminology to help you organize what events trigger what.
* `!`: Goes to a certain page
* `~`: Return to a song after opening up the UI
* `#`: When you hover on an element
* `$`: When you hover off of an element
* `%`: For transitioning events
* `&`: Causes specific actions on LUA scripts