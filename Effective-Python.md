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


#### 6.