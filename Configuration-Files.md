# Configuration File System
The configuration file system is designed to be used for general purpose YAML saving / loading.
***
# Implementation
To utilize the configuration system, create a class that extends [`net.peacefulcraft.templateus.config.Configuration`](https://github.com/peacefulcraft-network/Bukkit-Plugin-Template/blob/master/src/net/peacefulcraft/templateus/config/Configuration.java). `Configuration` is abstract and can not be instantiated directly. The `Configuration` constructor (`super()`)has two forms.
1. **Generating a configuration file from an included template.** To do this, put your default config file in `main/resources` and pass the name of the file as the first arguement to `super()`. The second argument is the path whre the config file should be placed. The following example will use the default file `config.yml` and put it in `plugins/Templateus/templateus.yml`. This path can include subdirectories. `data/players/parsonswy.yml` would put the file in `plugins/Templateus/data/players/parsonswy.yml` - creating any folders necessary to reach the final location. The `plugins/Templateus` part comes from the plugin name as it is defined in `main/resources/plugin.yml` and should be changed to match the name of your plugin.
2. **Generating a blank configuration file.** To do this, provide only the path to place the actual config file. The following example will use the default file `config.yml` and put it in `plugins/Templateus/templateus.yml`. This path can include subdirectories. `data/players/parsonswy.yml` would put the file in `plugins/Templateus/data/players/parsonswy.yml`. The `plugins/Templateus` part comes from the plugin name as it is defined in `main/resources/plugin.yml` and should be changed to match the name of your plugin.

- The `FileConfiguration` object is available under `this.config` and can be used for reading / writing values to the file.\
- `this.saveConfiguration()` can be used to write the contents of `this.config` to the disk.\
- Also available should you need them are the path to the config file you provided (`this.configName`) and a `File` object which references the config files location on the disk (`this.configFile`).

```java
package net.peacefulcraft.templateus.config;

public class MainConfiguration extends Configuration {

	public MainConfiguration() {
		super("config.yml", "templateus.yml"); // Create a file called 'templateus.yml,' using 'config.yml' as the base
		// super("config.yml"); // OR create a blank yml file called 'config.yml'

		this.loadValues();
	}

	private void loadValues() {
		this.isDebugEnabled = this.config.getBoolean("debug");
	}

	private Boolean isDebugEnabled;
	public Boolean isDebugEnabled() {
		return this.isDebugEnabled;
	}
	public void setDebugEnabled(Boolean enabled) {
		this.isDebugEnabled = enabled;
                this.saveConfiguration();
	}
	
}
```
***
# Optimizations
As demonstrated above with `isDebugEnabled`, the contents of the file can be exposed with getters and setters. In this example we also include the `loadValues()` method to cache the contents of the configuration file in memory. Calling `this.config.getX(...)` will read the value from the file on the disk every time if you include it in the getter.

`this.saveConfiguration()` has public visibility. If you plan on doing lots of updates to this File, you can choose to omit it from the setter(s) and do batch updates, calling multiple setters, and then manually call `.saveConfiguration()` once done.