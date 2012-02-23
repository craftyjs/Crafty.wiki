### 0.4.6 (upcoming)

### 0.4.5
* Crafty.module() is used to load community components from craftycomponents.com
* Crafty.math added with lots of vector, matrix and other useful functions.
* randRange() renamed to math.randomInt()
* persist component renamed to Persist
* SceneChange event triggered when a scene is played
* Crafty.storage added. It's an abstraction over the different implementations of local storage providing basic save/load functionality across sessions
* New viewport functions: follow, centerOn, zoom, pan, mouselook
* Crafty.scene optionally accepts an uninit function as a third parameter when defining a scene.
* New isometric functions: pos2px, px2pos ,centerAt ,area,slice
* The API documentation is now more exhaustive than ever :-)
* .font is removed. Use .css to set style property instead.
* e.mouseButton added to all mouse events to normalize across browsers. Used like: if(e.mouseButton == Crafty.mouseButtons.RIGHT) ...
* .destroy() now destroys all attached entities.
* MouseMove event added.
* DoubleClick event added.
* Text component supports canvas
* Text component supports evaluating a function with the entity bound to this.
* Better handling of pausing/unpausing when the user changes tabs
* Crafty.audio.mute can take a bool.
* Lots of bug fixes.

### 0.4.4
* _SAT now also returns normal of side hit
* Changed keys are passed as data for the Change event
* Added support for circle collision with Crafty.circle, which behaves like Crafty.polygon
* Added TweenEnd event. It takes the Tweened property as an argument
* Added HTML component.

### 0.4.3
* .attach() takes multiple objects
* DOM elements get components added as classes
* Animate renamed to SpriteAnimation
* Event names changed to PascalCase
* Sprite takes a tile height if not square

### 0.4.2
* Added a Crafty.settings object
* Added a smaller setter function. Removed getter
* Removed unused components, Group, Health and Score.
* Added a namespace for DOM methods (Crafty.DOM)

### 0.4.1
* Getters and setters added