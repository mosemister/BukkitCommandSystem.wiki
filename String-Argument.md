```java
CommandArgument<String> basicString = new StringArgument(id);
CommandArgument<String> definedString = new StringBetweenArgument(id, '"');
CommandArgument<String> formattedString = new StringCodeArgument(basicString);
CommandArgument<String> remainingString = new StringRemainingArgument(id); //requires 1.1.1
```

## StringArgument

The string argument is a simple argument that gets a single argument in string format. 

No formatting is done on the argument, it is exactly as the user provided. 

## StringBetweenArgument

This gets the string between two characters. Typically the character would be '"'.
This argument should be used if you require a string argument with spaces and its not the last argument within the command. 

A example of this would be the following usage:

``/give <child> <lore> <material>``

``/give withLore "Hello World" minecraft:grass_block``

The resulting value would be ``Hello World`` (without quotes). 

## StringCodeArgument

```java
new StringCodeArgument(/*CommandArgument<String>*/basicString);
new StringCodeArgument(/*CommandArgument<String>*/basicString, /*ChatColor...*/ChatColor.RED, ChatColor.BLUE, ChatColor.GREEN);
new StringCodeArgument(/*CommandArgument<String>*/basicString, /*Collection<ChatColor>*/Arrays.asList(ChatColor.RED, ChatColor.BLUE, ChatColor.GREEN));
```

The StringCodeArgument is designed to take in a String and then format it with the provided colours

## StringRemainingArgument

This takes all remaining string arguments in the command as a single string

