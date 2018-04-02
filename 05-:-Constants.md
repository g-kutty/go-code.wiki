<a href="https://www.youtube.com/watch?v=J0W7k1jRbCM&list=PLq9Ra239pNZC0MgMN4j6ZiPHv_c0UPnBX&index=5">
    <img src="https://www.youtube.com/yts/img/yt_1200-vfl4C3T0K.png" width="200" height="150" border="10"/> 
</a>


* Immutable , but can be shadowed
* Replaced by the compiler at compile time
   
    > Value must be calculable at compile time

* Named like variables 
   > PascalCase for exported constants
   
   > camelCase for internal constants

#### <u>[Typed Constants](https://play.golang.org/p/6Rz30mVm41N)</u>

* Typed constants work like immutable variables
* Can interoperate  only with same types

#### <u>[UnTyped Constants](https://play.golang.org/p/dDgcZb9gLnA)</u>

* Untyped constants work like literals
* can interoperate with similar types

#### <u>[Enumerated Constants](https://play.golang.org/p/AiWOy1Kb_Nw)</u>

* Special symbol `iota` allows related constants to be created easily
* `Iota` start at 0 in each const block and increments by one

#### <u>Enumerated expressions</u>

* Operation that can be determined at compile time are allowed
    
    > Arithmetic

    > Bitwise operations

    > BitShifting
