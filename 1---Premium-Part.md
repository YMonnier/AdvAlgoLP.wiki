**Premium Part** - "Jewish-style carp"

Devise a version of Rabin-Karp algorithm which will check if for a given picture M by N pixels large, its top-right K by K corner is duplicated somewhere in the picture.

Your algorithm should replace slow modulo prime operations with faster bitwise mask &amp;'s (as described in the class). Do make sure that the RT is at most linear in the number of pixels in the text (in the same sense as in the case of classical RK).

Maximum space allowed to use except for the space to hold the picture and the set structure is O(M+N).

> References:
> * Teacher!

### Summary

0. [Execution](#execution)
1. [Idea](#idea)
3. [Implementation](#implementation)

### <a name="execution"></a>Execution

To execute the algorithm: 
* `git clone git@github.com:YMonnier/AdvAlgoLP.git`
* `cd AdvAlgoLP/Assignment1/Premium`
* change image path into the `main.py`
* `python main.py`

### <a name="idea"></a>Idea

![Grid1](https://raw.githubusercontent.com/YMonnier/AdvAlgoLP/master/Assignment1/Premium/Screenshots/grid1.png)
![Grid2](https://raw.githubusercontent.com/YMonnier/AdvAlgoLP/master/Assignment1/Premium/Screenshots/grid2.png)

Rabin-Karp algorithm uses a hash function to speed up the search.

Instead of using a string, we will use a **two-dimensional** array which contains pixel: **tuple(Red,Green,Blue,Alpha)**. This array represent the image given in input. The module Image from [Python Imaging Library](http://www.pythonware.com/products/pil/) allows to parse/manipulate an image.

![Grid3](https://raw.githubusercontent.com/YMonnier/AdvAlgoLP/master/Assignment1/Premium/Screenshots/grid3.png)

And we will apply a double hash from the image.

![Pic4](https://raw.githubusercontent.com/YMonnier/AdvAlgoLP/master/Assignment1/Premium/Screenshots/grid4.png)

### <a name="implementation"></a>Implementation

####Python