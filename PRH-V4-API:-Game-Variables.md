# Camera Script (cam-zoom)
`+e` indicates a logarithmic variable (causes the zoom to be e ^ x).
## Booleans
* `ramCamLerp`
* `ramHudLerp`
* `isMulti`
* `singleTarget`
* `bfCamMove`: Remember when the camera jiggles with the notes? Activate them here.
* `dadCamMove`: Same as above.
## Numbers
* `camBop`
* `hudBop`
* `bopspeed`
* `bopoffset`
* `bfZ`
* `gfZ`
* `dadZ`
* `bfMoveness`: How much the camera changes away from the "origin" in pixels.
* `dadMoveness`: Same as above, but is different if the camera varies in size.
* `hudTarget`
## Point values (has `.x` + `.y`)
`+HC` indicates that the point's...
- `.x` value is its 'camera value'
- `.y` value is its 'hud value'
* `zoomtime` `+HC`: The 'half life' of the zooming in seconds.
* `fakeTarget`: Behaves like `camFollow` if `singleTarget` is true. Otherwise, `fakeTarget` behaves like `fakeScroll` to [stack exponential easing](https://www.desmos.com/calculator/6mndftxhtm).
* `fakeScroll`: Replacement for `camGame.scroll`. It follows `fakeTarget` instead of `camFollow`, but it doesn't really matter if `singleTarget` is true.
* `ramCam` `+e` `+HC`
* `ramHud` `+e` `+HC`