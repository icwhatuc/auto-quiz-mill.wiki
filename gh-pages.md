The gh-pages branch of the project contains the project github pages as expected.  It will contain anything we can display to the outside world in the forms of demos of our project and whatever else in the form of static pages.  

## Technologies

* [React](https://facebook.github.io/react/index.html)
* [Sass] (http://sass-lang.com/)
* [node.js] (https://nodejs.org/) (dev)

## Development

In order to develop the pages, the node.js aspect is available to host a server locally to serve the pages.  Please keep app.js updated.

### Working with React

Since the majority of the pages will rely on React components, for a better user experience and better performance, render the React code on the server side with [react-tools] (https://www.npmjs.com/package/react-tools).

To install (for this and node-sass, you will likely need sudo for the CLI):

`npm install -g react-tools`

To render the react components in `jsx/` to built js files in `js/`:

`jsx -x jsx --watch jsx/ js/`

The code will be developed in `jsx/`, but html will call on the rendered js in `js`.

### Working with Sass

Instead of the typical ruby-sass, we are using [node-sass] (https://www.npmjs.com/package/node-sass) (port of [libsass] (https://github.com/sass/libsass))

To install:

`npm install -g node-sass`

To compile the scss code in `scss/` to css in `css/`:

`node-sass -w scss/ -o css/`
