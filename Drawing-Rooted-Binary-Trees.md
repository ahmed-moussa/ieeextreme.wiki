![drawing rooted binary trees](https://user-images.githubusercontent.com/2826567/47307212-7d921280-d5fc-11e8-9d56-3625920b94f4.png)

<details><summary>show me the solution!</summary>

```python
#!/bin/python
#Ahmed Moussa py 3.0

import math, os, random, re, sys, string, itertools, collections

#Binary Tree with constructor 
class Node: 
    def __init__(self, key, left=None, right=None): 
        self.left = left
        self.right = right
        self.val = key

#moussa struct
class moussa:
    def __init__(self):
        self.node = None
        self.level = None
        self.column = None

def height(root):
    if root is None: return 0
    return 1 + max( height( root.left ) , height( root.right ) )

#level order traversal line by line
def printLevelOrder(root):
    #Base Case
    if root is None: return
    
    h = height(root); d = 1 << h; mymap = {}; vec = []; current_generation = []; next_generation = []; remove = 0; min = int(sys.maxsize); L = 0; charsInLine = 0; current_generation.append(root);
    #get next levels nodes of the current level
    for level in range( 0 , h ):
        shift = d/2; x = 0;
        for it in current_generation:
            node = it; spaces = shift + (x * d); x+=1; t = moussa()
            if node is None:
                t.node = ' '; next_generation.append(None); next_generation.append(None);
            else:
                t.node = node.val; next_generation.append(node.left); next_generation.append(node.right);
            t.level = level; t.column = spaces; vec.append(t); mymap[spaces] = len(vec)-1;
        current_generation.clear(); current_generation.extend(next_generation); next_generation.clear(); d/=2;

    for i in range(1, (1<<h) ):
        if i in mymap.keys() and vec[ mymap[i] ].node != ' ': vec[ mymap[i] ].column -= remove           
        else: remove+=1
 
    for i in range( 0 , len(vec) ):
        if vec[i].node != ' ' and vec[i].column < min: min = vec[i].column
    
    for i in range( len(vec) ):
        if vec[i].level > L: 
            print(); L = vec[i].level; charsInLine = 0;

        if vec[i].node == ' ': continue
        
        spacesToPrint = [' ' for x in range( int ( vec[i].column - min - charsInLine ) ) ]
        print("".join( spacesToPrint ), end='')
        charsInLine+= len( spacesToPrint ) + 1;
        print( vec[i].node , end='' )
           
def buildtree(inorder, preorder):
    root_val = preorder[0]; left_size = inorder.index(root_val) # size of the left subtree
    left = buildtree(inorder[:left_size], preorder[1:left_size+1]) if (left_size > 0) else None
    right = buildtree(inorder[left_size+1:], preorder[left_size+1:]) if ( (left_size + 1) < len(inorder) ) else None
    return Node(root_val, left, right) #return BNode(val=root_val, left=left, right=right) using namedtuples

if __name__ == '__main__':
    sys.stdin = open("input.txt") #remove before submiting to judge
    root = buildtree( input() , input() )
    printLevelOrder(root)
```

</details>