# Freezing Archer Core Components
This page should give you some examples on how to use the core components.

## Application Class
```c#
namespace FreezingArcher.Core
```
The application holds and creates a window, a game, a message manager and an input manager. Furthermore the application initializes all global components, manages initialization and loading of resources. The application has a global static `Instance` field. This is where a global application instance is stored. To create an application do something like this:

```c#
using FreezingArcher.Core;

Application.Instance = new Application ("my app name", commandlineArgs);
Application.Instance.Init ();    // initialize application and components
Application.Instance.Load ();    // load resources
MyEpicClassDoesAwesomeStuff ();  // do awesome stuff
Application.Instance.Run ();     // run the application - won't return until the application is closed.
Application.Instance.Destroy (); // cleanup resources, etc.
```

As an alternative you may create your own application instance and manage it by yourself:
```c#
using FreezingArcher.Core;

Application myapp = new Application ("my app name", commandlineArgs);
myapp.Init ();    // initialize application and components
myapp.Load ();    // load resources
AwesomeStuff ();  // do awesome stuff
myapp.Run ();     // run the application - won't return until the application is closed.
myapp.Destroy (); // cleanup resources, etc.
```
There are also some `Application.Create (...)` functions. You shall not use them as they are [`#evil`](http://www.emacswiki.org/emacs/Evil?interface=en).

## Renderer
Not available yet!

## Physics
Not available yet!

## Input Management
The input manager needs an update. Further information will be added when the update is complete.

## Localization
```c#
namespace FreezingArcher.Localization
```
The localizer is used to localize strings by locale. A `Localizer` holds multiple instances of a `LocalizationData`. A `LocalizationData` is associated with a locale. The currently supported locales are `en_US` and `de_DE`. The `LocalizationData` stores the actual strings used for localization. Each localization has a parent locale. If a string is not available in a locale the one from the parent will be selected. The locale specific strings are parsed from xml files stored in the `Localization/` folder of the output directory. The structure of the xml is like this:
```xml
<!-- The parent attribute is optional -->
<locale parent="en_US">
    <string name="awesome_text">Awesome text in my language!!!1111</string>
</locale>
```

Get a string from the localizer with the current locale:
```c#
Console.WriteLine (Localizer.Instance.GetValueForName ("awesome_text"));
```

Set the current locale:
```c#
Localizer.Instance.CurrentLocale = LocaleEnum.de_DE;
```

If the locale changes an `UpdateLocale` message will be send via the message manager.

## Messaging System

## Logger
```c#
namespace FreezingArcher.Output
```
The logger is used for logging messages to the console and to a logfile located in the output directory. You may not use `Console.Write...` for command line output. Instead use the logger as the logger is aware of log levels and writes the output to a file. Additionally the logger runs in an extra thread. Therefore the game performance is not affected when producing a high amount of log lines. To add a log line do something like this:
```c#
Logger.Log.AddLogEntry (LogLevel.Debug, "AwesomeModule", "The awesome module has reached an awesomeness of {0}!", awesomeness);
```

### Available log levels:

1. **Debug**: Messages for debug usage
2. **Fine**: Totally unneccessary status information
3. **Info**: Standard log level
4. **Warning**: Just a warning, will not cause any crashes
5. **Error**: Error which may cause a crash
6. **Severe**: Severe error which will likely cause a crash
7. **Fatal**: Fatal error may be logged immediately before a crash
8. **Crash**: There was an error which the program couldn't handle and the game crashed

It is possible to set the log level of the logger via `Logger.Log.SetLogLevel (LogLevel level)`. However you may use the command line or the config file to set the log level. Otherwise those mechanism won't have any effect on the log level any more.

## Command Line Interface

## Config File

## Dynamic Class Builder

## Job Executer
