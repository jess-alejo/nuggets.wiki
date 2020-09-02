Implement the map method of an array in different languages.

```
// C#
// using System.Linq;
int[] numbers = { 1, 2, 3, 4, 5 };
var mapped = numbers.Select( i => i * 2 ).ToArray();
```

```
# Ruby
numbers = [*1..5]
mapped = numbers.map { |i| i * 2 }
```

```
// JavaScript
const numbers = [1, 2, 3, 4, 5];
const mapped = numbers.map((i) => i * 2);
```