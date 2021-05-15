This example sorts a DOM element's children in-place. It is fast and doesn't destroy the state (e.g. whether an `<option>` element is selected or not) of items being sorted.

1. In your web application, load sort-array.
    
    a. Import the ECMAScript Module.

    ```js
    import sortArray from './node_modules/sort-array/dist/index.mjs'
    ```

    b. The old-fashioned way (adds `window.sortArray`).

    ```html
    <script nomodule src="./node_modules/sort-array/dist/index.js"></script>
    ```

2. Define this function

    ```js
    function sortElementChildren (el, sortOptions) {
      sortArray([...el.children], sortOptions).map(child => el.appendChild(child))
    }
    ```

3. Sort a DOM element's children, for example the `<li>` children of a `<ul>` element.
  
    ```js
    const ul = document.querySelector('ul')
    sortElementChildren(ul, {
      by: 'textContent',
      order: 'desc'
    })
    ```
