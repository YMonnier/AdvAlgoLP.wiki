**Social Part** - "Mom got me a new computer"

Implement the following pattern matching algorithms: Brute-force, Sunday, a version of KMP, a version of FSM, a version of Rabin-Karp. Compare their all runing times on a chapter of a book, with small and large pattern.



> Real Time: Calculation execution time of algorimth (including time used by other programs) so it will seem to take more time when your computer is busy doing other stuff.

> All tests were done from this online book: [The Adventure of the Speckled Band](http://www.textfiles.com/etext/FICTION/speckldb.txt)

> If you want to search a word with specific length into a file, execute this command: `grep -o -w '\w\{length\}' file.txt`.

> Example:
> * content of book.txt: "The Aduenture of the Speckled Band"
> * `grep -o -w '\w\{4\}' book.txt` return `Band`


> References:
> * [Introduction to Algorithms](https://mitpress.mit.edu/books/introduction-algorithms), Third Edition By Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest and Clifford Stein
> * [Strings and Pattern Matching](https://www.cs.purdue.edu/homes/ayg/CS251/slides/chap11.pdf)


### Summary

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
+ Worst case time complexity O(n.m), **n** = length of the text and **m** length of the pattern.
+ Best case time complexity if pattern found: Ο(m), **m** length of the pattern.
+ Best case time complexity if pattern not found: Ο(n), **n** length of the text.

``` pseudocode
Text    = "ABDAAAHDF"
Pattern = "AAAH"

1- ABDAAAHDF         |
   AAAH              | unmatched 

2- ABDAAAHDF         |
    AAAH             | unmatched 

3- ABDAAAHDF         |
     AAAH            | unmatched 

4- ABDAAAHDF         |
      AAAH           | MATCHED

```

#### Implementation
##### Pseudo Code 
```
do
   if (text letter == pattern letter)
      compare next letter of pattern to next letter of text
   else
      move pattern down text by one letter 
while (entire pattern found or end of text)
```

##### Python
```python
"""
 T: The search area
 P: The candidate to do the search
"""
def bruteForce(T, P):
	# Text length
	n = len(T)

	# Pattern length
	m = len(P)

	# Index of occurrences found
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

The Rabin-Karp string searching algorithm uses a hash function to speed up the search.

+ The Rabin-Karp string searching algorithm calculates a hash value for the pattern, and for each M-character subsequence of text to be compared.
+ If the hash values are unequal, the algorithm will calculate the hash value for next M-character sequence.
+ If the hash values are equal, the algorithm will do a Brute Force comparison between the pattern and the M-character sequence.

```
hash_p = hash value of pattern 
hash_t = hash value of first M letters in body of text


Text    = "ABDAAAHDF"
Pattern = "AAAH"

hash_p = 100 ('AAAH')
hash_t = 46 ('ABDA')

1- ABDAAAHDF                  |
   AAAH                       | 46 != 100, unmatched
   hash_t = 89                | hash value of next section of text, one character over ('BDAA')

2- ABDAAAHDF                  |
    AAAH                      | 89 != 100, unmatched
   hash_t = 76                | hash value of next section. ('DAAA')

3- ABDAAAHDF                  |
     AAAH                     | 76 != 100, unmatched
   hash_t = 100               | hash value of next section. ('AAAH')

3- ABDAAAHDF                  |
      AAAH                    | 100 == 100, matched

```

#### Implementation
##### Pseudo Code 
```
hash_p = hash value of pattern 
hash_t = hash value of first M letters in body of text

do
   if (hash_p == hash_t)
      brute force comparison of pattern and selected section of text
   hash_t = hash value of next section of text, one character over 
while (end of text or brute force comparison == true)
```
##### Python
``` python

```
#### Results

<a name="conclusion"></a> Conclusion
---------------------------