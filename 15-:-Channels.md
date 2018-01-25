<a href="https://www.youtube.com/watch?v=SgifAwaxMQU&list=PLq9Ra239pNZC0MgMN4j6ZiPHv_c0UPnBX&index=15">
    <img src="https://www.youtube.com/yts/img/yt_1200-vfl4C3T0K.png" width="200" height="150" border="10"/> 
</a>

#### <a href="https://github.com/Kutty1995/golang/blob/master/parallelism/channels/create.go"><u>Basics</u></a>

   * Create a channel with `make` command.
     
        > make(chan int)

   * Send message into channel.

        > ch <- val

   * Receive message from channel

        > val :=  <- ch
   * Can have multiple senders and receivers<a href="https://github.com/Kutty1995/golang/blob/master/parallelism/channels/multiple_ss_rs.go">
<img src="https://github.com/Kutty1995/golang/blob/master/images/redirection.png" width=20 height=15/></a>


#### <a href="https://github.com/Kutty1995/golang/blob/master/parallelism/channels/restricting_data_flow.go"><u>Restricting data flow</u></a>

   * Channels can be cast into `send-only` or `receive-only` versions

       > Send only : chan <- int

       > Receive only : <- chan int

#### <a href="https://github.com/Kutty1995/golang/blob/master/parallelism/channels/bufferd.go"><u>Buffered channels</u></a>

   * Channels block `sender` side till receiver is available

   * Block `receiver` side till message is available

   * Can decouple sender and receiver with buffered channels

      > make(chan int, 50)

   * Use buffered channels when sender and receiver have symmetric loading

#### <a href="https://github.com/Kutty1995/golang/blob/master/parallelism/channels/bufferd.go"> <u>For range</u></a>

   * Use to monitor channel and process messages as they arrive

   * Loops exits when channel is closed

#### <a href="https://github.com/Kutty1995/golang/blob/master/parallelism/channels/select.go"><u>Select statement</u></a>

   * Allows goroutines to monitor several channels at once

      > Blocks if all channels block

      > If multiple channels receive values simultaneously, behavior is undefined




       


 
 

