# Commands
QUIPT provides a simple [`CommandExecutor`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/commands/CommandExecutor.html) class you can extend to help organize your commands.

## Creating a Command
To create a command, you can extend the [`CommandExecutor`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/commands/CommandExecutor.html) class and override the [`execute`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/commands/CommandExecutor.html#execute()) method. Below is an example of how to create a command.

```java
import me.quickscythe.quipt.commands.CommandExecutor;

public class ExampleCommand extends CommandExecutor {
    
    public ExampleCommand(JavaPlugin plugin) {
        //The String provided here is the base command name. In this example, the command would be /example
        super(plugin, "example");
    }

    @Override
    public LiteralCommandNode<CommandSourceStack> execute() {
        //Here we will just use the Paper API to build a simple command that shows the usage of the command
        String perm = "plugin.example.permission";
        //The "usage" message sent to the player if they have the correct permission,
        //is retrieved from MessageUtils, with the key "cmd.<command>.usage"
        literal(getName()).executes(context -> showUsage(context, perm)).build();
    }
}
```

## Registering a Command
Once you have a [`CommandExecutor`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/commands/CommandExecutor.html) class, you can build it up and register it with the [`CommandExecutor.Builder`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/commands/CommandExecutor.Builder.html) class. It's best practice to register commands in the `onEnable` method of your plugin. Below is an example of how to register a command.

```java
public class MyPlugin extends JavaPlugin {
    
    @Override
    public void onEnable() {
        new CommandExecutor.Builder(new ExampleCommand(this)).setDescription("Example Command.").setAliases("ex", "expl").register();
    }
}
``` 
> [!WARNING]
>  This uses the [LifecycleEventManager](https://jd.papermc.io/paper/1.21.4/io/papermc/paper/plugin/lifecycle/event/LifecycleEventManager.html) to register the command and will disable Bukkit's plugin reload functionality. This is a limitation with how the plugin reload system works in conjunction with the plugin bootstrapper system. The /reload command should never be used regardless. See the [Lifecycle Events](https://docs.papermc.io/paper/dev/lifecycle) page for more information.