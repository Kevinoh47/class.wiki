## Readings Include

* https://reactjs.org/docs/context.html
* https://reactjs.org/docs/hooks-overview.html
* https://blog.usejournal.com/global-state-management-with-react-hooks-5e453468c5bf
* https://medium.com/@dan_abramov/making-sense-of-react-hooks-fdbde8803889
* https://github.com/diegohaz/awesome-react-context

### Notes

#### Context
The same data may need to be accessible by many components in the tree, and at different nesting levels.
If you have deeply nested components, it can be problematic to pass props from the top to the lowest level components, especially if the intermediate components don't need it. 

Context lets you “broadcast” such data, and changes to it, to all components below. Common examples where using context might be simpler than the alternatives include managing the current locale, theme, or a data cache. 

In this regard it seems similar to Redux, but I think the main difference is Redux provides a universal state store for components to "pull" from, whereas this is still a "push" model of state propagation.

#### Hooks
Hooks are a bleeding-edge framework for that allow you to use state without writing classes. According to this link https://reactjs.org/docs/hooks-intro.html#motivation:

> If you look at a typical React application in React DevTools, you will likely find a “wrapper hell” of components surrounded by layers of providers, consumers, higher-order components, render props, and other abstractions. While we could filter them out in DevTools, this points to a deeper underlying problem: React needs a better primitive for sharing stateful logic.

Hooks work in functional components and are themselves functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t work inside classes — they let you manage state without classes.
