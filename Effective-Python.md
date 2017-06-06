## Effective Python


#### 1. Don’t check for empty values (like [] or '') by checking the length (if
len(somelist) == 0). Use if not somelist and assume empty values
implicitly evaluate to False.

#### 2. The same thing goes for non-empty values (like [1] or 'hi'). The statement if
somelist is implicitly True for non-empty values.

#### 3. Say you want to write some random binary data to a file. In Python 2, this
works. In Python 3, this breaks.

```python
with open(‘/tmp/random.bin’, ‘w’) as f:
f.write(os.urandom(10))
>>>
TypeError: must be str, not bytes
```

> The cause of this exception is the new encoding argument for open that was added in
Python 3. This parameter defaults to 'utf-8'. That makes read and write operations
on file handles expect str instances containing Unicode characters instead of bytes
instances containing binary data.

> **To make this work properly,** you must indicate that the data is being opened in write
binary mode ('wb') instead of write character mode ('w'). Here, I use open in a way
that works correctly in Python 2 and Python 3


#### 4. Write Helper Functions Instead of Complex Expressions
Python 2.5 added if/else conditional—or ternary—expressions to make cases like this
clearer while keeping the code short.
```python
red = my_values.get(‘red’, [”])
red = int(red[0]) if red[0] else 0
```
This is better. For less complicated situations, if/else conditional expressions can make
things very clear. But the example above is still not as clear as the alternative of a full
if/else statement over multiple lines. Seeing all of the logic spread out like this makes
the dense version seem even more complex.

```python
green = my_values.get(‘green’, [”])
if green[0]:
    green = int(green[0])
else:
    green = 0
```
Writing a helper function is the way to go, especially if you need to use this logic
repeatedly.
```python
def get_first_int(values, key, default=0):
    found = values.get(key, [”])
    if found[0]:
        found = int(found[0])
    else:
        found = default
    return found
```
The calling code is much clearer than the complex expression using or and the two-line
version using the if/else expression.
```python
green = get_first_int(my_values, ‘green’)
```
As soon as your expressions get complicated, it’s time to consider splitting them into
smaller pieces and moving logic into helper functions. What you gain in readability
always outweighs what brevity may have afforded you. Don’t let Python’s pithy syntax for
complex expressions get you into a mess like this.

#### 5. Know How to Slice Sequences
Slicing can be extended to any Python class that implements the __getitem__ and __setitem__ special methods.
The basic form of the slicing syntax is somelist[start:end], where start is inclusive and end is exclusive.
```python
a = [‘a’, ‘b’, ‘c’, ‘d’, ‘e’, ‘f’, ‘g’, ‘h’]

print(‘First four:’, a[:4])
print(‘Last four: ‘, a[-4:])
print(‘Middle two:’, a[3:-3])
>>>
First four: [‘a’, ‘b’, ‘c’, ‘d’]
Last four: [‘e’, ‘f’, ‘g’, ‘h’]
Middle two: [‘d’, ‘e’]
```

When slicing from the start of a list, you should leave out the zero index to reduce visual
noise.

assert a[:5] == a[0:5]

When slicing to the end of a list, you should leave out the final index because it’s
redundant.

assert a[5:] == a[5:len(a)]

Using negative numbers for slicing is helpful for doing offsets relative to the end of a list.
All of these forms of slicing would be clear to a new reader of your code. There are no
surprises, and I encourage you to use these variations.
```python
a[:] # [‘a’, ‘b’, ‘c’, ‘d’, ‘e’, ‘f’, ‘g’, ‘h’]
a[:5] # [‘a’, ‘b’, ‘c’, ‘d’, ‘e’]
a[:-1] # [‘a’, ‘b’, ‘c’, ‘d’, ‘e’, ‘f’, ‘g’]
a[4:] # [‘e’, ‘f’, ‘g’, ‘h’]
a[-3:] # [‘f’, ‘g’, ‘h’]
a[2:5] # [‘c’, ‘d’, ‘e’]
a[2:-1] # [‘c’, ‘d’, ‘e’, ‘f’, ‘g’]
a[-3:-1] # [‘f’, ‘g’]
```
Slicing deals properly with start and end indexes that are beyond the boundaries of the
list. That makes it easy for your code to establish a maximum length to consider for an
input sequence.
```python
first_twenty_items = a[:20]
last_twenty_items = a[-20:]
In contrast, accessing the same index directly causes an exception.

a[20]
>>>
IndexError: list index out of range
```

> **Note**
> Beware that indexing a list by a negative variable is one of the few situations in
which you can get surprising results from slicing. For example, the expression
somelist[-n:] will work fine when n is greater than one (e.g.,
somelist[-3:]). **However, when n is zero, the expression somelist[-0:]
will result in a copy of the original list.**


**The result of slicing a list is a whole new list. References to the objects from the original
list are maintained. Modifying the result of slicing won’t affect the original list.**
```python
b = a[4:]
print(‘Before: ’, b)
b[1] = 99
print(‘After: ’, b)
print(‘No change:’, a)
>>>
Before: [‘e’, ‘f’, ‘g’, ‘h’]
After: [‘e’, 99, ‘g’, ‘h’]
No change: [‘a’, ‘b’, ‘c’, ‘d’, ‘e’, ‘f’, ‘g’, ‘h’]
```
* Avoid being verbose: Don’t supply 0 for the start index or the length of the
sequence for the end index.

* Slicing is forgiving of start or end indexes that are out of bounds, making it easy
to express slices on the front or back boundaries of a sequence (like a[:20] or
a[-20:]).

* Assigning to a list slice will replace that range in the original sequence with
what’s referenced even if their lengths are different.


#### 6. Use List Comprehensions Instead of map and filter

Python provides compact syntax for deriving one list from another. These expressions are
called **list comprehensions.** For example, say you want to compute the square of each
number in a list. You can do this by providing the expression for your computation and the
input sequence to loop over.

```python
a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
squares = [x**2 for x in a]
print(squares)
>>>
[1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
```

Unless you’re applying a single-argument function, list comprehensions are clearer than
the map built-in function for simple cases. map requires creating a lambda function for
the computation, which is visually noisy.

```python
squares = map(lambda x: x ** 2, a)
```
Unlike map, list comprehensions let you easily filter items from the input list, removing
corresponding outputs from the result. For example, say you only want to compute the
squares of the numbers that are divisible by 2.
 Here, I do this by adding a conditional expression to the list comprehension after the loop:

```python
even_squares = [x**2 for x in a if x % 2 == 0]
print(even_squares)
>>>
[4, 16, 36, 64, 100]
```

The filter built-in function can be used along with map to achieve the same outcome,
but it is much harder to read.
```python
alt = map(lambda x: x**2, filter(lambda x: x % 2 == 0, a))
assert even_squares == list(alt)
```
Dictionaries and sets have their own equivalents of list comprehensions. These make it
easy to create derivative data structures when writing algorithms.

```python
chile_ranks = {‘ghost’: 1, ‘habanero’: 2, ‘cayenne’: 3}
rank_dict = {rank: name for name, rank in chile_ranks.items()}
chile_len_set = {len(name) for name in rank_dict.values()}
print(rank_dict)
print(chile_len_set)
>>>
{1: ‘ghost’, 2: ‘habanero’, 3: ‘cayenne’}
{8, 5, 7}
```
> **Things to Remember**
* List comprehensions are clearer than the map and filter built-in functions
because they don’t require extra lambda expressions.
* List comprehensions allow you to easily skip items from the input list, a behavior
map doesn’t support without help from filter.
* Dictionaries and sets also support comprehension expressions.

#### 7.Avoid More Than Two Expressions in List Comprehensions

List comprehensions also support multiple levels of looping. For example, say
you want to simplify a matrix (a list containing other lists) into one flat list of all cells.
Here, I do this with a list comprehension by including two for expressions. These
expressions run in the order provided from left to right.

```python
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flat = [x for row in matrix for x in row]
print(flat)
>>>
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```
The example above is simple, readable, and a reasonable usage of multiple loops.

For example, say you want to square the value in each cell of a two-dimensional matrix.
This expression is noisier because of the extra [] characters, but it’s still easy to read.
```python
squared = [[x**2 for x in row] for row in matrix]
print(squared)
>>>
[[1, 4, 9], [16, 25, 36], [49, 64, 81]]
```
If this expression included another loop, the the list comprehension would get so long that
you’d have to split it over multiple lines. This is not recommended. Use normal loop instead.

**The rule of thumb is to avoid using more than two expressions in a list comprehension.
This could be two conditions, two loops, or one condition and one loop. As soon as it gets
more complicated than that, you should use normal if and for statements and write a
helper function**

#### 8. Consider Generator Expressions for Large Comprehensions

The problem with list comprehensions is that they may create a whole new list containing one item for each
value in the input sequence. This is fine for small inputs, but for large inputs this could
consume significant amounts of memory and cause your program to crash.

For example, say you want to read a file and return the number of characters on each line.
Doing this with a list comprehension would require holding the length of every line of the
file in memory. If the file is absolutely enormous or perhaps a never-ending network
socket, list comprehensions are problematic. Here, I use a list comprehension in a way that
can only handle small input values.

```python
value = [len(x) for x in open(‘/tmp/my_file.txt’)]
print(value)
>>>
[100, 57, 15, 1, 12, 75, 5, 86, 89, 11]
```

To solve this, Python provides generator expressions, a generalizations of list
comprehensions and generators. Generator expressions don’t materialize the whole output
sequence when they’re run. Instead, generator expressions evaluate to an iterator that
yields one item at a time from the expression.

**A generator expression is created by putting list-comprehension-like syntax between ()
characters. Here, I use a generator expression that is equivalent to the code above.
However, the generator expression immediately evaluates to an iterator and doesn’t make
any forward progress.**

```python
it = (len(x) for x in open(‘/tmp/my_file.txt’))
print(it)
>>>
<generator object <genexpr> at 0x101b81480>
```
The returned iterator can be advanced one step at a time to produce the next output from
the generator expression as needed (using the next built-in function). Your code can
consume as much of the generator expression as you want without risking a blowup in
memory usage.
```python
print(next(it))
print(next(it))
>>>
100
57
```

Another powerful outcome of generator expressions is that they can be composed together.
Here, I take the iterator returned by the generator expression above and use it as the input
for another generator expression.
```python
roots = ((x, x**0.5) for x in it)
```

Each time I advance this iterator, it will also advance the interior iterator, creating a
domino effect of looping, evaluating conditional expressions, and passing around inputs
and outputs.
```python
print(next(roots))
>>>
(15, 3.872983346207417)
```

Chaining generators like this executes very quickly in Python. When you’re looking for a
way to compose functionality that’s operating on a large stream of input, generator
expressions are the best tool for the job. The only gotcha is that the iterators returned by
generator expressions are stateful, so you must be careful not to use them more than once

> **Things to Remember**

* List comprehensions can cause problems for large inputs by using too much
memory.
* Generator expressions avoid memory issues by producing outputs one at a time as
an iterator.
* Generator expressions can be composed by passing the iterator from one generator
expression into the for subexpression of another.
Generator expressions execute very quickly when chained together.

#### 9. Prefer enumerate Over range

Python provides the enumerate built-in function for addressing this situation.
enumerate wraps any iterator with a lazy generator. This generator yields pairs of the
loop index and the next value from the iterator. The resulting code is much clearer.
```python
for i, flavor in enumerate(flavor_list):
print(‘%d: %s’ % (i + 1, flavor))
>>>
1: vanilla
2: chocolate
3: pecan
4: strawberry
```

You can make this even shorter by specifying the number from which enumerate
should begin counting (1 in this case).
```python
for i, flavor in enumerate(flavor_list, 1):
print(‘%d: %s’ % (i, flavor))
```
> **Things to Remember**


* enumerate provides concise syntax for looping over an iterator and getting the
index of each item from the iterator as you go.
* Prefer enumerate instead of looping over a range and indexing into a sequence.
* You can supply a second parameter to enumerate to specify the number from
which to begin counting (zero is the default).

#### 