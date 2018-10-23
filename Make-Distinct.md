![make distinct](https://user-images.githubusercontent.com/2826567/47307240-94d10000-d5fc-11e8-833a-af71d29761df.png)

<details><summary>I gave up, show me the solution!</summary>

```python
#!/bin/python
#Ahmed Moussa py 3.0
#Make Distinct
import math, os, random, re, sys, string, itertools, collections

def p():
    arr = [ int(s) for s in input().split() ]
    avg = math.floor( sum(arr) / len(arr) )
    start = avg - math.floor( len(arr) / 2 ) 
    arr.sort()
    cost = 0
    for i in range( start, start + len(arr) ):
        cost += abs( i - arr[i - start] )
    
    print(cost)
     
sys.stdin = open("input.txt") #remove before submiting to judge 
if __name__ == '__main__':
    N = input()
    p()

```

</details>