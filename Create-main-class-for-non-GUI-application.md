# Introduction
Following the implementation steps below, you can implement a main class which can be launched with: 
* command line arguments, 
* settings that are defined in settings files,
* predefined default settings,
* or a mix of all above


# Prerequisites
* A dispatcher class needs to exist with declarations of type DispatchComponent for all properties that are useful to define the runtime configuration of the application.
* A dispatcher class needs to exist with declarations of type DispatchComponent for all settings that can be stored in a settings file. These settings stay available also when the application is not running.

# Implementation steps
1. Create a new class that extends the class org.opentdk.api.application.BaseApplication
2. Implement a main method which creates a new instance of the application class
3. Implement a constructor with an args argument
4. Call the methods `parseArgs`and `initRuntimeSettings` to force an initial setup of the settings, used at runtime of the application

# Code sample
```
    import org.opentdk.api.application.BaseApplication;
    public class Application extends BaseApplication {

	public static void main(String[] args) throws Exception {
		new Application(args);
	}
	
	public Application(String[] args) throws Exception {
		parseArgs(ERuntimeProperties.class, args);
		initRuntimeProperties(ERuntimeProperties.class, EAppSettings.class);
	}
    }
```

