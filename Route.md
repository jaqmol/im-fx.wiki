Routing

#### `Route.init([<state-tree-name>,] <keyPath>)`

Initialise and returns a `<SpecificRoute>` for your app. The `<state-tree-name>` argument is optional. If omitted the `main` state-tree instance is used. The `<keyPath>` argument is mandatory. It points to the where the route will be stored in the state-tree.

##### Example

```javascript
import Route from './im-fx/Route';

const TodoRoute = Route.init('data.route');

TodoRoute('/all', 'all-todos');
TodoRoute('/completed', 'completed');
TodoRoute('/open', 'open');
TodoRoute('/edit/:todoId', 'edit');
```

#### `SpecificRoute(<description>, <identifier>)`

Create a routing endpoint. The `<description>` pattern describes how you want your route to look like and which parameters it should take. [See RouteParser for syntax-documentation.](https://www.npmjs.com/package/route-parser#what-can-i-use-in-my-routes)