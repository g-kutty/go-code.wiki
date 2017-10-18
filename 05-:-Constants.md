* Immutable , but can be shadowed
* Replaced by the compiler at compile time
   * Value must be calculable at compile time
* Named like variables 
   * PascalCase for exported constants
   * camelCase for internal constants
> #### [Typed Constants](https://github.com/Kutty1995/golang/blob/master/constants/typed.go)

* Typed constants work like immutable variables
* Can interoperate  only with same types
> #### [UnTyped Constants](https://github.com/Kutty1995/golang/blob/master/constants/unTyped.go)

* Untyped constants work like literals
* can interoperate with similar types

> #### [Enumerated Constants](https://github.com/Kutty1995/golang/blob/master/constants/fileSize.go)

* Special symbol `iota` allows related constants to be created easily
* `Iota` start at 0 in each const block and increments by one

> #### Enumerated expressions

* Operation that can be determined at compile time are allowed
    * Arithmetic
    * Bitwise operations
    * BitShifting
