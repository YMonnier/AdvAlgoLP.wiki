**Social Part** - "Mom got me a new computer"

Implement the following pattern matching algorithms: Brute-force, Sunday, a version of KMP, a version of FSM, a version of Rabin-Karp. Compare their all runing times on a chapter of a book, with small and large pattern.



> Real Time: Calculation execution time of algorimth (including time used by other programs) so it will seem to take more time when your computer is busy doing other stuff.

> All tests were done from this online book: [The Adventure of the Speckled Band](http://www.textfiles.com/etext/FICTION/speckldb.txt)


> References:
> * [Introduction to Algorithms](https://mitpress.mit.edu/books/introduction-algorithms), Third Edition By Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest and Clifford Stein


0. [Execution](#execution)
1. [Brute-Force](#bruteforce)
2. [Sunday](#sunday)
3. [KMP](#kmp)
4. [FSM](#fsm)
5. [Rabin-Karp](#rb)
6. [Conclusion](#conclusion)

### <a name="execution"></a>Execution

To execute all algorithms: 
* `git clone git@github.com:YMonnier/AdvAlgoLP.git`
* `cd AdvAlgoLP/Assignment1/Social`
* change text and pattern into `main.py` (`s` and `pattern` variable)
* `python main.py`

Output: 

``` python
	==> Pattern :: unapproachable
	==> Pattern Length :: 14
*************************************************
************* Brute Force Algorithm *************
*************************************************
	==> Execution time: 0.00969910621643 seconds
	==> 1 matchings
**************************************************
**************** Sunday Algorithm ****************
**************************************************
	==> Execution time: 0.0243558883667 seconds
	==> 1 matchings
*************************************************
***************** KMP Algorithm *****************
*************************************************
	==> Execution time: 0.010568857193 seconds
	==> 1 matchings
*************************************************
***************** FSM Algorithm *****************
*************************************************
	==> Execution time: 0.0167770385742 seconds
	==> 1 matchings
*************************************************
************* Rabin-Karp Algorithm **************
*************************************************
	==> Execution time: 0.0702619552612 seconds
	==> 1 matchings
```

<a name="bruteforce"></a> Brute-Force Search Matching
---------------------------

The principles of brute force string matching are quite simple. Brute-Force Algorithm match the string character by character (Text) until matched (Pattern)

+ Doesn’t require pre-processing of the text.
+ Usefull for short texts and patterns.
+ Complexity O(n.m). **n** = length of the text and **m** length of the pattern.

#### Implementation
##### Pseudo Code 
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

##### Python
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
#### Results

| Patterns        | Length | Matching  |
| --------------- |:------:| ---------:|
| of              | 2      | 293       |
| his             | 3      | 150       |
| than            | 4      | 15        |
| which           | 5      | 95        |
| cannot          | 6      | 8         |
| perhaps         | 7      | 8         |
| terrible        | 8      | 6         |
| whispered       | 9      | 3         |
| ventilator      | 10     | 15        |
| communicate     | 11     | 3         |
| dark-lantern    | 12     | 2         |
| investigation   | 13     | 3         |
| unapproachable  | 14     | 1         |


<a name="sunday"></a> Sunday Search Matching
---------------------------

#### Implementation
##### Pseudo Code 
##### Python
#### Results

<a name="kmp"></a> Knuth-Morris-Pratt Search Matching
---------------------------

#### Implementation
##### Pseudo Code 
##### Python
#### Results

<a name="fsm"></a> Finite State Machine Search Matching
---------------------------

#### Implementation
##### Pseudo Code 
##### Python
#### Results

<a name="rb"></a> Rabin-Karp Search Matching
---------------------------

#### Implementation
##### Pseudo Code 
##### Python
#### Results

<a name="conclusion"></a> Conclusion
---------------------------