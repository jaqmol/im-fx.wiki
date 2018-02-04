This routing implementation does NOT use the history API (as to it's questionable implications on user-privacy - additionally front-end-routing must not be over-engineered). Instead `location.hash` is used, thus the browsing history stays the browser's business and `Route` implementation can be as simple as possible.

# Creating and using routes

#### `Route.init([<state-tree-name>,] <keyPath>)`

Initialise and returns a `<SpecificRoute>` for your app. The `<state-tree-name>` argument is optional. If omitted the `main` state-tree instance is used. The `<keyPath>` argument is mandatory. It points to where the route will be stored in the state-tree.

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

```jsx
<a href={ Route.link('edit', { todoId: /* some togo's ID */ }) }>Edit Todo</a>

// Or navigate to the link immediately via JS:
location.hash = Route.link('edit', { todoId: /* some togo's ID */ });
```

# Binding to routes / observing route changes

The `<keyPath` used in `Route.init(<keyPath>)` will be updated on route-changes. The value will be a `<RouteState>` instance:

```javascript
class RouteState {
  id: <IdentifierString>
  params: <RouteParams>
}
```

`<id>` is the `<identifier>` provided to the `SpecificRoute(...)`. `<params>` is a JS object literal mapping parameter-names to values.

To have a [Facade](Facade) component re-rendered on route-change, bind it to the state-tree `<keyPath>` specified in `Route.init(<keyPath>)`.

Observe route-changes for other purposes with [`StateTree.observe(...)`](StateTree#statetreeobservekeypath-callback).