Welcome to the BukkitCommandSystem wiki!

# arguments

- [Built-in Arguments](https://github.com/mosemister/BukkitCommandSystem/wiki/Built-In-arguments)
- custom arguments


# Writing a command

The Command system is designed for you to write child (sub) commands, however it can easily be treated as a whole command. 

When writing a command, you need to implement the class of [ArgumentCommand](https://mosemister.github.io/BukkitCommandSystem/org/mose/command/ArgumentCommand.html) which has 4 methods. If you are writing the command as a none child, then you only need to focus on two. 

```java
    public @NotNull List<CommandArgument<?>> getArguments();
    public @NotNull String getDescription(); //Just return "" if none child
    public @NotNull Optional<String> getPermissionNode(); //Just return Optional.empty() if none child
    public boolean run(CommandContext commandContext, String... args);
```

## GetArgument

The getArgument() method should return all known arguments for the command in the order that they should be accepted in the command. Take a look at arguments above for some built in arguments. 

When it comes to the implemention, the easiest method of handling this is to hold the argument as a field, then use ``Arrays.asList()`` with the field arguments supplied in. This makes it quick to look at what arguments are being used within this command, not only that but suppling them as fields means you can use the field arguments in the execution which makes it simplier to program. 

```java
public class InvSeeCommand implements ArgumentCommand {

    private final PlayerArgument playerArgument = new PlayerArgument("player");

    @Override
    public @NotNull List<CommandArgument<?>> getArguments() {
        return Arrays.asList(this.playerArgument);
    }

```

## Run

The run argument is the method that is called when all the arguments have a value and is ready to be executed. 

```java
    @Override
    public boolean run(CommandContext commandContext, String... args);
```

You can see you get two arguments with the run method, the first one is the CommandContext (which is everything the CommandSystem has worked out for you) and the second being the raw arguments that was entered. Typically you only use the CommandContext, however if you need the raw input outside of arguments, then you can also do so. 

So lets take a look at a implementation of run. 

```java
    @Override
    public boolean run(CommandContext commandContext, String... args) {
        if(!(commandContext.getSource() instanceof Player source)){
            return false;
        }
        @NotNull Player invSeePlayer = commandContext.getArgument(this, this.player);
        source.openInventory(invSeePlayer.getInventory());
        return true;
    }
```

Here you can see the first 3 lines prevent any none player command source from using this command. Then the 4th line gets the Player provided in the argument, note how we are using the field that we set when creating the getArguments() method. The ``commandContext.getArgument()`` takes two arguments, the first is the child command, so just provide ``this``. The second argument is the command argument to get, you can just provide the id of the argument in string form, however by providing the field, it means that your IDE will know exactly what the outcome should be.

## GetPermissionNode

The getPermissionNode is used to prevent the execution of this command if the permission does not pass on the sender, if you do not want to be bound by a permission then you can return ``Optional.empty`` which ignores the check. 

If however you require more options then just a permission node (say you want to disable the command to everyone but a player) then you can override a hidden method called ``hasPermission``. 

```java

    @Override
    public @NotNull Optional<String> getPermissionNode() {
        return Optional.of("cmd.invsee");
    }

    @Override
    public boolean hasPermission(CommandSender source) {
        if(!(source instanceof Player)){
            return false;
        }
        return ArgumentCommand.super.hasPermission(source);
    }
```

This states that only a player with the permission of "cmd.invsee" can run the command. No console, no command block, no rcon. 



# registering a command