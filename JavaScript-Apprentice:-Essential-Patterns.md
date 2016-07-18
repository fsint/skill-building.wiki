This page contains the highlights of what I learned while studying this topic.

###Constructor Pattern

* Use `[Constructor name].prototype.[Function name]` to define functions rather than a method inside the constructor (this allows the method to be shared between objects created with that constructor)

###Module Pattern

* Modules take advantage of the properties of closures
* Writing objects may not save lines of code, but it will be easier to read and understand later
* Variables defined inside the function are only available inside the function; variables defined inside the object the function returns are available to everyone