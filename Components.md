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
MyEpicClass.DoAwesomeStuff ();   // do awesome stuff
Application.Instance.Run ();     // run the application - won't return until the application is closed.
Application.Instance.Destroy (); // cleanup resources, etc.
```

There are also some `Application.Create (...)` function. You shall not use those as they are [`#evil`](http://www.emacswiki.org/emacs/Evil?interface=en).

## Renderer

## Physics

## Localization

## Messaging System

## Logger

## Command Line Interface

## Config File

## Dynamic Class Builder

## Job Executer
