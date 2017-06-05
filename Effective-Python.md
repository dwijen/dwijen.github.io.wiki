## Effective Python


#### 1. Don’t check for empty values (like [] or '') by checking the length (if
len(somelist) == 0). Use if not somelist and assume empty values
implicitly evaluate to False.

#### 1. The same thing goes for non-empty values (like [1] or 'hi'). The statement if
somelist is implicitly True for non-empty values.

#### 1. Say you want to write some random binary data to a file. In Python 2, this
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


#### 1. Write Helper Functions Instead of Complex Expressions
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