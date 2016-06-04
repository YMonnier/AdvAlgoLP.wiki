> Real Time: Calcul execution time of algorimth (including time used by other programs) so it will seem to take more time when your computer is busy doing other stuff.


Brute-Force
-----------
### Algorithm
#### Pseudo Code 
```
/*
 T: The search area
 P: The candidate to do the search
*/
Brute-Force(T, P)
   for i in length(T)
      j = 0
      while j < length(P) and T[i + j] = P[j]
         j = j + 1
      if j == length(P)
          print("Occurrence matched")
```

#### Python
```python
def bruteForce(T, P):
	# Text length
	n = len(T)

	# Pattern length
	m = len(P)

	# Number of occurrences found
	shifts = []

	for i in xrange(0, n - (m-1)):
		j = 0
		while j < m and T[i + j] == P[j]:
			j = j + 1
		if j == m:
			shifts.append(i)
	return shifts
```
