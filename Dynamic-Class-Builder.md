DynamicClassBuilder is a really great helper to make static libraries more dynamic.


What you can do is basically create new Classes with Properties, Fields and Methods on the fly,
without the need to save them to disk. Awesome, huh?


## Core Features
* Create new classes on the flay with a simple, convenient API which is documented below
* Classes can have methods with dynamic implementations
* Classes can have properties of any type, even other dynamic generated classes
* Properties and Methods can have CustomAttributes

## Let's get started!

### I want to build a new class on the fly, with some properties. 

What you do:
* Create some Property-objects
* Create a dynamic class builder object
* Attach the properties to the class builder
* Build your own type

```c#
using FreezingArcher.Core;

var intProperty = new Property("intProperty", typeof(int));
var stringProperty = new Property("stringProperty", typeof(string));
var classBuilder = new DynamicClassBuilder("className");
classBuilder.AddProperty(intProperty);
classBuilder.AddProperty(stringProperty);
```

Now we are ready to build our custom type:

```c#
var type = classBuilder.CreateType();
var instance = Activator.CreateInstance(type);
```

So there is the instance of our newly created type. 
Pretty straightforward, hm?