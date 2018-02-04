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

Create a routing endpoint. Both `<description>` and `<identifier>` are mandatory.

The `<description>` pattern describes how you want your route to look like and which parameters it should take. [See RouteParser for syntax-documentation.](https://www.npmjs.com/package/route-parser#what-can-i-use-in-my-routes)

The `<identifier>` is the route's reference name.

##### Example

```javascript
TodoRoute('/edit/:todoId', 'edit');
```

#### `Route.link(<identifier>, <params>)`

Returns a client-side route link (string). The `<identifier>` must refer to a link that was previously created with `<SpecificRoute(...)>`. The `<params>` argument is a JS object literal mapping route-parameters to values.

##### Example

```javascript
const linkString = Route.link('edit', { todoId: /* some togo's ID */ });
```



