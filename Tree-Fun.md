![tree fun](https://user-images.githubusercontent.com/2826567/47307277-a914fd00-d5fc-11e8-9e7a-ade6212cbb55.png)

<details><summary>I gave up, show me the solution!</summary>

```python

#!/bin/python
#Ahmed Moussa py 3.0
# Graphs => Adj List => Breadth First Search
import math, os, random, re, sys, string, itertools, collections, json
from collections import *

#breadth_first_search: find shortest paths in unweighted undirected graph
#effiect data structure is to use adjecency list
if __name__ == '__main__':
    sys.stdin = open("input.txt") #remove before submiting to judge
    (N, M) = ( int(s) for s in input().split() )
    g = {}
    for n in range(N-1):
        (U, V) = ( int(s) for s in input().split() )
        if U in g and V not in g:
            g[V] = {'id': V, 'level': g[U]['level']+1, 'parent': U, 'score':0} #new
        elif U not in g and V in g:
            g[U] = {'id': U, 'level': g[V]['level']+1, 'parent': V, 'score':0} #new
        else: #add both
            g[U] = {'id': U, 'level': 0, 'parent': -1, 'score':0} #root
            g[V] = {'id': V, 'level': g[U]['level']+1, 'parent': U, 'score':0} #child
          
    for m in range(M):
       (A,B,K) = ( int(s) for s in input().split() )
       
       x = A; y = B
       while True:
           #print(g[x]['level']); print(x, y, g[x], g[y])
           if g[x]['level'] >= g[y]['level']:
               g[x]['score']+=K; x = g[x]['parent']
           else:
               g[y]['score']+=K; y = g[y]['parent']

           if x == y : #found common parent
               break
    
    maxima = 0
    for node in g:
        maxima = max(maxima, g[node]['score'])                    
    print( maxima )

```

</details>
