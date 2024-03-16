# Camera Script (camera-plus)
`+e` indicates a logarithmic variable (causes the zoom to be e ^ x).
## Booleans
* `ramCamLerp`: Turn this off if you're activating a camera tween.
* `ramHudLerp`: Turn this off if you're activating an HUD tween.
* `isMulti`: If the script uses "cam-set-multi" events naturally. Turn this off to make it use "cam-add-multi" events naturally.
* `singleTarget`: If the script uses the "classic" camera movement rather than a ["stacked" movement.](https://www.desmos.com/calculator/6mndftxhtm)
* `bfCamMove`: Remember when the camera jiggles with the notes? Activate them here.
* `dadCamMove`: Same as above.
* `fixCam`: If the camera is stuck on `fixCamPoint`.
## Numbers
* `camBop`: How much more times the camera zooms in on a natural bop. (Default is 1.03x)
* `hudBop`: Same thing with the HUD. (Default is 1.07x)
* `bopspeed`: How many beats have to pass for a "natural" bop. (Default is 4)
* `bopoffset`: How much longer it has to wait, in beats, to do a "natural" bop. Positive # = later bop time. (Default is 0)
* `bfZ`: How much the camera zooms in for BF's turn. (Default for all 3 is usually set to `defaultCamZoom`)
* `gfZ`: Same thing with GF.
* `dadZ`: Same thing with the opponent.
* `bfMoveness`: How much the camera changes away from the "origin" in pixels.
* `dadMoveness`: Same as above, but is different if the camera varies in size.
* `camTarget`: Multiplication factor for `bfZ`, `gfZ`, etc...
* `hudTarget`: Like `bfZ`, `gfZ`, and `dadZ`, but with the HUD.
## Point values (has `.x` + `.y`)
`+HC` indicates that the point's...
- `.x` value is its 'camera value'
- `.y` value is its 'hud value'
* `zoomtime` `+HC`: The 'half life' of the zooming in seconds.
* `fakeTarget`: Behaves like `camFollow` if `singleTarget` is true. Otherwise, `fakeTarget` behaves like `fakeScroll` to [stack exponential easing](https://www.desmos.com/calculator/6mndftxhtm).
* `fakeScroll`: Replacement for `camGame.scroll`. It follows `fakeTarget` instead of `camFollow`, but it doesn't really matter if `singleTarget` is true.
* `ramCam` `+e`: Current exponent used on the camera. The X value is an "imitator base" for `cam-multi` events. They actually use the Y value.
* `ramHud` `+e`: Same thing with the HUD. The X and Y values are treated the same, but only Y will bop off of X's values.
* `fixCamPoint`: If the camera was fixed on a point, it would go here.
# Main Zera Script
## Hud Ordering
### `hudOrder`...
* ...`1`: Right at the back of the UI.
* ...`2`: In front of the arrows and the notes.
* ...`3`: Right behind the main UI, like the healthbar.
* ...`4`: Right in front of the main UI.
* ...`5`: Right in front of it all (order is set to 2 ^ 20 - 1).