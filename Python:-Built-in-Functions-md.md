# For 3.6

https://docs.python.org/3/library/functions.html



## Dealing with iterables and collections


[**all** (iterable)](https://docs.python.org/3.6/library/functions.html#all)

Return True if all elements of the iterable are true (or if the iterable is empty). 

[**any** (iterable)](https://docs.python.org/3.6/library/functions.html#any)

Return True if any element of the iterable is true. If the iterable is empty, return False. 

[class **bytearray** ([source[, encoding[, errors]]])  ](https://docs.python.org/3.6/library/functions.html#bytearray)

Return a new array of bytes. The bytearray class is a mutable sequence of integers in the range 0 <= x < 256. The optional source parameter can be used to initialize the array in a few different ways …

[class **dict** (**kwarg)  ](https://docs.python.org/3.6/library/functions.html#func-dict)

[class **dict** (mapping, **kwarg)  ](https://docs.python.org/3.6/library/functions.html#func-dict)

[class **dict** (iterable, **kwarg)  ](https://docs.python.org/3.6/library/functions.html#func-dict)

Create a new dictionary. The dict object is the dictionary class. See dict and Mapping Types — dict for documentation about this class.
For other containers see the built-in list, set, and tuple classes, as well as the collections module.

[**enumerate** (iterable, start=0)  ](https://docs.python.org/3.6/library/functions.html#enumerate)

Return an enumerate object. iterable must be a sequence, an iterator, or some other object which supports iteration. The __next__() method of the iterator returned by enumerate() returns a tuple containing a count (from start which defaults to 0) and the values obtained from iterating over iterable.

[**filter** (function, iterable)  ](https://docs.python.org/3.6/library/functions.html#filter)

Construct an iterator from those elements of iterable for which function returns true. 
Note that filter(function, iterable) is equivalent to the generator expression (item for item in iterable if function(item)) if function is not None and (item for item in iterable if item) if function is None.

[class **frozenset** ([iterable])  ](https://docs.python.org/3.6/library/functions.html#frozenset)

Return a new frozenset object, optionally with elements taken from iterable. frozenset is a built-in class. See frozenset and Set Types — set, frozenset for documentation about this class.

[**iter** (object[, sentinel])  ](https://docs.python.org/3.6/library/functions.html#iter)

Return an iterator object. The first argument is interpreted very differently depending on the presence of the second argument. Without a second argument, object must be a collection object which supports the iteration protocol (the __iter__() method), or it must support the sequence protocol (the __getitem__() method with integer arguments starting at 0). If it does not support either of those protocols, TypeError is raised. If the second argument, sentinel, is given, then object must be a callable object. The iterator created in this case will call object with no arguments for each call to its __next__() method; if the value returned is equal to sentinel, StopIteration will be raised, otherwise the value will be returned.
See also Iterator Types.
One useful application of the second form of iter() is to read lines of a file until a certain line is reached. 

[**len** (s)  ](https://docs.python.org/3.6/library/functions.html#len)

Return the length (the number of items) of an object. The argument may be a sequence (such as a string, bytes, tuple, list, or range) or a collection (such as a dictionary, set, or frozen set).

[class **list** ([iterable])  ](https://docs.python.org/3.6/library/functions.html#list)

Rather than being a function, list is actually a mutable sequence type, as documented in Lists and Sequence Types — list, tuple, range.

[**map** (function, iterable, …)  ](https://docs.python.org/3.6/library/functions.html#map)

Return an iterator that applies function to every item of iterable, yielding the results. If additional iterable arguments are passed, function must take that many arguments and is applied to the items from all iterables in parallel. With multiple iterables, the iterator stops when the shortest iterable is exhausted. For cases where the function inputs are already arranged into argument tuples, see itertools.starmap().

[**max** (iterable, *[, key, default])  ](https://docs.python.org/3.6/library/functions.html#max)

[**max** (arg1, arg2, *args[, key])  ](https://docs.python.org/3.6/library/functions.html#max)

Return the largest item in an iterable or the largest of two or more arguments. The key argument specifies a one-argument ordering function like that used for list.sort()

[**min** (iterable, *[, key, default])  ](https://docs.python.org/3.6/library/functions.html#min)

[**min** (arg1, arg2, *args[, key])  ](https://docs.python.org/3.6/library/functions.html#min)

Return the smallest item in an iterable or the smallest of two or more arguments.

[**next** (iterator[, default])  ](https://docs.python.org/3.6/library/functions.html#next)

Retrieve the next item from the iterator by calling its __next__() method. If default is given, it is returned if the iterator is exhausted, otherwise StopIteration is raised.

[**range** (stop)  ](https://docs.python.org/3.6/library/functions.html#range)

[**range** (start, stop[, step])  ](https://docs.python.org/3.6/library/functions.html#range)

Rather than being a function, range is actually an immutable sequence type, as documented in Ranges and Sequence Types — list, tuple, range.

[**reversed** (seq)  ](https://docs.python.org/3.6/library/functions.html#reversed)

Return a reverse iterator. seq must be an object which has a __reversed__() method or supports the sequence protocol (the __len__() method and the __getitem__() method with integer arguments starting at 0).

[**sorted** (iterable, *, key=None, reverse=False)  ](https://docs.python.org/3.6/library/functions.html#sorted)

Return a new sorted list from the items in iterable.
key specifies a function of one argument that is used to extract a comparison key from each list element: key=str.lower. The default value is None (compare the elements directly).

[class **slice** (stop)  ](https://docs.python.org/3.6/library/functions.html#slice)

[class **slice** (start, stop[, step])  ](https://docs.python.org/3.6/library/functions.html#slice)

Return a slice object representing the set of indices specified by range(start, stop, step). Slice objects are also generated when extended indexing syntax is used. For example: a[start:stop:step] or a[start:stop, i]. See itertools.islice() for an alternate version that returns an iterator.

[**sum** (iterable[, start])  ](https://docs.python.org/3.6/library/functions.html#sum)

Sums start and the items of an iterable from left to right and returns the total. start defaults to 0. The iterable’s items are normally numbers, and the start value is not allowed to be a string.

[**tuple** ([iterable])  ](https://docs.python.org/3.6/library/functions.html#tuple)

Rather than being a function, tuple is actually an immutable sequence type, as documented in Tuples and Sequence Types — list, tuple, range.

[**zip** (*iterables)  ](https://docs.python.org/3.6/library/functions.html#zip)

Make an iterator that aggregates elements from each of the iterables.
Returns an iterator of tuples, where the i-th tuple contains the i-th element from each of the argument sequences or iterables. The iterator stops when the shortest input iterable is exhausted. With a single iterable argument, it returns an iterator of 1-tuples. With no arguments, it returns an empty iterator. x2, y2 = zip(*zip(x, y)) - zip-unzip (all args are lists)

