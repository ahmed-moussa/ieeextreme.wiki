![factorial zeros](https://user-images.githubusercontent.com/2826567/47322509-3587e580-d626-11e8-8d2c-737d01850921.png)

<details><summary>show me the solution!</summary>

```python
test yourself first!
```

<details><summary>I gave up!</summary>
are you sure?
<details><summary>Yes:</summary>

```python
#!/bin/python
#Ahmed Moussa py 3.0

import math, os, random, re, sys, string, itertools, collections

def print_pattern(b, size=100):
    arr = [ 1 for i in range( size ) ]

    power = 1
    
    while True:       
        every = b ** power
        if every > len(arr):
            break

        for i in range(0, len(arr), every ):
            arr[i]+=1
        power+=1
        
    res = []
    previous = 0
    for delta in arr[1:]:
        res.append( previous )
        previous += delta
    
    #print( res )
    return res

if __name__ == '__main__':   
    sys.stdin = open("input.txt") #remove before submiting to judge
    
    map_from_base_to_delta = {2:2, 3:3, 10:5}
    
    for t in range(int(input())):
        B, N = ( int(s) for s in input().split() )
        
        dp = print_pattern( map_from_base_to_delta[B] )
        
        try:
            index_found = dp.index( N )
            print ( B * ( index_found ) )
        except ValueError:
            print( -1 )
 ```

</details>

<details><summary>No:</summary>

try more!

</details>

</details>

</details>