### Readings include

* https://medium.freecodecamp.org/these-are-the-concepts-you-should-know-in-react-js-after-you-learn-the-basics-ee1d2f4b8030

Also the class notes are useful:
* https://github.com/Kevinoh47/class/tree/master/29-routing-and-composition

### Notes

The article begins discussing the lifecycle of react components, and where various methods live in that lifecycle.

We then revisit what a react higher order component is.

A higher-order component is a function that takes a component and returns a new component.

For example, when we call connect, we get back an HOC.

Also a big thing you need to understand is State. Most of the time, it’s important to understand that a state change causes React to trigger a re-render on a component.

The only way we change state is with setState(), an asynchronous function. We need to use callbacks after setState if we want to console.log the new state immediately after calling setState(). 

Another pattern would be passing a function rather than an object to setState(). Passing setState() a function gives us two benefits. The first is it allows us to pass a static copy of current state. The second is that it will queue the setState calls so they run in order.

Lastly, React context allows global state... but this is complicated. It looks to me to be what Redux is exploiting but I am not sure from reading the article.