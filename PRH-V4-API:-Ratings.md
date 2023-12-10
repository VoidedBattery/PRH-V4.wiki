Path: `MOD/scripts/ratings.lua`
# Additional JSON
This script reads a few JSON files to index different ratings. It also looks at the mod's "core file" for multiplayer statistics.
In `MOD/data/ratings.json`, you can see how the scoring is indexed, like how many points you get if you hit 65ms.
# Broadcasts
### onRatingSet(table:playerData)
Triggers after the script is ready for use.
* `playerData`: The table that will be storing all of the rating values.
### onSolariaCalaculated(int:playerID, table:oldTable, table:playerData)
Triggers after a calculation.
* `playerID`: Which player had received the change.
* `oldTable`: The table before the calculation.
* `playerData`: The table after the calculation.
### offerRatings(table:playerData, double:elapsed)
Provides the `playerData` file on every `onUpdate()`.
* `playerData`: Explained below
* `elasped`: taken from `onUpdate(elapsed)`.
# Dockers
### newAddScore(int:value)
Gives every player `value` points.
### newSetScore(int:value)
Sets every players' points to `value`.
### newSetRating(float:value)
Sets every player's "accuracy" to `value`.
### apocalypse(int:misus, int:hate, int:fakey)
Made specifically for the _Apocalypse_ song. Not recommended for use.
# `playerData`
playerData is an array of 1-4 tables that look like this:
```
{
    raw = {
        spoton = 0,
        epic = 0,
        nice = 0,
        meh = 0,
        bad = 0,
        bleh = 0
    },
    overall = {
        combo = 0,
        hit = 0,
        longs = 0,
        miss = 0,
        hasHit = false,
    },
    calculated = {
        score = 0,
        accuracy = 0,
        rateGrade = nil,
        comboStat = nil
    },
    frenzy = {
        actual = 0,
        displayed = 0,
        wait = 0
    },
    temp = {
        justHit = nil,
        longNote = false
    }
}
```