1. Load sort-array 
    
    a. From an ECMAScript Module

    ```
    import sortArray from './node_modules/sort-array/dist/index.mjs'
    ```

    b. The old-fashioned way

    ```
    import sortArray from './node_modules/sort-array/dist/index.mjs'
    ```

2. Define this function

    ```js
    function sortElementChildren (el, sortOptions) {
      sortArray([...el.children], sortOptions).map(child => el.appendChild(child))
    }
    ```

3. Sort a DOM elements children
  
    ```
    sortElementChildren($('ul'), {
      by: 'textContent',
      order: 'desc'
    })
    ```
