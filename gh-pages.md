The gh-pages branch of the project contains the project github pages as expected.  It will contain anything we can display to the outside world in the forms of demos of our project and whatever else in the form of static pages.  

## Technologies

* [React](https://facebook.github.io/react/index.html)
* [Sass] (http://sass-lang.com/)
* [node.js] (https://nodejs.org/) (dev)

## Development

In order to develop the pages, the node.js aspect is available to host a server locally to serve the pages.  Please keep app.js updated.

### Working with React

Since the pages take advantage of Facebook's React, for a better user experience and better performance, render the React code on the server side with [react-tools] (https://www.npmjs.com/package/react-tools).

#### Installation and Use of react-tools

To install:

`npm install -g react-tools`

To render the react components in `jsx/` to built js files in `js/`:

`jsx -x jsx --watch jsx`
