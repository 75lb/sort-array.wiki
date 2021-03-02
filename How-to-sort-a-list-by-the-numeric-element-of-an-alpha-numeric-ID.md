_This Wiki page is a work in progress_ 


```js
sortArray(arr, {
  by: 'numeric',
  computed: {
    numeric: item => {
      const matches = item.id.match(/\d+/)
      if (matches) {
        return Number(matches[0])
      } else {
        return 0
      }
    }
  }
})
```