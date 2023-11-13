# Camera Script (cam-zoom)
`+e` indicates a logarithmic variable (causes the zoom to be e ^ x).
## Booleans
* `ramCamLerp`
* `ramHudLerp`
* `isMulti`
* `singleTarget`
## Numbers
* `camBop`
* `hudBop`
* `bopspeed`
* `bopoffset`
* `bfZ`
* `gfZ`
* `dadZ`
* `hudTarget`
## Point values (has `.x` + `.y`)
`+HC` indicates that the point's...
- `.x` value is its 'camera value'
- `.y` value is its 'hud value'
* `zoomspeed` (Deprecated)
* `zoomtime`: The 'half life' of the zooming in seconds.
* `fakeTarget`: Behaves like `camFollow` if `singleTarget` is true. Otherwise, `fakeTarget` behaves like `fakeScroll` to [stack exponential easing](https://www.desmos.com/calculator/6mndftxhtm).
* `fakeScroll`: Replacement for `camGame.scroll`. It follows `fakeTarget` instead of `camFollow`, but it doesn't really matter if `singleTarget` is true.
* `ramCam`
* `ramHud`