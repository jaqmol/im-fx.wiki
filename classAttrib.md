Create Facade Higher Order Components

#### `classAttrib(<mapping>, <component-func>)`

Create a functional component that takes it's key-path-bindings from it's prop.

- `<mapping>`
A JS object mapping the prop-types to state variable names. Facade will take the value of the props (must be a key-path string), observe the key-path for changes (in state-tree) and render the component if so, providing the values under the variable names specified to the `<component-func>`.

- `<component-func>`
[A functional React component,](https://reactjs.org/docs/components-and-props.html) precisely the (anonymous) rendering function.

```jsx
import classAttrib from 'im-fx/classAttrib';

<a className={
    classAttrib('my-link', {
      selected: isMyLinkSelected(route)
    })
  }
  ...
```