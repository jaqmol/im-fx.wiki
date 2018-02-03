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