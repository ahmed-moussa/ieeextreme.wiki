![bit soccer](https://user-images.githubusercontent.com/2826567/47307208-78cd5e80-d5fc-11e8-9916-38e9a392f07a.png)

<details><summary>I gave up, show me the solution!</summary>

```python
#!/bin/python
#Ahmed Moussa py 3.0
import math, os, random, re, sys, string, itertools, collections, json, functools, operator
from collections import *

if __name__ == '__main__':
    sys.stdin = open("input.txt") #remove before submiting to judge
    N = int( input() )
    P = [ int(s) for s in input().split() ]
    Q = int( input() )
    for q in range(Q):
        goal = int( input() )

        res = 0
        for x in P:
            if (x|goal) == goal: res |= x
        print("YES" if res == goal else "NO" )
```

</details>