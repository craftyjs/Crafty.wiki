# Repositories Explained

There are several repositories hosted on GitHub under the [craftyjs project](https://github.com/craftyjs):

- [Crafty](https://github.com/craftyjs/Crafty):  The development section for the library. Features the [issue & bug tracker](https://github.com/craftyjs/Crafty/issues). It is pointed to for [[Release-Notes]] from the [homepage](http://craftyjs.com) and by [CraftyComponents](http://craftycomponents.com)
- [craftyjs.github.com](https://github.com/craftyjs/craftyjs.github.com):  The development section for [craftyjs.com](http://craftyjs.com). Its files are hosted on the [homepage](http://craftyjs.com). 
- [CraftyComponents](https://github.com/craftyjs/CraftyComponents):  Web page file for [CraftyComponents](http://craftycomponents.com) which features a lots of snippets (or fiddles) of code, links to FlexPi, and other add-ons. **Outdated:** The site is no longer maintained. Components are featured on the main Crafty site: [craftyjs.com/components](http://craftyjs.com/components/)

# Main Repository Structure

This is an explanation of the main library development repo.

These are the important directories:

* `/src` -- The source code for Crafty, broken into seperate files that are reassembled
* `/build`  -- Scripts for building crafty and its API documentation
* `/tests` -- Unit and integration tests (using the qunit framework) and regression tests (using webdriver)
* `/playgrounds` -- Small tech demos of various parts of Crafty's functionality.  They can be used to check functionality not covered by tests (such as whether specific rendering techniques work!)

###  Building

The build scripts currently use node. 
Full information can be found in [[wiki:Building|Building]].

### Testing
If you've set up the grunt environment, you can run the tests with the command `grunt check`.  The tests will use node's javascript engine (V8, same as Chrome), with PhantomJS for rendering.

You can also open up the [tests/unit/index.html](https://github.com/craftyjs/Crafty/blob/develop/tests/unit/index.html) file to run unit & integration tests in a browser, which is necessary to test alternate browser engines.

### Source code
To make Crafty more maintainable, it is split into many separate source files.  Build scripts concatanate these files into one monolithic files: `crafty.js`.  Comments in the source code are used to generate the documentation.

**core.js** - Core methods:
 - `Crafty.c` for creating components, `Crafty.e` for entities
 - `bind`, `unbind` and similar event handling code
 - `Crafty()`  searching for entities
 - `Crafty.init` for initalizing the stage
 - `Crafty.timer.step` for handling the game loop, as well as `pause`, `stop`, and similar functions
 - `Crafty.extend` is defined here

**extensions.js** - Misc. additional imortant code
 - testing support for canvas, CSS transitions, deviceorientation, devicemotion, audio and so on
 - `Crafty.sprite` for creating sprites from spritesheets
 - `Crafty.addEvent` and `Crafty.removeEvent`  for directly handling DOM events
 - `Crafty.viewport` for handling camera movement; component "viewport"
 - Definitions of `Crafty.keys` and `Crafty.mouseButtons`
 
**Other files**

- 2D.js -- Components "2D", "Gravity"; objects Crafty.polygon, Crafty.circle, Crafty.matrix.
- DOM.js -- Components "DOM"; objects Crafty.DOM
- DebugLayer.js -- Components "DebugCanvas", "DebugRectangle", "VisibleMBR", "DebugPolygon", "WiredHitBox", "SolidHitBox"; objects Crafty.DebugCanvas
- HashMap.js -- object Crafty.HashMap and helper functions
- animate.js -- Component "Animation"
- animation.js -- Components "SpriteAnimation", "Tween"
- canvas.js -- Components "Canvas"; objects Crafty.canvas
- collision.js -- Components "Collision"
- controls.js -- Components "Mouse", "Draggable", "Keyboard", "Multiway", "Fourway", "Twoway"; objects Crafty.keydown, Crafty.mouseDispatch, Crafty.touchDispatch, Crafty.keyboardDisptach
- device.js -- Object Crafty.device
- drawing.js -- Components "Color", "Tint", "Image"; methods Crafty.scene; object Crafty.DrawManager
- html.js -- Component "HTML"
- import.js -- Method Crafty.import
- isometric.js -- Object Crafty.isometric
- loader.js -- Methods Crafty.load, Crafty.modules
- math.js -- Objects Crafty.math, Crafty.math.Vector2D, Crafty.math.Matrix2D
- particles.js -- Component "Particles"
- sound.js -- Object Crafty.audio 
- sprite.js -- Component "Sprite".  (But see extensions.js for `Crafty.sprite`)
- storage.js -- Object Crafty.storage
- text.js -- Component "Text"
- time.js -- Component "Delay"





