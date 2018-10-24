![lemons](https://user-images.githubusercontent.com/2826567/47302937-b62bef00-d5f0-11e8-808a-a1925d583921.png)

<details><summary>I gave up, show me the solution!</summary>

```python
N, M, S = ( int(s) for s in input().split())    
import math; print(int( (S *  math.ceil( math.log( N , 2.0) ) ) + ( (N-1) * M ) ))
```

</details>