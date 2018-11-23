## Readings
* https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9
* You Don't Know JavaScript -- This and Object Prototypes
* https://eloquentjavascript.net/1st_edition/chapter6.html
* https://medium.freecodecamp.org/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
* watch: https://www.youtube.com/watch?v=fjJoX9F_F5g
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes
* https://nodejs.org/dist/latest-v6.x/docs/api/errors.html

## Notes
This article https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9 goes into real depth, in a fairly understandable way, about the various ways to manage inheritance in JS.

One of the things that makes JavaScript so versatile and expressive is the fact that it allows objects to inherit from other objects without using classes and classic OO class inheritance. Concepts such as  delegate prototypes, runtime object extensions, and closure, give the developer three distinct types of prototype inheritance to draw upon. 

With a delegate prototype, a new object gets a reference to the protypical object. So if a property does not exist locally on the new object, if you try to access that property, JS will look locally and not find it. But then it will look up the prototype chain to see if that property exists on the prototype.

Delegating methods in this way preserves memory resources, since one copy is shared among all instances. However, you don't want to use delegation when also storing state. If you try store state in one instance, another instance could change the underlying state for every instance of the prototype. State must be saved in a separate copy.

Ways to manage inheritance with retaining references to the originating object include concatenating, cloning, and mixins. Use cloning to store state. This is done with the Object.assign({}) syntax. 

In general, the author discourages using OO-like syntax and mimicking of OO class inheritance, in favor of strategies such as composition, which is more flexible, expressive, and simpler. He advocates for a style of composition called Stamps, in which you write composable factory functions. 

https://eloquentjavascript.net/1st_edition/chapter6.html concerns Functional Programming, which is the practice of using functions to abstract away complexity. The author writes that in general, "using more abstract (or 'higher level') constructs results in more information and less noise." This can be thought of as writing "what We want to do" rather than the how, resulting in cleaner more readable code.

https://medium.freecodecamp.org/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276 also explains functional programming:

> Essentially, FP asks us to wrap virtually everything in functions, write lots of small reusable functions and simply call them one after the other to get the result like: (func1.func2.func3) or in a compose fashion, like: func1(func2(func3())).

The article https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this gets into how the **this** keyword is used in JS, including differences added in ES6. Most of the time, the value of this is determined by the context in which the function that contains the this is called. In ES6 arrow functions, however, this is always determined by the lexical scope of the arrow function, rather than the calling context. This makes understanding what the this represents much easier; however, as the author of This & Object Prototypes
***
, Kyle Simpson, contends, we do ourselves no favors by punting on understanding how the calling context of a function can determine our this value.


