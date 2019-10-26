```js
function sortChildren (el, sortOptions) {
  sortArray([...el.children], sortOptions).map(child => el.appendChild(child))
}
```

```
sortChildren($('ul'), {
  by: 'textContent',
  order: 'desc'
})
```
