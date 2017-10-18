* Immutable , but can be shadowed
* Replaced by the compiler at compile time
   * Value must be calculable at compile time
* Named like variables 
   * PascalCase for exported constants
   * camelCase for internal constants
> #### [Typed Constants](https://play.golang.org/p/9_4xqhbRBI)

* Typed constants work like immutable variables
* Can interoperate  only with same types
> #### [UnTyped Constants](https://play.golang.org/p/_X6gr9eEDS)

* Untyped constants work like literals
* can interoperate with similar types

> #### [Enumerated Constants](https://play.golang.org/p/643bTJhKdB)

* Special symbol `iota` allows related constants to be created easily
* `Iota` start at 0 in each const block and increments by one

> #### Enumerated expressions

* Operation that can be determined at compile time are allowed
    * Arithmetic
    * Bitwise operations
    * BitShifting
