IM-FS Immutable State Tree
--------------------------

#### `StateTree.init([<name>,] <initObject>)`

Initialis a state tree. The `<name>` argument is optional. If omitted the `main` state-tree instance is initialised. The `<initObject>` must be a JavaScript object literal. Internally state-tree keeps an ImmutableJS map.

#### `StateTree.value(<keyPath>)`

Returns the value found @ `<keyPath>`.

#### `StateTree.mutate(<keyPath>, <value>|<callback>)`

Mutates the value found @ `<keyPath>`. Use `<value>` for direct mutation. Use `<callback>` for in-place selective mapping, reduction or async mutation.

#### `StateTree.observe(<keyPath>, <callback>)`

#### `StateTree.get(<name>)`

#### `StateTree.NOT_FOUND`

#### `<stateTreeInstance>.value(<keyPath>)`

#### `<stateTreeInstance>.mutate(<keyPath>, <value>|<callback>)`

#### `<stateTreeInstance>.observe(<keyPath>, <callback>)`