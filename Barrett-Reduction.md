![barrett-reduction](https://user-images.githubusercontent.com/2826567/47304566-00af6a80-d5f5-11e8-8d27-1314bc002ca7.png)

<details><summary>I gave up, show me the solution!</summary>

```python
A, B = ( int(s) for s in input().split() )
import math; print( math.ceil( ( 1<<B ) / A ) )
```

</details>