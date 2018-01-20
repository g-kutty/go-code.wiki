<a href="https://www.youtube.com/watch?v=c78JEGBAopg&index=10&list=PLq9Ra239pNZC0MgMN4j6ZiPHv_c0UPnBX">
    <img src="https://www.youtube.com/yts/img/yt_1200-vfl4C3T0K.png" width="200" height="150" border="10"/> 
</a>

#### <u>Defer</u>

   * Used to `delay` execution of a statement until function exits <a href="https://play.golang.org/p/u7hgzpimmQU">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

   * Useful to group open and close functions together 	<a href="https://github.com/Kutty1995/golang/blob/master/control_flow/error_handling/defer_demo/defer_close.go">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

       > Be careful in loops

   * Run in LIFO(last in first out) order <a href="https://play.golang.org/p/fWJHU2iZT58">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

   * Arguments evaluated at time defer is executed , not at time of called function execution. <a href="https://play.golang.org/p/SjTC08p8yc3">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

#### <u>Panic</u>

   * Occur when program cannot continue at all

       > Don’t use when file can’t opened, `unless` it is critical.

       > Use for unrecoverable events - cannot open TCP port for web server. <a href="https://github.com/Kutty1995/golang/blob/master/control_flow/error_handling/panic/web_server.go">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

   * Function will stop executing	
       
       > Deferred function will still fire<a href="https://play.golang.org/p/AMiwaP_0I2d">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

   * If nothing handle panic, program will `exit`

#### <u>Recover</u>

   * Used to recover from panics

   * Only useful in deferred functions  <a href="https://play.golang.org/p/5rehQIJJ66l">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

   * Current function will not attempt to continue, but higher functions in call stack will  <a href="https://play.golang.org/p/N_PFQXH5QpU">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>





