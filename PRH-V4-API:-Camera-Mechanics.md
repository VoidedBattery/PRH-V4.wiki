Path: `MOD/scripts/camera-plus.lua`
# Additional JSON
In the stage's .json file, you can add, in the same `{}` as `"opponent": [...]` and `"camera_speed": ...`, `playerZoom` and `opponentZoom`. They set `dadZ` and `bfZ` by default with the stages so you don't have to.
# Broadcasts
* `onCamZoomCreate()` - Triggers upon making the variables, but not yet setting them.
* `onCamZoomCreatePost()` - Triggers after making the variables.
* `preCamCalc()` - Triggers before doing the main calculations surrounding environmental variables like `camFollow.`
* `preCamFix()` - Triggers before setting the real scroll to whatever the fake scroll is, and before setting the zoom values.
* `onCamFix()` - Triggers after setting the real scroll, and after setting your zoom values.
# Dockers
No dockers are available for this script.