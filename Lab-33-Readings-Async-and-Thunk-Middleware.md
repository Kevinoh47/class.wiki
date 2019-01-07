## Readings include:
https://redux.js.org/advanced/async-actions
https://alligator.io/redux/redux-thunk/
https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8
https://www.youtube.com/watch?v=6g3g0Q_XVb4
https://github.com/reduxjs/redux-thunk

### This is interesting:
https://stackoverflow.com/questions/34570758/why-do-we-need-middleware-for-async-flow-in-redux

Also the class notes provide a useful introduction to thunk middleware:
https://github.com/codefellows-seattle-javascript-401n7/class/tree/master/33-remote-apis
## Notes

A useful summary of the problem in the alligator.io article: 

> By default actions in Redux are dispatched synchronously, which is a problem for any non-trivial app that needs to communicate with an external API or perform side effects. Thankfully though, Redux allows for middleware that sits between an action being dispatched and the action reaching the reducers. There are two very popular middleware libraries that allow for side effects and asynchronous actions: Redux Thunk and Redux Saga. 

And a summary of the solution:

> Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object. That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed. ... a thunk is a concept in programming where a function is used to delay the evaluation/calculation of an operation.

...
> The most common use-case for Redux Thunk is for communicating asynchronously with an external API to retrieve or save data. Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external API.