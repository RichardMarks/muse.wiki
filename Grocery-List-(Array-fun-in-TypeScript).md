Building an array of items quickly:

```typescript

type GroceryItem = {
  id: number;
  name: string;
}

const groceryList: string = 'meat cheese lettuce potatoes milk bread eggs onions chips salsa';

const groceries: string[] = groceryList.split(' ');

const producer = (_: never, id: number): GroceryItem => ({ id, name: groceries[id] });

const items: GroceryItem[] = Array.from({ length: 10 }, producer);
```

Index|id|name
----|----|----
0|0|meat
1|1|cheese
2|2|lettuce
3|3|potatoes
4|4|milk
5|5|bread
6|6|eggs
7|7|onions
8|8|chips
9|9|salsa

## Bonus: in JavaScript

```js
"use strict";

const groceryList = 'meat cheese lettuce potatoes milk bread eggs onions chips salsa';

const groceries = groceryList.split(' ');

const producer = (_, id) => ({ id, name: groceries[id] });

const items = Array.from({ length: 10 }, producer);
```
