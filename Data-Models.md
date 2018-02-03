# Data Models

In order to streamline usage of immutable state data, leaf nodes should be expressed as data models, not as (ImmutableJS) maps.

```javascript
import DataModel from 'im-fx/DataModel';
export const TodoItem = DataModel('text', 'isCompleted', 'creationData', 'dueDate');

// Instantiation
const todo = new TodoItem({
  text: 'Buy bananas',
  isCompleted: false,
  creationDate: Date.now(),
  dueDate: Date.now() + (1000 * 60 * 60 * 24)
});
```