## First React Design Assignment
sandbox:
* https://codesandbox.io/s/81kpno98kj

## React Class 28 - React Table
https://react-table.js.org/#/story/readme
https://react-table.js.org/#/story/simple-table
https://medium.com/@tannerlinsley/why-i-wrote-react-table-and-the-problems-it-has-solved-for-nozzle-others-445c4e93d4a8


My sandbox, with a working very simple example: 
* https://codesandbox.io/s/9zk5071p8o

## React CLass 31 - Badges Labels and Tags

### Requirements

    Work in a fork of your “sass-design” repository in your github account
        Create components for <Badge />, <Chip />, and <Tag />
        These components should be setup with the correct props API so that they can accept information to display (text, numbers, state, etc)
        Use SASS Modules to provide custom styling (and options) with your components

### Documentation
* https://mdbootstrap.com/docs/jquery/components/badges/

### Some implementations
* https://reactstrap.github.io/components/badge/
* https://github.com/prakhar1989/react-tags

my sandbox: 
* https://codesandbox.io/s/l49129jr0z

## Class 33 Design - Modal

### Assignment

Create a <Modal /> component, which can contain content, be un-rendered by default, and then visible when triggered.

Inspiration Modal and Dialog Examples
* https://www.developerdrive.com/2017/08/10-pure-css-modal-window-snippets/
Setup

If you haven’t already done so, Fork the starter [sandbox](https://codesandbox.io/s/nrozq68z80) and connect it to your github account, creating a new repository called design, where you will be working on your design as you build it throughout the course of each daily design exercise.

Work in a new branch of this repo
Requirements

    The <Modal /> should render it’s children
    Accepts a prop for it’s title (conditionally rendered)
    Accepts a prop for it’s close button (conditionally rendered)
    Accepts a function prop to run when the close button is clicked
    Should start unrendered
    Should be rendered screen center (vertically and horizontally)
    Should optionally mask the content behind it (send a prop/class)
    Write SASS to apply the right style classes for the component based on the props/configs

In general, components such as this should declare CSS for their states, but should not be concerned with the triggering of that state. The component that draws the drawer should send it prop functions that the drawer can call upon to close itself.

Why? The container generally is in charge of the overall animations and actions, while the child component is either visible or not. Let the parent component decide what triggers the drawer and decide how/when to close it.

Ooops i have been building separate sandboxes for each Design assignment... i see now it should be one sandbox that we are building up... For this assignment i will work my last Design sandbox and build on it. With any luck i will find time to fold in (and enhance the material from the earlier sandboxes...

Here is my sandbox: 
* https://codesandbox.io/s/x3vzw4k49o

