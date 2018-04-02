<a href="https://www.youtube.com/watch?v=e23ojoUOz-Y&index=4&list=PLq9Ra239pNZC0MgMN4j6ZiPHv_c0UPnBX">
    <img src="https://www.youtube.com/yts/img/yt_1200-vfl4C3T0K.png" width="200" height="150" border="10"/> 
</a>

## [Boolean types](https://play.golang.org/p/rPvRVBlQ7e)

   *   Values are true or false
 
   *   Not an alias for other types (e.g int)
 
   *   Zero value is false

## Numeric types

  * ### [Integers](https://play.golang.org/p/Dtpj5AG41cA)

    *  Signed integers
   
       >

       > int type has varying size, but min 32 bits 

       > 8 bit(int8) through 34 bit(int64)

    *  Unsigned integers 
  
       >  8 bit (byte and uint8) through 32 bit (uint32)      
       >
                                          

    *  Arithmetic operations 

       > Addition, subtraction, multiplication, division, remainder 
       
       >

    * Bit-wise operations 

    * Zero value is 0 

    * Can't mix types in same family! (uint16+uint32 = error) 

 * ### [Floating point numbers](https://play.golang.org/p/bwv7vmqvAOO)
 
    *  Follow IEEE-754 standard 
    
    *  Zero value is 0
    
    *  32 and 64 bit version
    
    *  Literal styles
        
       > Decimal(3.14)
      
       > Exponential(13e18 or 2E10)

       > Mixed(13.7e12)

      >

    * Arithmetic operations

       > Addition, subtraction, multiplication, division 
  
* ### [Complex numbers](https://play.golang.org/p/8efjapPRg2U)
    
    *  Zero value is (0+0i)

    *  64 and 128 bit version

    *  Built-in functions

       > `complex` - make complex number from two floats

       > `real` - get real part as float

       > `imag` - get imaginary part as float 
    
    * Arithmetic operations
 
      > Addition, subtraction, multiplication, division

## [Text types](https://play.golang.org/p/IoH5m7Cjedn)

  * Strings 
        
      > UTF-8

      > Immutable

      > Can be concatenated with plus(+) operator.

      > Can be converted to []bytes

  * Rune
      
      > UTF-32

      > Alias for int32

      > Special methods normally required to process, 
           eg. strings.Reader #ReadRune 