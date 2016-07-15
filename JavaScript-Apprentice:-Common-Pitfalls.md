This page contains the highlights of what I learned while studying this topic.

###The Awful Parts

* If variables are not declared, by default they are global
* Code blocks (e.g. `{ ... }` do not create scopes by themselves
* JavaScript will attempt to insert semicolons at the ends of lines without curly braces
* There are several reserved words which can sometimes be used as variable names in hacky ways
* `typeof` is not reliable for testing `null`
* It is recommended to always include a radix parameter when using `parsInt()`
* Floating point operations with decimals are buggy; scale numbers before and after operations
* `NaN` is not equal to itself
* Arrays are actually objects and may suffer performance issues because of that
* `==` is usually not reliable
* Be careful when accessing array properties that might exist, like `myObj.Constructor`

###Values, Types, and Operators

* Fractional numbers are approximations
* `+` adds and concatenates
* String comparisons using `<` and `>` are evaluated using Unicode

###Type Checking

* `Object.prototype.toString.call([value]);` is more descriptive than `typeof [value]`

###Type Conversion

* `typeof` can also be used like so: `typeof([value])`

###JavaScript Semicolon Insertion

* It's probably best just to insert semicolons yourself rather than try to take advantage of all the rules (but know the rules anyway because they can bite you even if you do use semicolons a lot)