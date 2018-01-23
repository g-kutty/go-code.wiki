#### <u> Creating goroutines </u>

   * Use `go` keyword in front of function call <a href="https://github.com/Kutty1995/golang/blob/master/parallelism/goroutines/create.go">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>


   * When using `anonymous` functions, pass data as local variables <a href="https://github.com/Kutty1995/golang/blob/master/parallelism/goroutines/anonymous.go">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

#### <u>Synchronization</u>

   * Use `sync.WaitGroup` to wait for groups of goroutines to complete <a href="https://github.com/Kutty1995/golang/blob/master/parallelism/goroutines/wait_group.go">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

   * Use `sync.Mutex` and `sync.RWMutex` to protect data access <a href="https://github.com/Kutty1995/golang/blob/master/parallelism/goroutines/mutex.go">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>

#### <u> Parallelism </u>

   * By default, `Go` will use CPU `threads` equal to available `core`

   * Change with `runtime.GOMAXPROCS`
  
   * More threads can increase performance, but too many can slow it down

#### <u> Best Practices </u>

   * Don’ t create goroutines in libraries

       > Let consumer control concurrency

   * When creating a goroutine, know how it will end
  
       > Avoids subtle memory leaks
   
   * Check race condition at compile time 