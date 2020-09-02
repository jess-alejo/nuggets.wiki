Implement the map method of an array in different languages.

```javascript
// JavaScript
const numbers = [1, 2, 3, 4, 5];
const mapped = numbers.map((number) => number * 2);
```

```ruby
# Ruby
numbers = [1, 2, 3, 4, 5]
mapped = numbers.map { |number| number * 2 }

# trivia: #map has a twin #collect :D
collected = numbers.collect { |number| number * 2 }
```

```c#
// C#
// using System.Linq;
int[] numbers = { 1, 2, 3, 4, 5 };
var mapped = numbers.Select( number => number * 2 ).ToArray();
```

