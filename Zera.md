Scripts often need the same thing... So why not extract them and store it all in one spot?  
  
This is where ZERA comes in. It's not an acronym. It's named after... uh... You don't need to know.  
  
ZERA provides many useful functions that helps simplify PRH's scripts and allows them to take up less space.  
  
It's like having the same entrée for every meal. You could just do it all at once... (don't)
# Classes in PRH
A "class" is a way to allow objects to behave much more simply. You can program little things like points, operations, or even Undertale sprites if you wanted to. Of course, this can be done with a few lines of real code, but if you needed to program something like this over and over again, you'll need this at future reference point. But you can't copy and paste it; you'll need to make revisions. So why not have it sit in one spot seen by every script? This is located in `scripts/zera`. The `zera.lua` file will allow you to import other little classes from there. Just use this line in your `onCreate()`:  
  
`loadstring(getTextFromFile(currentModDirectory .. "/scripts/zera/zera.lua"))();`  

Now you have a `Zera` class in your script! It can only come with functions, but they can do a lot. Better yet, you can access this power in ONE LINE!

The `Zera` class only has a few functions. Fortunately enough, since they are accessed locally, they rarely interact with other scripts. This results in the removal of _broadcasters_ and _dockers_ here. Blegh.
# Zera's Object
An individual class can create objects that can behave in cool ways.
  
Unfortunately, `Zera` has no object to create. If it did, you can create one with `local variable = Zera.new()` with its attached fields, if any.
# Main Actions
### cloneTable(myTable, result, copyMeta, cloneTier)
* Individual (This means that you say `cloneTable()` instead of `Zera.cloneTable()`. If it doesn't say this, then you must indicate the class first.)  
  
I have no clue what it does. The original function lies in one of *raltyro's* scripts...  
I DO KNOW however that it can "clone a table" because setting a variable to another table gets sticky.  
Like, changing a table's value for one variable changes it for the other. Like they're the EXACT SAME THING.  
This is similar to sticking two nametags on yourself. If you use the `cloneTable` function, which isn't called by `Zera.cloneTable()`, it will be like generating another "you" to take the other nametag.
### import(item)
* NOTE: If `item` is a `*`, it will import all of the scripts.  
  
It basically does that silly line above, `loadstring(getText...`, but with a script in `scripts/zera`.
###
# Object Actions
Like I said, objects created by classes can behave in cool ways. You'd most likely need a colon `:` to access them. Why?
Because the objects don't have fancy pockets to store their own functions. So they usually look up to their class to do the work.
It's like a car wash. The car can't do it by itself so it has to drive up to the washer. The washer then uses a function to wash the car, with the car as an input.
If the car puts itself in the function, then it can do that colon case. Here's an example:
```
bob.happy = function(who) 
    who.happiness = 2;
end

bob.happy(bob); --Same thing
bob:happy(); --Same thing
```
I call these _reflexive functions._
Unfortunately, `Zera` does not have any.
