# Arrays

When talking about Array as a data structure in general (not in PHP), note that arrays:

* can contain any type of data (numbers, strings, objects, other arrays...)
* have a fixed size (they can't grow)
* have random access, meaning we use indexes to access any element at constant 
  time O(1), which is really fast

Typical operations which can be done on arrays in general are:

* **get**(index) – get value at specified index, which is O(1) constant time operation 
  (because of random access feature)
* **set**(index, value) – set specified value at specified index, overwriting existing value if present, 
  which is again O(1) operation
* **insert**(index, value) – insert specified value at specified index while preserving other values if 
  present. Existing values are moved up in array, which is O(n) linear operation
* **delete**(index) – delete item at specified index while preserving other values if present. 
  Existing values are moved down in array, which is also O(n) operation

Arrays in PHP are actually an ordered map. It can be treated as an array or a dictionary 
and even other data types (more on this in PHP manual: 
http://php.net/manual/en/language.types.array.php). They are really flexible, they don’t have 
fixed length, but all that comes with a price of overhead (they use more memory than 
traditional arrays).

To cope with additional overhead, we could use SplFixedArray which is of fixed length 
and allows faster array implementation.

For the testing purposes we have implemented a FixedArray abstraction class which 
is based on SplFixedArray. In this FixedArray we only allow typical operations mentioned earlier.

You can find it in https://github.com/cicnavi/alg-ds-php/blob/master/src/DataStructures/Arrays/FixedArray.php,
and the tests here: https://github.com/cicnavi/alg-ds-php/blob/master/tests/DataStructures/Arrays/FixedArrayTest.php

Note that the original SplFixedArray class has a setSize() method 
(http://php.net/manual/en/splfixedarray.setsize.php) which allows to change the size of an array.
We have purposely omitted such option to keep the array fixed in capacity. 
