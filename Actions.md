# Actions

Actions are functions that mutate the StateTree or perform non-state-tree-related operations.

```javascript
import StateTree from 'im-fx/StateTree';
import { List } from 'immutable';

export const loadTodos = url => StateTree.mutate('todos', () => {
  return fetch(url).then(res => List.of(res.json()));
});

export const updateTodo = updatedItem => StateTree.mutate('todos', todos => {
  return todos.map(aTodo => {
    if (aTodo.id === updatedItem.id) return updatedItem;
    return aTodo;
  });
});
```

Actions can be organised react-redux-style in a folder "actions" in your project structure and/or are part of a component.

Actions can be asynchronous if the a mutation callback is used and the return value is a Promise or other thenable.