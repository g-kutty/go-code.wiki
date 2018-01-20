<a href="https://www.youtube.com/watch?v=jC7iHPedWrM&index=12&list=PLq9Ra239pNZC0MgMN4j6ZiPHv_c0UPnBX">
    <img src="https://www.youtube.com/yts/img/yt_1200-vfl4C3T0K.png" width="200" height="150" border="10"/> 
</a>


#### <u>Basic syntax</u>

   > func foo() {\
       …\
     }


#### <u>Parameters</u>

   * Comma delimited list of variables and types
      
       > func  foo(bar string, baz int) <a href="https://play.golang.org/p/-JIcKxNeUXZ">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

   * Parameters of same type list type once
 
      > func  foo(bar, baz int)

   * When pointers are passed in, the function can `change` the value in the caller  <a href="https://play.golang.org/p/Gr_fSYxiHoA">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>


      > This is always true for data of `slices` and `maps`

   * Use variadic parameters to send list of same types in <a href="https://play.golang.org/p/nk6Wlq5osgf">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

      > Must be last parameter 
   
      > Received as a slice

      > func foo (bar string, baz ...int)
 	