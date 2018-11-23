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
One of the things that makes JavaScript so versatile and expressive is the fact that it allows objects to inherit from other objects without using classes and classic OO class inheritance. Concepts such as  delegate prototypes, runtime object extensions, and closure, give the developer three distinct types of prototype inheritance to draw upon. 

With a delegate prototype, a new object gets a reference to the protypical object. So if a property does not exist locally on the new object, if you try to access that property, JS will look locally and not find it. But then it will look up the prototype chain to see if that property exists on the prototype.

Delegating methods in this way preserves memory resources, since one copy is shared among all instances. However, you don't want to use delegation when also storing state. If you try store state in one instance, another instance could change the underlying state for every instance of the prototype. State must be saved in a separate copy.

Ways to manage inheritance with retaining references to the originating object include concatenating, cloning, and mixins. Use cloning to store state. This is done with the Object.assign({}) syntax. 

 


