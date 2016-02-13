The main plugin class is the root of all classes. It is a singleton, so some people may believe that it can use the class type `object`, although unfortunately it can't, as the instance must be created by Bukkit. This means to get the instance of the plugin, we store it in a `companion object` so that we can access it "statically". There are still quite a few useful things that we can do with Kotlin even though we can't use the handy `object` type! Since we are able to make other classes the `object` type, registering things like a `CommandExecutor` or a `Listener` becomes *much* more simple to read. Also, the null-safety and string template features are very handy!

# What are Kotlin's Null-Safety Features?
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
`val s = "There are ${Bukkit.getMaxPlayers() - Bukkit.getOnlinePlayers().size} players online`  
Using this is extremely useful and looks much cleaner that doing a normal concatenation with the `+` operator in Java.

## Registering CommandExecutors and Listeners
Because `Listeners` and `CommandExecutors` are both singleton, we can classify them as an `object`. This means that all references to them are done through the class name and we don't need to create an instance of them ourselves. This means that we register them a little bit differently. We can register an echo command with  
`getCommand("echo").executor = EchoCmd`

### Code Example for reference
[PlayerData.kt](https://github.com/unon1100/KotlinPlugin/blob/master/src/main/java/com/deanveloper/kotlintest/KotlinPlugin.kt)

# Explanation
### The Object Class Type
I mentioned this a bit for registering a `CommandExecutor` or a `Listener`. Basically, an `object` is a singleton class. Because the class is singleton, it's basically the same thing as if the methods within the class were static (accessing a singleton's methods would look something like `Singleton.getInstance().blah()`, and in Kotlin with the `object` type, we can just do `Singleton.blah()`). Any reference to the class would be treated as if it were performing on an instance of the class, so `getCommand("echo").setExecutor(new EchoCommand());` can be translated to `getCommand("echo").executor = EchoCommand`

### Woah! You can directly edit the executor field?
Not quite. Any time that Kotlin sees methods that start with `get` or `set`, it automatically interprets fields for us to use. If we get the value of the field (ie `val id = player.uniqueId`) it calls `getUniqueId()` instead, and if we set a field (ie `player.walkSpeed = .1`) it calls `setWalkSpeed(.1)` instead. If a "field" doesn't have a `set` method associated with it, you cannot set the field with the `=` operator.

## Summary
Kotlin makes the main plugin class a bit easier to use. Unfortunately, we cannot make it an `object` type, allowing us to access it's methods in a more static fashion, although there are still tons of things that Kotlin offers that make it much easier to use than plain old Java.