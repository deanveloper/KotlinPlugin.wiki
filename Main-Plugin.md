# Main Plugin
The main plugin class is the root of all classes. It is a singleton, so some people may believe that it can use the class type `object`, although unfortunately it can't, as the instance must be created by Bukkit. This means to get the instance of the plugin, we store it in a `companion object` so that we can access it "statically". There are still quite a few useful things that we can do with Kotlin even though we can't use the handy `object` type! Since we are able to make other classes the `object` type, registering things like a `CommandExecutor` or a `Listener` becomes *much* more simple to read. Also, the null-safety and string template features are very handy!

## What are Kotlin's Null-Safety Features?
The simple code `x?.y` is an expression that basically translates to `if(x != null) return x.y; else return null;`. This can be chained to make our lives much easier. For instance, we can do  
`val list = config?.getStringList("test")?.getOrNull(index)`  
and this would be a 100% safe call that will never error as long as you count in for null safety. You can even make it more safe with the elvis operator (`?:`), which if the expression is null, it will return what's on the right. So to make that last example even more safe, we can do  
`val list = config?.getStringList("test")?.getOrNull(index) ?: ArrayList()`  
which means that if there is no string list `test` or if there is no value at `index`, it will return an empty `ArrayList` for us!  

## What is a String template?
Basically, strings can contain templates. Templates are pieces of code that are concatenated into a string with `$var`. Essentially, instead of  
`val s = "hi, " + name + "! How are you?"`  
we can do  
`val s = "hi, $name! How are you?`  
We can also put expressions into the strings, not just variables. We do that with `${exp}`. A good example would be like  
`val s = "There are ${Bukkit.getMaxPlayers() - Bukkit.getOnlinePlayers().size}`  
Using this is extremely useful and looks much cleaner that doing a normal concatenation with the `+` operator in Java.

## Registering CommandExecutors and Listeners
Because `Listeners` and `CommandExecutors` are both singleton, we can classify them as an `object`. This means that all references to them are done through the class name and we don't need to create an instance of them ourselves. This means that we register them a little bit differently. We can register an echo command with  
`getCommand("echo").executor = EchoCmd`  
(doing `.executor = EchoCmd` calls `.setExecutor(EchoCmd)`)

## Code Example for reference
[PlayerData.kt](https://github.com/unon1100/KotlinPlugin/blob/master/src/main/java/com/deanveloper/kotlintest/KotlinPlugin.kt)

# anything after this is just copy pasted from PlayerData as a template lol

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