![infinite snakes and ladders](https://user-images.githubusercontent.com/2826567/47307224-8a166b00-d5fc-11e8-9897-8828dde9d428.png)

<details><summary>I gave up, show me the solution!</summary>

```python

#!/bin/python
#Ahmed Moussa py 3.0
import math, os, random, re, sys, string, itertools, collections
from collections import *


def f(s):
    sum = 1
    for x in list(s):
        sum *=(ord(x) - ord('a'))
    print( sum % 10)

def pindex(x,y):
    index = 1
    if y % 2 == 0: #even:
        index = (Board_Size*(y)) - (x - 1) #flip
    else: #odd
        index = x + (Board_Size*(y-1))
    #xy = rcindex(index)
    #print(x, xy[0], y, xy[1] , index)
    return index

def rc(p):
    y = math.ceil(p / Board_Size)
    x = 1
    if y % 2 == 0: #even:
        x =  Board_Size - ((p-1) % Board_Size) #flip
    else: #odd
        x = ((p-1) % Board_Size) + 1
    
    #print(p, pindex(x,y))
    return (x,y)

if __name__ == '__main__':
    sys.stdin = open("input.txt") #remove before submiting to judge 
    
    Board_Size = int(input()) # Board size, always an even number within [4, 10^6]
    
    P =  int( input() ) # P Number of players, integer within [2, 10]
    players = [ 0 for i in range(P) ]
    nextPlayer = [ i for i in range(P) ]
    active = [ 1 for i in range(P) ]
    
    S = int( input() ) # S Number of snakes, integer within [0, 10^5]
    snakes = {}
    for i in range(S):
        x1, y1, x2, y2 = ( int(s) for s in input().split())
        snakes[ pindex(x1,y1) ] = pindex(x2,y2)
           
    L = int( input() ) # L Number of ladders, integer within [0, 10^5]
    ladders = {}
    for i in range(L):
        x1, y1, x2, y2 = ( int(s) for s in input().split())
        ladders[ pindex(x1,y1) ] = pindex(x2,y2)       
    
    K = int( input() ) #K Number of roll dice pairs, integer in [1, 2 x 10^6]
    turn = -1
    #for i in range(K):
    while True:
        if 1 not in active:
            break
        
        turn+=1
        turn = turn % P
        if active[ turn ] == 0:
            continue
                
        K-=1
        if K == 0:
            break
        
        
        a, b = ( int(s) for s in input().split())
        c = a + b
        
        
        if active[ turn ] == 1:
            cur = players[ turn ]
            cur += c
            
    
            while True:
                if cur not in ladders and cur not in snakes:
                    break
                
                if cur in ladders:
                    cur = ladders[cur]
     
                if cur in snakes:
                    cur = snakes[cur]            
                
            players[ turn ] = cur 
            
            if players[ turn ] > (Board_Size*Board_Size):
                active[ turn ] = 0
                #nextPlayer.remove( turn )
            
            '''
            else:
                players[ turn ] = cur
            '''
 
        #turn+=1
        #finish playing games
        #pass #1 4       // 1st roll of two 6-sided dice
    
    for i in range(P):
        if players[i] > (Board_Size*Board_Size):
            print( i+1, "winner" )
        elif players[i] == 0:
            print( i+1, 0, 1 )
        else:
            xy = rc( players[i] )
            print( i+1, xy[0], xy[1] )
            
```

</details>