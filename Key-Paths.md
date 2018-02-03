#### Considering the following state tree:

```javascript
{
  chordata: {
    vertebrata: {
      amphibians: [/* ... */],
      reptiles: [/* ... */],
      birds: [/* ... */],
      mammals: [/* ... */]
    }
  }
}
```

#### The key-paths are as follows:

- `amphibians` -> `chordata.vertebrata.amphibians`
- `reptiles ` -> `chordata.vertebrata.reptiles`
- `birds` -> `chordata.vertebrata.birds`
- `mammals` -> `chordata.vertebrata.mammals`

#### Expressed in JS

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

StateTree.observe('chordata.vertebrata.amphibians', amphibians => {
  // do something with <amphibians>
});

const newReptilesList = [/* ... */];
StateTree.mutate('chordata.vertebrata.reptiles', newReptilesList);

StateTree.mutate('chordata.vertebrata.birds', currentBirdsList => {
  return currentBirdsList.map(/* ... */);
});

const currentMammelsList = StateTree.value('chordata.vertebrata.mammals');
```