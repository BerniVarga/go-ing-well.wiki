
# What will be the last line printed out by the code below?

```
package main

import (
	"fmt"
	"sync"
)

func main() {
	var i int
	defer fmt.Println(i)

	var wg sync.WaitGroup
	for i < 2 {
		wg.Add(1)
		go func() {
			defer wg.Done()

			i++
			fmt.Println(i)
		}()
	}
	wg.Wait()
}
```
Answers:

A) 2  
B) 0  
C) doesn't compile  
D) doesn't run  
E) last number will be random  


# Explanation. [Spoiler!]

The [defer function](https://go.dev/ref/spec#Defer_statements) evaluates the value of its parameters at the function call, even though it only gets invoked after the function returns! This is why the correct answer to the question is `0`.
If we don’t pass in the `i` as a parameter then we’ll actually print out the latest value of `i` - which is random. (More on that below.)
By passing in the address of the error variable, even if its value has changed since the defers declaration, we’re good when defer executes.

**Now let’s talk a bit about the indeterministic nature of the for loop.**
We’re causing a race condition by incorrectly sharing the variable `i` - several go routines will try to access and modify it concurrently, before the for loop’s condition is finally fulfilled.
This will lead to a random value of `i` after all the go routines have finished (wg.Wait()) - and this is why if we modify the defer function like:
```	
	defer func() {
		fmt.Println(i)
	}()
```
we will print out a random number, instead of a “2”.

**Is this always true?**
When concluding the above - I made the assumption that no matter how many goroutines we spin up during the for loop, they won’t cause a memory exhaustion (or any other reason for the code to panic) and we will successfully exit the loop.
Since goroutines are light weight, the stack memory we’re using here is minimal, and the value on the heap is also minimal - so I believe my assumptions are true. However, I would love to hear about any weird edge cases we could come up with to contradict this!
(Or a better way to prove the assumption. :slightly_smiling_face: )


