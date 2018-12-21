## Readings Include:
https://css-tricks.com/understanding-react-setstate/
https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108
https://reactjs.org/docs/handling-events.html
https://reactjs.org/docs/forms.html
https://reactjs.org/docs/state-and-lifecycle.html
https://reactjs.org/docs/components-and-props.html

## Notes on Reading

### Components and Props
Here is a big idea that I hadn't quite grokked before the readings: 

"Conceptually, components are like JavaScript functions. They accept arbitrary inputs (called “props”) and return React elements describing what should appear on the screen." 

Basically, a function that takes an input of single “props” (properties) object argument with data and returns a React element is a React component.  Such functions are called “function components” because they are literally JavaScript functions.

However, a React Component can also be created using the class syntax. 

Component names should always be started with a capital letter, otherwise, React treats the tag as a DOM tag. For example, <div /> represents an HTML div tag, but <Welcome /> represents a component.

When the react engine sees an element representing a user-defined component, it passes JSX attributes to this component as a single object, and considers this a "prop". 

Here is an example of React Component and  a prop that can be pushed to it:

`function Welcome(props) {`
  `return <h1>Hello, {props.name}</h1>;`
`}`

`const element = <Welcome name="Sara" />;`

`ReactDOM.render(`
  `element,`
  `document.getElementById('root')`
`);`

React processes this code in the following manner:

1. The ReactDOM.render() method is called with the <Welcome name="Sara" /> element.
2. React calls the Welcome component with {name: 'Sara'} as the props.
3. The Welcome component returns a `<h1>Hello, Sara</h1>` element as the result.
4. React DOM efficiently updates the DOM to match `<h1>Hello, Sara</h1>`.

### State
React components should manage their own internals, so that they can be fully encapsulated. To make this happen, **State** is added to the component. State is fully private and managed by the component. To add state to a React component, the component must be created as a class. The class must extend React.Component. Inside it should be a single Render() function call. Inside should be a return statement that includes the body of the previous function(if you are converting a function component to a class component). Finally, the props reference needs to be "this.props..." rather than just "props..." 








