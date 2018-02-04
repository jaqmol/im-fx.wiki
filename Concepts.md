If you're coming from React-Redux, it'll be easy to wrap your mind around IM-FX concepts. IM-FX's fulcrum is to be as minimal an extension to React as possible, while covering all the aspects needed to become fully functional, in the sense of functional programming and functional requirements to write full-featured apps.

## Axioms

1. You don't want to mess around with component-local state, because it's hard to keep track of state-interdependencies.
2. You want to program in functional style because it forces you to decompose your requirements in a manageable way.
3. You want your results to be robust, cheap to maintain, easy to extend and understand.

## How does it compare?

IM-FX is comparable to react-redux. Except without the reducers, cumbersome container components are replaced by Facade (a take on React's higher order components) and Async is integrated cleanly via (async/await) Promises. IM-FX gives you freedom in how you want to organise your project. A classic component structure is as feasible as a react-redux project structure.

## Immutable State Tree

All state is neatly centralised in an immutable state tree (based on ImmutableJS). With IM-FX you initialise it with a JS object literal, that at the same time functions as a reminder for the state tree structure you choose (in crass contrast to redux).
[-> StateTree](StateTree)

## Facade Components,

are functional React components that directly bind to state tree values via key-paths. This bindings are read-only on purpose. To mutate state, actions are used. [-> Facade](Facade)

## Key-Paths

Getting, mutating and observing collections in your state tree is done via key-paths. A sequence of property names connected by dots, similar to how you would access them in object oriented fashion. [-> Key Paths](Key-Paths)

## Actions,

are functions that mutate the state tree. In a redux-style structure you'd collect all actions in a file or under a directory "actions". In a components-style structure a component contains a file "actions". [-> Actions](Actions)

## Immutability,

helps with keeping your app's state consistent, greatly simplifies change observation. IM-FX uses [ImmutableJS](https://facebook.github.io/immutable-js/) collections for this purpose. Use the [DataModel](DataModel) base class for leaf node access.