* Package <a href="https://golang.org/pkg/testing/">testing</a> provides support for automated testing of Go packages.

* We have defined an exported function called 
  <a href="https://github.com/SGKutty/golang/blob/master/testing/example1/addition.go">Sum</a> which takes in 
  two integers and adds them together.

* We then write our test in a separate file. The test file can be in a different package (and folder) or the same one (main).

* Here's a <a href="https://github.com/SGKutty/golang/blob/master/testing/example1/addition_test.go">unit 
  test</a> to check addition:

* Characteristics of a Golang test function:

    * The first and only parameter needs to be <a href="https://golang.org/pkg/testing/#pkg-overview">t 
      *testing.T</a>
    * It begins with the word <a href="https://golang.org/pkg/testing/#pkg-overview">Test</a> followed by a word 
      or phrase starting with a capital letter
    * Calls <a href="https://golang.org/pkg/testing/#T.Error">t.Error</a> or <a 
      href="https://golang.org/pkg/testing/#T.Fail">t.Fail</a> to indicate a failure

    * <a href="t.Log can be used to provide non-failing debug information">t.Log</a> can be used to provide non-failing debug information

    * Must be saved in a file named something_test.go such as: addition_test.go

* Test tables

    * The concept of <a href="https://github.com/SGKutty/golang/blob/master/testing/example3/table_test.go">test 
      tables </a> is a set (slice array) of test input and output values. 

* <a href="https://github.com/SGKutty/golang/blob/master/testing/example6/sub_test.go">Sub</a> Testing

* [Example](https://github.com/SGKutty/golang/blob/master/testing/example5/handlers/handler_example_test.go)
   Testing

   * The example test is carried out by giving some output example. Golang will verified with execution 
     output and given output.

* Run go tests files

    * <a href="https://golang.org/pkg/testing/">go test</a>

    * `go test -v` for robusticity

    * We can run specific test function by using <a href="https://golang.org/pkg/testing/#hdr-S 
      ubtests_and_Sub_benchmarks">go test -run TestXxx</a>

* Statement coverage

    * The <a href="https://golang.org/pkg/testing/">go test</a> tool has built-in code-coverage for statements.

    * Generating an HTML <a href="https://blog.golang.org/cover">coverage</a> report

        * `go test -coverprofile cover.out`
        * `go tool cover -html conver.out`
 