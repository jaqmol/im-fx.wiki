IM-FS Facade Components
-----------------------

# Static Methods

#### `Facade.props(`
#### `    <keyPath-stateProps-mapping>,`
#### `    <React-component-function>`
#### `)`

Create a functional component that takes it's key-path-bindings from it's pro-types:

```javascript
import React from 'react';
import Facade from 'im-fx/Facade';
import PropTypes from 'prop-types';

export default const TodoList = Facade.props({
    allTodoItemsKeyPath: 'allTodos',
    selectedTodoItemKeyPath: 'selectedTodoItem'
  },
  ({ allTodos, selectedTodoItem }) => (
    <li>
      ...
    </li>
  )
);
TodoList.propTypes = {
  allTodoItemsKeyPath: PropTypes.string,
  selectedTodoItemKeyPath: PropTypes.string
};
```

##### Actual state tree binding happens when comp is used:

```html
<TodoList allTodoItemsKeyPath="user.data.todos"
          selectedTodoItemKeyPath="user.selection"/>
```