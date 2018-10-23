![bear sums](https://user-images.githubusercontent.com/2826567/47307205-766b0480-d5fc-11e8-870b-0e272946c7ca.png)

<details><summary>I gave up, show me the solution!</summary>

```python
#!/bin/python
#Ahmed Moussa py 3.0
import math, os, random, re, sys, string, itertools, collections
from collections import *

def p():
    T = int( input() )
    for t in range(T):
        S, E = ( int(s) for s in input().split())
        seen = set()
        
        arr = [ int(s) for s in input().split() ]
        sol = []
        for x in arr:
            if x in seen:
                sol.append(S-x)
                sol.append(x)
                break
            else:
                seen.add( S - x )
                
        if len(sol) > 0:
            if sol[0] < sol[1]:
                print( sol[0], sol[1] )
            else:
                print( sol[1], sol[0] )
        else:
            print("!OK")

if __name__ == '__main__':
    sys.stdin = open("input.txt") #remove before submiting to judge 
    p()
```

</details>