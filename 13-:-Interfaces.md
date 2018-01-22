<a href="https://www.youtube.com/watch?v=tUO0cnSaSy4&list=PLq9Ra239pNZC0MgMN4j6ZiPHv_c0UPnBX&index=13">
    <img src="https://www.youtube.com/yts/img/yt_1200-vfl4C3T0K.png" width="200" height="150" border="10"/> 
</a>


#### <a href="https://play.golang.org/p/x1SXYAfE01w"><u> Basic </u></a>


   > <img src="https://github.com/Kutty1995/golang/blob/master/images/interface_1.png" />


#### <a href="https://play.golang.org/p/QdtoAZHVmB7"><u>Composing interfaces</u></a>

   > <img src="https://github.com/Kutty1995/golang/blob/master/images/interface_2.png" />

#### <u>Type conversion</u>

   * var wc WriterCloser = NewBufferedWriterCloser()
   * bwc := wc.(*BufferedWriterCloser)

#### <u>empty interface</u> 

   * var i interface{} = 0

#### <a href="https://play.golang.org/p/_13o9X-vE3J"><u>type switches</u></a>

   > <img src="https://github.com/Kutty1995/golang/blob/master/images/interface_3.png"/>

#### <u>implementing with values vs. pointers</u>
  
   * Method set of value is all methods with value receivers <a href="https://play.golang.org/p/OblCwVSIoud">
      <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

   * Method set of pointer is all methods, regardless of receiver type <a href="https://play.golang.org/p/WxcOyXR01_8">
      <img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

#### <u>Best practices</u>

   * Use many, small interfaces

       > Single method interfaces are some of the most powerful and flexible

       * io.Writer, io.Reader

   * Don’t export interfaces for types that will be consumed
   * Do export interfaces for types that will be used by packages
   * Design functions and methods to receive interfaces whenever possible