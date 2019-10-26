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
    function sortChildren (el, sortOptions) {
      sortArray([...el.children], sortOptions).map(child => el.appendChild(child))
    }
    ```

3. Sort a DOM element
  
    ```
    sortChildren($('ul'), {
      by: 'textContent',
      order: 'desc'
    })
    ```
