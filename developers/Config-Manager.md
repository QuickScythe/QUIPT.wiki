# Config Manager
The Config Manager is a utility class that allows you to easily manage the configuration files for QUIPT. The Config Manager allows you to load, save, and access configuration files with ease.

## Creating a Config Template
Config Templates are classes that represent the structure of a configuration file. Config Templates are annotated with [`@ConfigTemplate`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/config/ConfigTemplate.html) and [`@ConfigValue`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/config/ConfigValue.html) annotations, as well as extends the [`Config`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/config/Config.html) class. The [`@ConfigTemplate`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/config/ConfigTemplate.html) annotation specifies the name and extension of the configuration file, while the [`@ConfigValue`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/config/ConfigValue.html) annotation specifies a field that should be serialized to the configuration file. Below is an example of a Config Template.

> [!NOTE]
> While other extensions can be used, currently, the file contents will always be json. More formats may be supported in the future.

```java
@ConfigTemplate(name="config", ext="json")
public class DefaultConfig extends Config {
    
    @ConfigValue
    public String stringValue = "Hello, World!";
    
    @ConfigValue
    public int intValue = 42;
}
```

## Registering a Config
To register a configuration file, you can use the [`ConfigManager#registerConfig`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/config/ConfigManager.html#registerConfig(org.bukkit.plugin.java.JavaPlugin,java.lang.Class)) method. This method will create a new configuration file in the `plugins/<your_plugin>/` directory with the file name and extension specified in the [`@ConfigTemplate`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/config/ConfigTemplate.html) annotation. Below is an example of how to register a configuration file.


```java

public class MyPlugin extends JavaPlugin {
    
    @Override
    public void onEnable() {
        ConfigManager.registerConfig(this, DefaultConfig.class);
    }
}
```

## Using a Config
To access a configuration file, you can use the [`ConfigManager#getConfig`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/config/ConfigManager.html#getConfig(org.bukkit.plugin.java.JavaPlugin,java.lang.Class)) method. This method will return an instance of the specified configuration file. Below is an example of how to access a configuration file.

> [!TIP]
> When the file is loaded, the instance fields will be set to the values in the file.

> [!NOTE]
> When the file is saved, the values set to the instance will be saved to the file.

```java
public void doSomething(JavaPlugin plugin) {
    DefaultConfig config = ConfigManager.getConfig(plugin, DefaultConfig.class);
    config.stringValue = "Goodbye, World!";
    config.save();
}
```