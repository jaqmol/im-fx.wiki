# Full Async

IM-FX is built with async in mind. Actions that mutate state can return Promises or other thenables. StateTree will resolve the promise and use the result to change the value of the key-path then.

```javascript
import StateTree from 'im-fx/StateTree';

const loadTodos = url => StateTree.mutate('todos', () => {
  return fetch(url).then(res => res.json());
});
```