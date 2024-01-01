Path: `MOD/scripts/parallax`  
A "zscroll" will also apply to sprites, causing a camera zoom's effect to change when it is applied to an object.  
The object will be cloned as a "separate" object that will constantly be resized and repositioned to negate the camera zoom if needed.
# Broadcasts
This script has no available broadcasts.
# Dockers
### addObject(obj, z, file)
Gives an object a new zScroll by cloning it. The tag is cloned too; an object with tag `coin` will become `coin_` instead.
If a `setProperty` doesn't work with `coin`, like with `setBlendMode`, then use it on `coin_` instead.
* `obj`: The tag of the object you want to apply a zoom parallax to.
* `z`: How much you want the script to amplify the parallax to the object.
* `file`: The name of the image file, relative to the `MOD/images` folder.
### changeObject(obj, z)
Changes a given object's zScroll. It will warn you if there isn't a detected object available.
* `obj`: The tag of the original object.
* `z`: The value of the new amplification factor.