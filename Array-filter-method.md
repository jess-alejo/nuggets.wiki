Implement the filter method of an array in different languages.  
Given an array with values from 1 to 5, find numbers divisible by 2.

```javascript
// JavaScript
const numbers = [1, 2, 3, 4, 5];
const filtered = numbers.filter((number) => number % 2 == 0);
```

```ruby
# Ruby
numbers = [1, 2, 3, 4, 5]
filtered = numbers.filter { |number| number % 2 == 0 }

# trivia: #filter has siblings
selected = numbers.select { |number| number % 2 == 0 }
found = numbers.find_all { |number| number % 2 == 0 }
```

```c#
// C#
// using System.Linq;
int[] numbers = { 1, 2, 3, 4, 5 };
var filtered = numbers.Where( number => number % 2 == 0 );
```