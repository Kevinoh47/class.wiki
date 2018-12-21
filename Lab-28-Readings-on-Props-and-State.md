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
React components should manage their own internals, so that they can be fully encapsulated. To make this happen, **State** is added to the component. State is fully private and managed by the component. 

To add state to a React component, the component must be created as a class.  The class must extend React.Component and contain a constructor that takes an input parameter of props, calls the base constructor super('props'), and sets this.state to some aspect of the props that were passed in, like so:

`constructor(props) {`
    `super(props);`
    `this.state = {date: new Date()};`
  `}`

The only place where this.state can be assigned is inside the constructor.

Also inside the class should be a single Render() function call, that issues a return statement that uses state. 

To manage resources used by components efficiently, React includes methods to mount and unmount resources as the component is used. So if a component uses a timer, that timer is created and destroyed in the lifecycle of the component. The componentDidMount() method runs after the component output has been rendered to the DOM, and can be used for such things as setting up a timer. The timer would later be destroyed with the componentWillUnmount() method. If a component with this method is removed from the DOM, React calls the componentWillUnmount()lifecycle method.








