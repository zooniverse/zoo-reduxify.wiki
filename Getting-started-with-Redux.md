## Getting started with Redux

We're using Redux as our app state management framework in this repository.

### Tutorials and guides

Including guides on integrating with React

- [List of Redux tutorials](https://github.com/markerikson/react-redux-links/blob/master/redux-tutorials.md)
- [Official binding library for React](https://github.com/reactjs/react-redux)

### Gotchas

Common gotchas that you should note: 

- State should not be directly mutated in a reducer. Use `Object.assign()` or [spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator) (will need polyfill).
- Should you rely on state in redux actions (i.e. using `store.getState()` in an action)? Probably not. Redux creator [thinks it's an anti-pattern](https://stackoverflow.com/questions/35667249/accessing-redux-state-in-an-action-creator/35674575#35674575), but there can be exceptions.

### Middlewares and async

- Actions can be synchronous or asynchronous
- Redux doesn't prescribe how to do async actions, so middlewares like redux-thunk help make it easier to write async actions without having to do anything special. [Read more about why middlewares are used.](https://stackoverflow.com/questions/35411423/how-to-dispatch-a-redux-action-with-a-timeout/35415559#35415559)
- A thunk is a function that can return a function.
- Redux actions with thunk middleware can return a promise.
- Async actions should be explicitly declared including success and failure actions.

### Reducing boilerplate
- [Ducks](https://github.com/erikras/ducks-modular-redux) is a proposed convention for combining all actions and reducers into one file per module.
- Even moving all into one file per module, there is still a lot of boilerplate verbosity. Two promising looking libraries that may help reduce boilerplate even more: [redux-ducks](https://github.com/PlatziDev/redux-duck) and [extensible-ducks](https://github.com/investtools/extensible-duck)

### Testing

Unit testing is done with enzyme and mocha, however, testing connected components will need some additional tools:

- [redux-mock-store](https://github.com/arnaudbenard/redux-mock-store) can be used to test async action creators and middleware
- [redux-duck-test](https://github.com/PlatziDev/redux-duck-test) adds helper functions to test ducks. 
- [Example integration tests](https://engineering.classdojo.com/blog/2017/01/12/integration-testing-react-redux/) with redux. 
- Testing a redux connected component requires exporting both the component and a default export of the connected component. Then, import the component for unit tests of what is rendered or the connected component to test the connected redux store or for integration testing. [Read more](http://redux.js.org/docs/recipes/WritingTests.html#connected-components) in the redux docs. 