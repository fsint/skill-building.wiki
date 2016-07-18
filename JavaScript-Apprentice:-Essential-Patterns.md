This page contains the highlights of what I learned while studying this topic.

###Constructor Pattern

* Use `[Constructor name].prototype.[Function name]` to define functions rather than a method inside the constructor (this allows the method to be instantiated once overall rather than once for each instance of the object)
* Use `[Constructor name].prototype.[Function name] = function() { ... }` rather than `[Constructor name].prototype = { function() { ... }` to avoid overwriting the existing prototype

###Singleton Pattern

* A singleton is an object that can only be instantiated once (each reference to the object returns a private variable pointing to the instance)
* Be sure to return the instance if it exists; only initialize the instance if it does not yet exist
* The instance initializer can return objects with different properties depending on conditions
* Using many singletons in code may be a sign that the code design should be re-evaluated (singletons and static code increases the likelihood of creating tightly coupled objects)

###Facade Pattern

* Facades allow complicated implementation details to be hidden behind simple commands (jQuery does this a lot)
* Facades can be combined with other patterns, such as the module pattern.

###Module Pattern

* Modules take advantage of the properties of closures
* Writing objects may not save lines of code, but it will be easier to read and understand later
* Variables defined inside a function are only available inside the function; variables defined inside the object the function returns are available to everyone
* Functions in said returned objects can modify variables inside the original function/closure
* The syntax `var foo = (function() { ... }) ();` sets `foo` equal to the return value of `(function() { ... }) ()`, which is an anonymous function that is immediately invoked

###Revealing Module Pattern

* Know the differences, advantages, and disadvantages compared to the module pattern before using