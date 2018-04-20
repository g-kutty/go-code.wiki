<a href="https://www.youtube.com/watch?v=PGq6CPff2EY&list=PLq9Ra239pNZC0MgMN4j6ZiPHv_c0UPnBX&index=2">
    <img src="https://www.youtube.com/yts/img/yt_1200-vfl4C3T0K.png" width="200" height="150" border="10"/> 
</a>

&nbsp;

✰ <u>Linux, Mac OS X, and FreeBSD tarballs:</u>

   * [Download the archive](https://golang.org/dl/) and extract it into `/usr/local` and Creating a Go tree in 
     `/usr/local/go`

       ```
         tar -C /usr/local -xzf go$VERSION.$OS-$ARCH.tar.gz
       ```
   * Choose the archive file appropriate for your installation. 
 
   * If you are installing Go version `1.10.1` for 64-bit x86 on Linux, The archive you want is called 
     `go1.10.1.linux-amd64.tar.gz`

   * Add `/usr/local/go/bin` to the PATH environment variable. 

   * You can do this by adding this line to your `/etc/profile` (for a system-wide installation) or 
     `$HOME/.profile`

      ```
      export PATH=$PATH:/usr/local/go/bin
      ```

✰ <u>Installing to a custom location</u>


* The Go binary distributions assume they will be installed in `/usr/local/go`.

* It is possible to install the Go tools to a different location. In this case you must set the `GOROOT` 
  environment variable to point to the directory in which it was installed.

* If you installed Go to your home directory you should add commands like the following to `$HOME/.profile`

   ```
     export GOROOT=$HOME/go1.X
     export PATH=$PATH:$GOROOT/bin
   ```

### Test your installation


> Check that Go is installed correctly by setting up a `workspace` and building a simple program, as follows.

> Create your [workspace](https://golang.org/doc/code.html#Workspaces) directory, $HOME/go. (If you'd like to use a different directory, you will need to [set the GOPATH environment variable](https://github.com/golang/go/wiki/SettingGOPATH))

> Next, make the directory `src/hello` inside your `workspace`, and in that directory create a file named `hello.go` that looks like:

```golang
package main

import "fmt"

func main() {
    fmt.Printf("hello, world\n")
}
```

Then build it with the go tool:

```java
$ cd $HOME/go/src/hello
$ go build
```

> The command above will build an executable named hello in the directory alongside your source code. Execute it to see the greeting:

```java
$ ./hello
hello, world
```

If you see the "hello, world" message then your Go installation is working.
