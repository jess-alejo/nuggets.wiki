Implement the reduce method in languages I am familiar with.

## Array reduce method

```
// C#
// using System.Linq;
int[] numbers = { 1, 2, 3, 4, 5 };
var sum = numbers.Sum();
```

```
# Ruby
numbers = [*1..5]
sum = numbers.reduce(+:)
```

```
// JavaScript
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((memo, i) => memo + 1);
```