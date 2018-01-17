* Immutable , but can be shadowed
* Replaced by the compiler at compile time
   
    > Value must be calculable at compile time

* Named like variables 
   > PascalCase for exported constants
   
   > camelCase for internal constants

#### <u>[Typed Constants](https://play.golang.org/p/9_4xqhbRBI)</u>

* Typed constants work like immutable variables
* Can interoperate  only with same types

#### <u>[UnTyped Constants](https://play.golang.org/p/_X6gr9eEDS)</u>

* Untyped constants work like literals
* can interoperate with similar types

#### <u>[Enumerated Constants](https://play.golang.org/p/643bTJhKdB)</u>

* Special symbol `iota` allows related constants to be created easily
* `Iota` start at 0 in each const block and increments by one

#### <u>Enumerated expressions</u>

* Operation that can be determined at compile time are allowed
    
    > Arithmetic

    > Bitwise operations

    > BitShifting
