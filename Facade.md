IM-FS Facade Components
-----------------------

#### `Facade.props(<mapping>, <component-func>)`

Create a functional component that takes it's key-path-bindings from it's prop.

- `<mapping>`
A JS object mapping the prop-types to state variable names. Facade will take the value of the props (must be a key-path string), observe the key-path for changes (in state-tree) and render the component if so, providing the values under the variable names specified to the `<component-func>`.

- `<component-func>`
[A functional React component,](https://reactjs.org/docs/components-and-props.html) precisely the (anonymous) rendering function.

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

#### `Facade.state(<mapping>, <component-func>)`

Create a functional component that is directly bound to the key-paths defined in the mapping.

- `<mapping>`
A JS object mapping the key-paths to be observed for changes and render the component if so, providing the values under the variable names specified to the `<component-func>`.

- `<component-func>`
[A functional React component,](https://reactjs.org/docs/components-and-props.html) precisely the (anonymous) rendering function.

```javascript
import React from 'react';
import Facade from 'im-fx/Facade';

export default const Layout = Facade.state({
    'app.route': 'route'
  },
  ({ route }) => (
    <main>
      ...
    </main>
  )
);
```