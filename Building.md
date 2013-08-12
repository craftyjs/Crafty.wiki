There are two ways to build Crafty and its documentation.  These instructions assume you've already cloned the Crafty repo on your machine, and are for developers interested in contributing to the project.  Others can just download the most recent versions of Crafty [here](https://github.com/craftyjs/Crafty/releases).

## Node and grunt
This uses node and [GruntJS](grunt.js.com).  To get started

1. If necessary, install [node](node.js) and its package manager [npm](https://npmjs.org/).
2. Use npm to globally install the grunt commandline tool: `npm install grunt-cli -g`.  (You might need elevated permissions for a global install.)
3. Install the packages Crafty uses to build by running `npm install` in Crafty's root directory.  (The one with `package.json`.)  This step will pull in about 30MB of required node modules and their dependencies, and place them in the `node_modules` directory of the project.

That's it!  Now you can use these commands:
* `grunt`: builds crafty.js and validates it.
* `grunt api`: builds the documentation
* `grunt qunit`: runs unit tests
* `grunt uglify`: minifies crafty.js
* `grunt release`: builds crafty.js, crafty-min.js, and the documentation

## PHP
If PHP is installed, you can also use some included PHP scripts:
* `build/build-crafty.php` builds crafty.js
* `build/build-api.php` builds the documentation

