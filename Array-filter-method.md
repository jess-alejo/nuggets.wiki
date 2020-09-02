Implement the filter method of an array in different languages.  
Given an array with values from 1 to 5, find numbers divisible by 2.

```
// C#
// using System.Linq;
int[] numbers = { 1, 2, 3, 4, 5 };
var filtered = numbers.Where( number => number % 2 == 0 );
```

```
# Ruby
numbers = [1, 2, 3, 4, 5]
filtered = numbers.select { |number| number % 2 == 0 }
```

```
// JavaScript
const numbers = [1, 2, 3, 4, 5];
const filtered = numbers.filter((number) => number % 2 == 0);
```