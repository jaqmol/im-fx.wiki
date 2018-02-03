Create Facade Higher Order Components

#### `classAttrib([<default-classes>,] <mapping>)`

Create a className string from an optional `<default-classes>` string (like a prefix) and a mapping object, from which every key (string) will be appended as long as it's value evaluates to true.

- `<default-classes>`
An optional string containing all classes that need to always be part of the className attribute.

- `<mapping>`
A JS object literal mapping class-name (keys) to values. All class-names (keys) which's values evaluate to true during a point in time will be appended to the attribute specified.

##### Example

```jsx
import classAttrib from 'im-fx/classAttrib';

<a className={
    classAttrib('my-link', {
      selected: isMyLinkSelected(route)
    })
  }
  ...
```