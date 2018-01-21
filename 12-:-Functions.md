<a href="https://www.youtube.com/watch?v=jC7iHPedWrM&index=12&list=PLq9Ra239pNZC0MgMN4j6ZiPHv_c0UPnBX">
    <img src="https://www.youtube.com/yts/img/yt_1200-vfl4C3T0K.png" width="200" height="150" border="10"/> 
</a>


#### <u>Basic syntax</u>

  <img src="https://github.com/Kutty1995/golang/blob/master/images/fun_1.png"/>

#### <u>Parameters</u>

   * Comma delimited list of variables and types
      
      > func  foo(bar string, baz int) <a href="https://play.golang.org/p/-JIcKxNeUXZ">
      <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

   * Parameters of same type list type once
 
      > func  foo(bar, baz int)

   * When pointers are passed in, the function can `change` the value in the caller  <a 
     href="https://play.golang.org/p/Gr_fSYxiHoA">
     <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>


      > This is always true for data of `slices` and `maps`

   * Use variadic parameters to send list of same types in <a href="https://play.golang.org/p/nk6Wlq5osgf">
     <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

      > Must be last parameter 
   
      > Received as a slice

      > func foo (bar string, baz ...int)

#### <u>Return values </u>

   * Single return values just list type <a href="https://play.golang.org/p/5QWVtN7LeLI">
     <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>
       
       > func  foo () int
   * Multiple return values list types surrounded by parentheses <a 
     href="https://play.golang.org/p/oWTVcFcbypi">
     <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

       > func  foo () (int, error)

       > The (result type, error) paradigm is a very common idiom

   * Can use named return values <a href="https://play.golang.org/p/uBZFVIwNB4h">
     <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

       > Initializes returned variables

       > Return using return keyword on its own

   * Can return address of local variables <a href="hhttps://play.golang.org/p/iVSaVMmk6Er">
      <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>
       
      > Automatically promoted from local memory (stack) to shared memory (heap)

#### <a href="https://play.golang.org/p/8OvMH595gVT"> <u>Anonymous functions</u></a>

   * Function don’t have names if they are:
 
        > Immediately invoked
            
       <img src="https://github.com/Kutty1995/golang/blob/master/images/fun_2.png"/>
  
       > Assigned to a variable or passed as an argument to a function	
       
       <img src="https://github.com/Kutty1995/golang/blob/master/images/fun_3.png"/>

 
#### <a href="https://play.golang.org/p/W2x6GgpD8Rw"><u>Functions as types</u></a>

   * Can assign functions to variables or use as arguments and return values in functions
   * Type signature is like function signature, with no parameter names
 
       >  var f func (string, string, int) (int, error)

#### <u>Methods</u>

   * Function that executes in context of type
    
   * Format
     
        <img src="https://github.com/Kutty1995/golang/blob/master/images/fun_4.png"></img>
   
   * Receiver can be value or pointer
        > Value receiver gets copy of type  <a href="https://play.golang.org/p/PbSglDTqRfK">
     <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

        > Pointer receiver gets pointer to type <a href="https://play.golang.org/p/XLEj9_0yPRL">
     <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>
