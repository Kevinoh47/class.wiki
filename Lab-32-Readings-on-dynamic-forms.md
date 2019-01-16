## Demo Sandboxes:
* https://codesandbox.io/s/l988k9x8n9
* https://codesandbox.io/s/0q6wq20p20

## Class 32 Videos
* https://www.youtube.com/watch?v=Zv1uD0Wuotk&t=0s&index=59&list=PLVngfM2hsbi-byGyXDPSaTHPu2GtQKKs1
* https://www.youtube.com/watch?v=PSL7okU9T6I&t=0s&list=PLVngfM2hsbi-byGyXDPSaTHPu2GtQKKs1&index=61
* https://www.youtube.com/channel/UCteDoxKKIhLSegoAmbmSkYQ

## Readings include:

* https://www.codementor.io/blizzerand/building-forms-using-react-everything-you-need-to-know-iz3eyoq4y
* (and a link to a nice demo sandbox: https://codesandbox.io/embed/x8omy0p9z)
* https://channel9.msdn.com/Events/MIX/MIX10/EX03
* https://www.youtube.com/watch?v=aO5fLLHj55k
* https://www.youtube.com/watch?v=hPS7LUW7SlA
* https://redux-form.com/8.1.0/
* https://github.com/mozilla-services/react-jsonschema-form
* https://mozilla-services.github.io/react-jsonschema-form/

First comment react-jsonschema-form is brilliant -- watching John's demo, I thought to myself, this is why i love programming. I want to do this. This is so elegant.

React recommends using controlled rather than uncontrolled forms, since uncontrolled forms open a back door to the DOM.

One question that I have: nearly all the examples I see on line use a line to bind the functions that manage state to the class. But in John's demos and classes, i don't believe he has used this more than once. Sometimes it seems necessary and sometimes not. In some of my work, if I comment this out, state isn't updated; in others it doesn't seem to matter. Why?

**Answer:** the functions must be bound to state. Arrow functions, however, are bound to state automatically without the necessity of the binding statement. I think this is, ironically, due to arrow functions inheriting their context from the containing function, rather than from calling context, like regular functions.

Here is a link to an article on Stateful vs Stateless React components: https://code.tutsplus.com/tutorials/stateful-vs-stateless-functional-components-in-react--cms-29541


