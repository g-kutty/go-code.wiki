> #### [Arrays](https://play.golang.org/p/kvlQ_Eq1hb)

  * Collection of items with same type
  * Fixed size
  * Declaration styles
      * a := [3]int{1,2,3}
      * a := [...]int{1,2,3}
      * var a [3]int
  * Access via zero-based index
      * a := [3]int{1,2,3} //a[1] == 3
  * `len` function returns size of array
  * Copies refer to different underlying data

> #### [Slice](https://play.golang.org/p/-a7lR4ov0j)

  * Backend by array
  * Creation styles
     * Slice existing array or slice
     * Literal styles
     * Via `make` function 
          * a := make([]int, 10) //create  slice with capacity and length == 10
          * a := make([]int, 10, 100) //slice with length == 10 and capacity == 100
     * `len` function returns length of slice
     * `cap` function returns length of underlying array
     * `append` function to add element to slice
          * May cause expensive copy operation if underlying array is too small
     * Copies refer to same underlying array