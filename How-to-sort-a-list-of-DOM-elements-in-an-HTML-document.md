1. Load sort-array
    
    a. From an ECMAScript Module

    ```js
    import sortArray from './node_modules/sort-array/dist/index.mjs'
    ```

    b. The old-fashioned way (adds `window.sortArray`)

    ```html
    <script nomodule src="./node_modules/sort-array/dist/index.js"></script>
    ```

2. Define this function

    ```js
    function sortElementChildren (el, sortOptions) {
      sortArray([...el.children], sortOptions).map(child => el.appendChild(child))
    }
    ```

3. Sort a DOM elements children
  
    ```js
    sortElementChildren($('ul'), {
      by: 'textContent',
      order: 'desc'
    })
    ```
