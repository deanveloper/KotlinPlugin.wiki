# PlayerData
PlayerData classes are very common classes used in Bukkit Plugins. They are used to store information about each player, although this can be a very fragmented thing to set up, as things such as creating the `PlayerData` class needs to be done in a `PlayerJoinEvent` listener, which means creating another class. In Kotlin, with the ability of `companion objects`, we are able to do this in all one class!

## What are companion objects?
Companion Objects are basically the Java equivalent singleton object that is tied to a `class`, and it is used in Kotlin for static referencing. Although because it's still technically an `object` reference rather than a `static` reference, we can tie a `Listener` to it by having the `companion object` extend `Listener`.

## Code Example for reference
[PlayerData.kt](https://github.com/unon1100/KotlinPlugin/blob/master/src/main/java/com/deanveloper/kotlintest/PlayerData.kt)

## Explanation
### Companion Objects
Think of `companion objects` as a `static` reference. All members of a `companion object` is a `static` member of the class. In our `companion object`, we have a `private` `HashMap` named `data` that maps each player's `UUID` to their respective `PlayerData`. Next, we need a way to get the `PlayerData` that is tied to a `UUID`.  
[Companion objects tutorial](https://kotlinlang.org/docs/reference/object-declarations.html#companion-objects)

### Operator Functions
Next, we need a way to get a player's `UUID` from the `HashMap` without giving them access to the entire `HashMap`.  We add a `get` method to the `companion object` to do this, although we can even make it better than that. Kotlin also has a nice feature called `operator functions`. These allow us to use operators on our objects, in our case, we'll use what would normally be an Array Access operator (the square brackets). We do this by putting an `operator` tag on our `get` function. The line of code looks like `operator fun get(id: UUID?): PlayerData? = data[id]` (the HashMap also has an `operator function` that allows us to use square brackets). Now, we can do `PlayerData[id]` to get a `Player`'s `PlayerData` very easily and in a clean-looking way.  
(PS: You cannot set values externally by doing `PlayerData[id]=...` because we have not added a `set` method)  
[Operator functions tutorial](https://kotlinlang.org/docs/reference/operator-overloading.html)

### Inheritance with Companion Objects
Now that we have a way to get the `PlayerData`, we need to populate the `data` `HashMap`. Because a `companion object` is technically an `object` and is not _actually_ static, we can have it `implement` the `Listener` class, so the `companion object` declaration line should now look like `companion object: Listener {`. Now, we can add functions to the `companion object` that can be used as `EventHandler`s. We add methods to handle `PlayerJoinEvent` and `PlayerQuitEvent` that simply add and remove `PlayerData` objects what a player joins or leaves.

## Summary
Kotlin makes `PlayerData` classes much cleaner. We can put the `Listener` that assigns `UUID`s to `PlayerData` can be put within our class. We can use `operator functions` to get a player's `PlayerData` in the cleanest way possible.