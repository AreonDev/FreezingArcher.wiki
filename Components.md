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

## Command Line Interface

## Config File

## Dynamic Class Builder

## Job Executer
