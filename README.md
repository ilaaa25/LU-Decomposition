# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
**Algorithm: LU Decomposition**

1. Start with matrix $A$ and initialize
2. Perform Gaussian elimination to convert $A$ into an upper triangular matrix $U$.
3. Store the elimination multipliers in the lower triangular matrix $L$.
4. Obtain the decomposition: 

## Program:
(i) To find the L and U matrix
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A=np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
```
(ii) To find the LU Decomposition of a matrix
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np 
from scipy.linalg import lu_factor,lu_solve
a=np.array(eval(input()))
b=np.array(eval(input()))
l,p=lu_factor(a)
x=lu_solve((l,p),b)
print(x)
```

## Output:
![lu decomposition]()
<img width="711" height="766" alt="Screenshot 2026-12-02 161752" src="https://github.com/user-attachments/assets/4bcfc7b4-a42f-4d23-8b80-72baec218aaa" />
<img width="1452" height="677" alt="Screenshot 2026-12-02 191200" src="https://github.com/user-attachments/assets/6c57049a-7d3b-4360-9c87-ee916daecd20" />


## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.

