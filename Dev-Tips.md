Add whatever you think others will find useful here.

## Working with node.js

If developing a node app, use [nodemon] (https://github.com/remy/nodemon) to watch the directory for changes and automatically restart the app on changes.

To install:

`npm install -g nodemon`

To use:

`nodemon app.js`

It will watch for changes to .js files by default but you can add other extensions it should watch for.  It does not work well if you are going to send it into the background.  I usually have a tmux window dedicated to it so I can keep track of it.