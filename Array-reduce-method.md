Implement the reduce method in different languages.  
Given an array with values from 1 to 5, find the product of all numbers.

```javascript
// JavaScript
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((accumulator, number) => accumulator * number);
```

```ruby
# Ruby
numbers = [1, 2, 3, 4, 5]
sum = numbers.inject { |accumulator, number|, accumulator * number }

# trivia: #inject and #reduce are synonymous, and has a shorthand syntax
reduced = numbers.reduce(:*)
```

```c#
// C#
// using System.Linq;
int[] numbers = { 1, 2, 3, 4, 5 };
var sum = numbers.Aggregate((accumulator, number) => accumulator * number);
```