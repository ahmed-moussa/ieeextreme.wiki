![xplore](https://user-images.githubusercontent.com/2826567/47307298-b3cf9200-d5fc-11e8-8a67-e65c60385554.png)

<details><summary>I gave up, show me the solution!</summary>

```python
#!/bin/python
#Ahmed Moussa py 3.0
import math, os, random, re, sys, string, itertools, collections, json
from collections import *

def hIndex(citations):
        """
        :type citations: List[int]
        :rtype: int
        """
        if not citations:
            return 0
        
        citations.sort()
        for i in range(1,len(citations)+1)[::-1]:
            if citations[-i] >= i:
                return i
        return 0
    
if __name__ == '__main__':
    sys.stdin = open("input.txt") #remove before submiting to judge

    author = defaultdict(lambda: defaultdict(lambda:0))
    N = int( input() )
    for line in sys.stdin:
        jdata = json.loads( line )
     
        for x in jdata['authors']['authors']:
            if 'full_name' in x:
                #print(x['full_name'], jdata['citing_paper_count'])
                author[ x['full_name'] ][ jdata['title'] ] += jdata['citing_paper_count']
                
    hx = defaultdict(int)
    for a in author:
        #print(author[a].values())
        hx[ a ] = hIndex( list(author[a].values()) )
    
    s = sorted( ((v,k) for k,v in hx.items()))
    
    s.sort(key=lambda tup: ( -tup[0] , tup[1] ), reverse=True )  # sorts in place

    for x in range(len(s)-1, -1, -1):
        print( s[x][1], s[x][0] )
    
```
</details>