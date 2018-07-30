Custom elements can use other custom elements.

```html
<todo-list>
    <todo-item>Item 1</todo-item>
    <todo-item>Item 2</todo-item>
    <todo-item>Item 3</todo-item>
    <todo-item>Item 4</todo-item>
</todo-list>
```

Since the element in a child, you can access the element from the query selector

```js
this.shadowRoot.querySelectorAll('todo-item');
```