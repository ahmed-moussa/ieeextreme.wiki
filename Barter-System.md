![barter system](https://user-images.githubusercontent.com/2826567/47307194-71a65080-d5fc-11e8-88ab-51644c5fef30.png)

<details><summary>I gave up, show me the solution!</summary>

```python

#!/bin/python
#Ahmed Moussa py 3.0
# Graphs => Adj List => Path Search
import math, os, random, re, sys, string, itertools, collections, json
#depth_first_search: to find shortest any path in weighted (un)directed graph
#effiect data structure is to use adjecency list
def search(source, dest, g, current_r):
    if source == dest: return 1
    elif g[source][dest] != 0: return ( g[source][dest] * current_r ) % 998244353
    else:
        for next in g[source]:
            if g[source][next] != 0: #print(source, next, dest)
                res = search(next, dest, g, g[source][next] * current_r)
                if res != -1: return res
        return -1

if __name__ == '__main__':
    sys.stdin = open("input.txt") #remove before submiting to judge
    #g = { "Rice": {"Bean": 399297742}, } #reflexive
    g = collections.defaultdict(lambda: collections.defaultdict(int))
    for n in range( int( input() ) ):
        (A, B, r) = ( s for s in input().split() )
        g[A][B] = int(r) #g[B][A] = 1.0/int(r) #reflexive 
                 
    for q in range( int( input() ) ):
       (A,B) = ( s for s in input().split() )
       print(1 if (A == B) else search( A, B, g, 1 ) )

```

</details>