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
**Variables:**
* `name` (String): The sprite tag of the object. The script will add the page name in front of it. (e.g. element "digi" in page "server" = `server-digi`)
* `image` (String): The image you're loading it from. It would be from the `images` directory, similarly to `makeLuaSprite()`.
* `position` []: A list with two items; the x and y placements of the sprite. (e.g. A sprite at position (23, 40) = `position: [23, 40]`)
* `selection` []: A list with four items. See the diagram below to see how it works.
* `selectedEvent` and `deselectedEvent` are both strings indicating the event to fire when you hover on and off of the clickable element.
* `leftEvent`, `middleEvent`, and `rightEvent` fire their own events depending on what mouse key you use to click on the element.
* EXAMPLE:  `
	{
		"name": ...,
		"image": ...,
		"position": [...],
		"selection": [...],
		"selectedEvent": ...,
		"deselectedEvent": ...,
		"leftEvent": ...,
		"middleEvent": ...,
		"rightEvent": ...
	}
`
![A diagram of how the "selection box" works. (Two coordinates, (a,b) and (c,d) are the top-left and bottom-right coordinates of the selection box respectively. The list is [a, b, c-a, d-b].)](https://ci3.googleusercontent.com/mail-img-att/AM67uIP3PUcmOssv5_vsoojhgk8ZUwU5_AWmIZmHvJFhIbMdZFav458ViotDUTVK1-2JOEqnpRwoEupOc-pGc4Q4ryDbC10MJ2wnx2utkjel_sDD4NQlT59L26cE0WeEbBYn3exxfQpBGTm1IgOnFb7etOrkd8l_dmllzqP6E9ofaElu73ZKlAVpQn5oe6wRMeYERntmPfG_DZ2q74jtXYsJiDD72VY721azdBr0ynbxYAFMU2X2lo3_koK8f_Nw5UZl6rzyOOMxW2d9ayMT8wTlmtbzRO9Q5GaLOIjkpqoZIxcQhATESax3PgociRpkS9wqlQEGY7hL22j2hlsWdsJ9QB3jaOQSHMiK7D9tTQ8d9r8AUxV-Bv2w_xZUQVCkF4f1bsYkKdZLoQUKgkMbpPUApv4jtVt70TrQO4U_pZmmT0BbE7OY4ncUXe8pLZfIE2PSVMyAd_ikNdJXrl6V2TPnSNiNmGstRKt8SJtD-ZKXEZ5izODYfxeUvLS7mnNtKiItG_OoQAG7xmrVr0sTgRHZ2Xu49FYZ8zmMOhQkuTxSKyFtqqXZaaiMrBB9j2VJQgn4ZzNM_aCog0IPbNAFkJjG20WM3qSqFX_X9XE7QRskH0ADUEfV_a-xMNC2e6iZM02Kja6HeDimHZwt8-EmA7exrCeqJnMmeFmEj1kEVubH2i70KCsYN17L_A_tI2xgqi_Ojgwo6akiizaStg962VV8KJWSapP5n05SVe1sqT85QK3DD5Cre-tTSysI-jcggpn-TXs80r5cgUNjurhRtJeMLGXezM_tN8qi5w-5oi3WDLbQd4JVGiGB0l1ch9mzNxPbFFS_VMaw8Buzr7Q0aYhBKA5NF6PYE0FPgFJ4GEo8o4b19n02G_ckbhc5TMkkzTJmrwDwky9-njSfBcR3_JdqJnDdR7lk91H34g9662ZLRkG1-zPHLJMYCX7hXEgN1zaJSQB9IO7bfhn-ckCtFs8l1VXAH1ZJH6y0QUHG7ewvK1ytT5rc8hO1Bav_KxblDaKlq3IcgHMzxv7QaFH_dEKkP4wDwqC1n9u2Pe9fzoD7P5aC7Z3NqtU_BCmV6GGZEXT3thmmmpVDJkgl0DPNFYqUcX1xj3dScdW3Z9u5a6Hy9Ig6LCpt19JfSRuRH7s5hZBW0xxKdp8lxTpCHuwVhPic4oT8ns70261KEWL21pO1RmORKCAMJDkbnJu2AC_QPnRE33Ntx3whnoFcnbnhoD51bNZThFbNsjisCK4=s0-l75-ft)
### Buttons
`buttons` are clickable objects.  
They are more user friendly to mouses, helping if you can't use WASD to navigate around.
### Cosmetics
`cosmetics` are display objects to help in decoration.  
They're like buttons, but without a "hitbox" to click on.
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