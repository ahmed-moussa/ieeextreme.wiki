![magic spell](https://user-images.githubusercontent.com/2826567/47307225-8da9f200-d5fc-11e8-869a-d1f26c38299b.png)

<details><summary>I gave up, show me the solution!</summary>

```python

#!/bin/python
#Ahmed Moussa py 3.0
import math, os, random, re, sys, string, itertools, collections
from collections import *

map = { "xrtp": 0, "pmr": 1, "yep": 2, "yjtrr": 3, "gpit": 4, "gobr": 5, "doc": 6, "drbrm": 7, "rohjy": 8, "momr": 9, "yrm": 10, "rarbrm": 11, "yerabr": 12, "yjotyrrm": 13, "gpityrrm": 14, "gogyrrm": 15, "docyrrm": 16, "drbrmyrrm": 17, "rohjyyrrm": 18, "momryrrm": 19, "yermyu": 20 }
              
def p(N): 
    result = 1
    for n in range( int(N) ):
        arr = [ str(map[x]) for x in input().split() ]       
        result *= int("".join(arr), 16) #convert the line value from hex to int
    print (result)

sys.stdin = open("input.txt") #remove before submiting to judge
if __name__ == '__main__':
    while 1:
        try:
            N = input() #= int(input())
            p(N)
        except EOFError:
            break

```

</details>