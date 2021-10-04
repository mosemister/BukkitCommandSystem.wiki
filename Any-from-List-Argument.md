```java
CommandArgument<T> anyArgument = new AnyArgument<T>(id, (tValue -> tValue), ((tValues, sValue) -> sValue), (T)"Hello", (T)"World");
CommandArgument<T> enumArgument = new EnumArgument<T>(id, Enum.class);
CommandArgument<Plugin> pluginArgument = new PluginArgument(id);
CommandArgument<Player> playerArgument = new PlayerArgument(id);
CommandArgument<OfflinePlayer> userArgument = new OfflinePlayerArgument(id);
CommandArgument<EntityType> entityTypeArgument = new EntityTypeArgument(id);
CommandArgument<Material> materialArgument = new MaterialArgument(id);
CommandArgument<Tag<Material>> tagArgument = new TagArgument(id);
```

## Any Argument

```java
new AnyArgument<T>(/*String*/id, /*Function<T, String>*/value -> value, /*BiFunction<Collection<T>, String, T>*/((values, stringForm) -> stringForm), /*T...*/ "Hello", "World");
new AnyArgument<T>(/*String*/id, /*Collection<T>*/ 1, 1.2);
```

This argument will pass if any of the arguments provided in the list is matched. 

It can be a little jaring on the complexity of the arguments required to construct the argument and thats why there are dedicated classes for type below. But let me attempt to explain it. 

### Id Argument
This one is the same as every other argument, just the id of the CommandArgument

### ToString
The second argument (toString) allows you to convert the object to a String. This maybe just calling Object#toString() however sometimes classes use other means to convert to string, this allows you to use the none toString methods instead. 

### FromString
The third argument (FromString) is designed to convert the string back to the object type. It is a BiFunction meaning you get supplied to values and you need to return 1 value, in this case the first value is the list of values allowed, with the second being the string value your converted in the toString. The returning value is the value from the list of values that the string matched. 

### From

The fouth argument (from) is the list of possible arguments it can be.

## Enum Argument

The Enum argument is like the Any Argument, however designed specificly for Enums. 

## Plugin Argument

Any plugin enabled when the command is run

## Player Argument

Any online player when the command is run

## User Argument

Any online/offline player within the servers cache

## EntityType Argument

Any entity type argument (this removes the Unknown and Player options)

## Material Argument

```java
new MaterialArgument(/*String*/id);
new MaterialArgument(/*String*/id, /*Predicate<Material>*/Material::isItem);
```

This provides all the IDs of the materials to the user, this can be filtered with a second argument (designed for filtering just the blocks or just the items)

## Tag Argument

In the original system, this was known as BlockGroup Argument. This gives a Tag based upon its name

