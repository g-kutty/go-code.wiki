<a href="https://www.youtube.com/watch?v=irgo56knnzI&list=PLq9Ra239pNZC0MgMN4j6ZiPHv_c0UPnBX&index=11">
    <img src="https://www.youtube.com/yts/img/yt_1200-vfl4C3T0K.png" width="200" height="150" border="10"/> 
</a>

#### <a href="https://play.golang.org/p/gjXMkwIM8_g"><u>Creating Pointers</u></a>

   * Pointer type use an asterisk(*) as a prefix to type pointed to
  
       > `*int` - a pointer to an integer
   * Use addressof operator (&) to get address of variable

#### <a href="https://play.golang.org/p/gjXMkwIM8_g"><u>Dereferencing pointers</u></a>
   
   * Dereferencing a pointer by preceding with an asterisk (*)

   * Complex types (e.g structs) are `automatically` dereferenced

#### <a href="https://play.golang.org/p/Gp0-_CuoW3w"><u>Create pointer to objects</u></a>

   * Can use the addressof operator (&) if value type already exists
      
       > ms := myStruct{foo : 42}
     
       > p := &ms

   * Use addressof operator before initializer
 
      > ms := &myStruct{foo : 42}
   
   * Use new keyword
     
     > Can’t initialize fields at the same time
 
#### <u>Types with internal pointers</u>

   * All assignment operations in go are `copy` operations
 
   * <a href="https://play.golang.org/p/_IlBQChKbny">Slices</a> and <a 
     href="https://play.golang.org/p/T8Hd6ujly9v">maps</a> contain internal pointers, so copies point to same 
     underlying data
 