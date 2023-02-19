# What will the above code print out? 

```
package main

import "fmt"

func main() {

	ch := make(chan int, 2)

	ch <- 1
	ch <- 2
	close(ch)

	sum := 0
	for range ch {
		sum += <-ch
	}

	fmt.Println(sum)
}
```

Answers:  
A) nothing, it panics  
B) 0  
C) 3  
D) 1  
E) 2  
F) it's indeterministic  

# Explanation. [Spoiler!!!]

Let me try to explain what I think it's happening.

First of all - yes, you can close a buffered channel, and you can consume all the entries from the buffer in the same goroutine - yey :party:.
Then you can range through channels as mentioned, and since the channel is closed, the for loop will exit after all the elements are consumed.

Now here’s the trick.
When we range through the channel, we didn’t use a variable assignment to the values.
However, we still consumed the first value from the channel just by entering the loop. Then within the loop we’re actually asking for the second value from the channel by using the receiver operation (with line `sum += <-ch`) - and after, since there’s no more values left, the for loop exists (doesn’t iterate again through the second element).
It might be slightly more clear if we have the syntax like this:
```
for _ = range ch {
	sum += <-ch
}
```
This will also return 2.

However, if you read and sum up the elements of the channel using the variables from the for loop assignment, the result will be 3, as expected.
```
for value = range ch {
	sum += value
}
```

So, the correct answer to the original question is 2 :slightly_smiling_face:.
I hope you had as much fun with this exercise as I did :slightly_smiling_face: 
