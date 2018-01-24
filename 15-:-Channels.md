#### <u>Basics</u>

   * Create a channel with `make` command.
     
        > make(chan int)

   * Send message into channel.

        > ch <- val

   * Receive message from channel

        > val :=  <- ch
   * Can have multiple senders and receivers

#### <u>Restricting data flow</u>

   * Channels can be cast into `send-only` or `receive-only` versions

       > Send only : chan <- int

       > Receive only : <- chan int

#### <u>Buffered channels</u>

   * Channels block `sender` side till receiver is available

   * Block `receiver` side till message is available

   * Can decouple sender and receiver with buffered channels

      > make(chan int, 50)

   * Use buffered channels when sender and receiver have symmetric loading

#### <u>For range</u>

   * Use to monitor channel and process messages as they arrive

   * Loops exits when channel is closed

#### <u>Select statement</u>

   * Allows goroutines to monitor several channels at once

      > Blocks if all channels block

      > If multiple channels receive values simultaneously, behavior is undefined




       


 
 

