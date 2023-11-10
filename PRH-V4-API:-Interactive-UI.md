Path: `MOD/scripts/interactive‐ui.lua`
# Additional JSON
The script runs if it finds `ui.json` in the song's data folder. (e.g. `MOD/data/vestigia/ui.json`)
### Main Bracket
The JSON file returns a `{} (array)` of _Pages_ that **must** include `"main": {...}`  
The script will load the `main` page first. (If you want it to load something else, use `toLoad()` to send it elsewhere.)  
Inside the initial `{}`, it would look like `"main": {...}, "editor": {...}, etc...`  
 All items of the main bracket must be a _Page_ involving `{}`s.
### Pages
Each page has three types of elements: `keys`, `buttons`, and `cosmetics` in the form of `[] (lists)`.  
An element type goes `[{...}, {...}, {...}]` with each `{...}` as its own element.
### Keys
`keys` help trigger an event when pressing a specific key.   
They can help with codes, shortcuts, etc...  
* This is unique and is a `{}` instead of a `[]`.
* The indexes, or the `"color":` in `"color": "green"`, mark the key that will be pressed. [(HAXE list of keys)](https://api.haxeflixel.com/flixel/input/keyboard/FlxKeyList.html)
* The values, or the `"green"` in `"color": "green"`, mark the event to trigger once said key was pressed.
### Buttons
`buttons` are clickable objects.  
They are more user friendly to mouses, helping if you can't use WASD to navigate around.
**Variables:**
* `name` (String): The sprite tag of the object. The script will add the page name in front of it. (e.g. element "digi" in page "server" = `server-digi`)
* `image` (String): The image you're loading it from. It would be from the `images` directory, similarly to `makeLuaSprite()`.
* `position` []: A list with two items; the x and y placements of the sprite. (e.g. A sprite at position (23, 40) = `position: [23, 40]`)
* `selection` []: A list with four items. See the diagram below to see how it works.
* `selectedEvent` and `deselectedEvent` are both strings indicating the event to fire when you hover on and off of the clickable element.
* `leftEvent`, `middleEvent`, and `rightEvent` fire their own events depending on what mouse key you use to click on the element.
* EXAMPLE:  
````
{
	"name": ...,`
	"image": ...,
	"position": [...],
	"selection": [...],
	"selectedEvent": ...,
	"deselectedEvent": ...,
	"leftEvent": ...,
	"middleEvent": ...,
	"rightEvent": ...
}
`````
![A diagram of how the "selection box" works. (Two coordinates, (a,b) and (c,d) are the top-left and bottom-right coordinates of the selection box respectively. The list is [a, b, c-a, d-b].)](https://ci3.googleusercontent.com/mail-img-att/AM67uINdvsYM36A_U-WNl7so7om4V4OrqtUUMrffzdiNQbLMZ5929K-798gVQTzSxf9sV8ZhFJL_tvLDaTZWtYlyyhdpWOnuYRtFMclGOnyTr-KjyaYF5PqYrPEcllkL89mV0KwpU4P8XLElW5ZcLcUOCsg0UKmOZmJGywtvB7GIwBevU4wuN4uVQpfNqalVmeVCSOqzRBh7ApkpzVN0hjWdOZus_zJVOPhTxXYlHvIzMronqfCVN4jWbEnQq5A-8ERlKBJMQy8o_wqNd1ZtZGpWVecFR_CQ4HWYWLKW1omwo_ylRF3OmC79YKJX4FwUi4hA3fB-zt7GSwQqD5d6Ia7qC30h18Phe_B5pqUt0Q4YqmP6vqPkv-SQOcOS7Qdii03dNi5y_r-jJcuwHQGGu8uQ-OuxUdenPcDh3TPgNZQmZWjKs2UVJn_rciEDafksz7Hg95yu4oJM3t81KOT12EorfJryFZ9NDrUKC3uded_01WqBD0BFlCXhQLE5vSAGpxr7tyrmhHEUh21U-jpMQuyIYSGk87nTpbV89LJaYI4kTiSDKSUMr_tGnxQrbuz-zkQ-9MNcr_2K1oTAoAM0LULL8O_-zErF7jY0wCYePy-hVWNXeyZQfozXpJKhloyOYMKun793ClIRbivqtSckZjtnoMx0Wu7SoFfXStxvws9_AlaLz81v7VbG7iCk0nygnn7REzLYBiyJV3uPvjioxouRQAWecY6GmNNUH3t4WucwL6KgknO7joyELHbwPKDYBmQVftFMOWu9L3qNvHD1s-vHeWo4nsRVGCQJ68BSlSpXrwpzKiO_gPzacBIrY6oXo9Fdj3niWXyA-iWyuxqSznRbEjsUbkRpnAWLFlVNPE5sKyNIHxoysvkH4P5l8vPJKJ7a0t1voo8WQGKExDpUfq_e3AtInt0aWkoV4rHWWGwl03qXQSlGwHzH0EMlwGQVmpr8vKEETFXkGA3wdJXee4pIOXnRrS7mCoY3wDjcIy1AaqjpOZ8AjVy33sHrTM-pnV3Wffq37P5B0xehu4wEDMXxQr5wlRdNa5LosHulGLM6MQSGwzeXkpVeOcC_Am3_s_tpQgQPFDdFs8vJZJHFVdELKJz1WZwcdtTxDUC_rI1qilarzx8ylMvbPmPH4iIQM0Galpcm26Kmjrv015YFI4_eDH6FcEokA6wk42O7UYt4iFRXq9BFH3nx_r9aEecnHp0IywS_NRYbGUpSW_QOwR3MwivlWEHqDuE4f60s9g=s0-l75-ft)
### Cosmetics
`cosmetics` are display objects to help in decoration.  
They're like buttons, but without a "hitbox" to click on. Because of this, some variables are kept with the same essence, while others are removed.
**Variables:**
* `name` (String): The sprite tag of the object. The script will add the page name in front of it.
* `image` (String): The image you're loading it from. It would be from the `images` directory.
* `position` []: A list with two items; the x and y placements of the sprite.
* EXAMPLE:  
````
{
	"name": ...,`
	"image": ...,
	"position": [...]
}
`````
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