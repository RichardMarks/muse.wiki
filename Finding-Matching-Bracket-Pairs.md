# Finding Matching Bracket Pairs

Given a set of opening and closing bracket indices, and the length of the string, find all the matching index pairings and print out the pairs.

- Assume Brackets may be nested.
- Assume that brackets are equally matched.

```js
const n=20
const open=[2, 3, 8, 17]
const close=[6, 13, 14, 19]
const s=[]
const p=[]
for (let i=0;i<n;i++) {
  if (open.includes(i)) {
    s.push(i)
  } else if (close.includes(i)) {
    p.push([s.pop(), i])
  }
}
console.log(p)
```