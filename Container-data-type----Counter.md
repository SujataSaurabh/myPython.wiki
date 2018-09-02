ref: [Reference for Counter datatypes](https://pymotw.com/2/collections/counter.html#accessing-counts)

# Counter datatype 

It keeps track of how many times equivalent values are added.  

**Initialization**

It supports 3 types of initialization -- 

`import collections`

1. `print collections.Counter(['a', 'b', 'c', 'a', 'b', 'b'])`

2. `print collections.Counter({'a':2, 'b':3, 'c':1})`

3. `print collections.Counter(a=2, b=3, c=1)`

***

An empty Counter can be constructed with no arguments and populated via the update() method.

`import collections`

`c = collections.Counter()`

`print 'Initial :', c`


1. `c.update('abcdaab')`

`print 'Sequence:', c`


2. `c.update({'a':1, 'd':5})`

`print 'Dict    :', c`

***
`$ python collections_counter_update.py`

`Initial : Counter()`

`Sequence: Counter({'a': 3, 'b': 2, 'c': 1, 'd': 1})`

`Dict    : Counter({'d': 6, 'a': 4, 'b': 2, 'c': 1})`

***
**Accessing counts**

Once a Counter is populated, its values can be retrieved using the dictionary API.

`import collections`

`c = collections.Counter('abcdaab')`

`for letter in 'abcde':`

   ` print '%s : %d' % (letter, c[letter])`
