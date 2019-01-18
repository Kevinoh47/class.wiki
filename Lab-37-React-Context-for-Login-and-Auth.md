Lab 37 really helped to make the Auth with React Context lecture come to life. After completing it, I realized that there are three main things to keep in mind:

1) The Context Provider

The context.js file builds the context store for global consumption. This file builds the LoginProvider class, which renders the LoginContext.Provider function. This function exposes global state changes to any children who are wrapped by the LoginProvider component.

2) The Context Consumers

For Authentication and Authorization, the consumers are the Login and Auth classes. By wrapping their own returned output in the LoginContext.Consumer function, they are primed to listen for context state changes from the Login.Context.Provider function.

3) Other components that have content or functionality that needs to be locked down.
 
These components use the LoginContext by wrapping what they render in the <LoginContext > component and then wrapping specific elements that require auth in the <Auth > component. In this exercise, the <List > and <Record > components do this. 

With this architecture, we can build out a way for users to authenticate their credentials  (class component Login), a way to test their authorization (the class component Auth). We can then use Auth wherever necessary to lock down content on the page based on the user's membership in a role that has privileges (capabilities) associated with it. 

Thus, the general user sees only what he has permissions to see, while the editor and admin have progressively more functionality exposed on the same page.