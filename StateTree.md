IM-FS Immutable State Tree
--------------------------

# Static Methods

#### `StateTree.init([<name>,] <initObject>)`

Initialis a state tree. The `<name>` argument is optional. If omitted the `main` state-tree instance is initialised. The `<initObject>` must be a JavaScript object literal. Internally state-tree keeps an ImmutableJS map.

```javascript
StateTree.init({
  chordata: {
    vertebrata: {
      amphibians: [/* ... */],
      reptiles: [/* ... */],
      birds: [/* ... */],
      mammals: [/* ... */]
    }
  }
});
```

## Concerning singularity of state trees 

A single state tree per app is considered best practice. Thus the following static API is recommended.

#### `StateTree.value(<keyPath>)`

Returns the value @ `<keyPath>` in `main` state-tree instance. [-> See instance method](#statetreeinstancevaluekeypath)

#### `StateTree.mutate(<keyPath>, <value>|<callback>)`

Mutates the value @ `<keyPath>` in `main` state-tree instance. [-> See instance method](#statetreeinstancemutatekeypath-valuecallback)

#### `StateTree.observe(<keyPath>, <callback>)`

Observe value @ `<keyPath>` for changes in `main` state-tree instance. [-> See instance method](#statetreeinstanceobservekeypath-callback)

#### `StateTree.get(<name>)`

Return state-tree instance for `<name>`.

#### `StateTree.NOT_FOUND`

Constant symbol returned in case value could not be found at a key-path.

# Instance Methods

Though a single state tree per app is considered best practice, there might be requirements with other necessities.

#### `<stateTreeInstance>.value(<keyPath>)`

Returns the value found @ `<keyPath>`.

```javascript
const currentMammelsList = StateTree.value('chordata.vertebrata.mammals');
```

#### `<stateTreeInstance>.mutate(<keyPath>, <value>|<callback>)`

Mutates the value @ `<keyPath>`. Use `<value>` for direct mutation. Use `<callback>` for in-place selective mapping, reduction or async mutation.

```javascript
const newReptilesList = [/* ... */];
StateTree.mutate('chordata.vertebrata.reptiles', newReptilesList);

StateTree.mutate('chordata.vertebrata.birds', currentBirdsList => {
  return currentBirdsList.map(/* ... */);
});
```

#### `<stateTreeInstance>.observe(<keyPath>, <callback>)`

Observe value @ `<keyPath>` for changes.

```javascript
StateTree.observe('chordata.vertebrata.amphibians', amphibians => {
  // do something with <amphibians>
});
```