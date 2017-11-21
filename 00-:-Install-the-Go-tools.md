### Linux 
      
 [Download the archive](https://golang.org/dl/) and extract it into /usr/local, creating a Go tree in /usr/local/go. For example:

```java
 tar -C /usr/local -xzf go$VERSION.$OS-$ARCH.tar.gz
```

Choose the archive file appropriate for your installation. For instance, if you are installing Go version 1.2.1 for 64-bit x86 on Linux, the archive you want is called go1.2.1.linux-amd64.tar.gz.

(Typically these commands must be run as root or through sudo.)

Add /usr/local/go/bin to the PATH environment variable. You can do this by adding this line to your /etc/profile (for a system-wide installation) or $HOME/.profile:

```java
export PATH=$PATH:/usr/local/go/bin
```
### Installing to a custom locationpackage main


The Go binary distributions assume they will be installed in /usr/local/go (or c:\Go under Windows), but it is possible to install the Go tools to a different location. In this case you must set the GOROOT environment variable to point to the directory in which it was installed.

For example, if you installed Go to your home directory you should add commands like the following to $HOME/.profile:

```java
export GOROOT=$HOME/go1.X
export PATH=$PATH:$GOROOT/bin
```

### Test your installationpackage main


Check that Go is installed correctly by setting up a workspace and building a simple program, as follows.

```golang
package main

import "fmt"

func main() {
    fmt.Printf("hello, world\n")
}
```