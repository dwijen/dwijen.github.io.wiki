## Effective Python


1. Don’t check for empty values (like [] or '') by checking the length (if
len(somelist) == 0). Use if not somelist and assume empty values
implicitly evaluate to False.

1. The same thing goes for non-empty values (like [1] or 'hi'). The statement if
somelist is implicitly True for non-empty values.

1. Say you want to write some random binary data to a file. In Python 2, this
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